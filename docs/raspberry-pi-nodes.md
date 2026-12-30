# Raspberry Pi 5 worker nodes

How to add a Raspberry Pi 5 to the cluster over Wi-Fi, as a worker for selected light apps. It runs a
normal Linux instead of Talos.

> Written from the live cluster's configuration, but not yet run end to end on a real Pi. Add
> **one** Pi first and finish [Verify](#7-verify) before starting the second.

## What runs where

Wi-Fi drops out now and then, so the Pis join with a taint. Only apps that tolerate it run there. For
app-template:

```yaml
defaultPodOptions:
    nodeSelector:
        home-ops/uplink: wifi # leave out if the app may also run on the other nodes
    tolerations:
        - key: home-ops/uplink
          operator: Equal
          value: wifi
          effect: NoSchedule
```

Good candidates are light apps with an arm64 image. Volumes from the `iscsi` class work, but a Wi-Fi
outage freezes the app until the connection is back.

`iscsi-nvme` volumes don't work on the Pis. The OpenTelemetry agent doesn't run there, so logs of pods
on a Pi don't reach Loki.

## Who manages what

- **Flux** manages everything inside Kubernetes. Cilium, Spegel, node-exporter and the `iscsi`
  driver start on a Pi by themselves.
- **You** manage the operating system, containerd and the kubelet on the Pi.
- **topf/Talos** know nothing about the Pis. Don't add them to `talos/topf.yaml`; `just talos …`
  never touches them.

## Before you start

- All existing nodes are `Ready`.
- The `wifi-nodes` CiliumNodeConfig from `kube-system/cilium/app/networks.yaml` is deployed:
  `kubectl -n kube-system get ciliumnodeconfig`. Without it, Cilium doesn't start on a Pi.
- Pi 5 with 8 GB RAM or more, a good power supply, strong Wi-Fi (5 GHz) and an **SSD/NVMe**. SD cards wear
  out quickly under container logs and images.
- A free static IP per Pi, outside the router's DHCP range and the load-balancer pools in
  `kube-system/cilium/app/networks.yaml`. A node's IP must never change.
- The same network and prefix length as the other nodes. The Pis may use their own block of addresses,
  but with the prefix of the **whole** LAN: Cilium uses direct routes, so no router may be in between.
- AP isolation is off, so the Pis can reach each other and your PC.
- If the NAS restricts clients, allow the Pi's IP for iSCSI and NFS.

## 1. Install the OS

Flash **Ubuntu Server 26.04 LTS (64-bit)** for Raspberry Pi. In the Imager, set the hostname (it
becomes the node name), your user, an SSH key and the Wi-Fi network with its country.

**Raspberry Pi OS doesn't work:** its kernels lack BTF, so Cilium can't load its eBPF programs. The
node still turns `Ready`, but its pods get no network.

```sh
sudo apt update && sudo apt full-upgrade -y
sudo apt install -y haproxy open-iscsi nfs-common curl gpg jq iw
sudo reboot
```

Check after the reboot:

```sh
ls /sys/kernel/btf/vmlinux                       # must exist
getconf PAGESIZE                                 # 4096
grep -w memory /sys/fs/cgroup/cgroup.controllers # prints a line
swapon --show                                    # prints nothing
```

If `memory` is missing, add `cgroup_enable=memory` to the end of the single line in `cmdline.txt`
(find it with `sudo find /boot/firmware -name cmdline.txt`) and reboot.

## 2. Network: Wi-Fi

The Pi gets its static IP here. The new address applies after the reboot, so reconnect to that one.
The Wi-Fi name and password stay in the file the Imager created.

```sh
NODE_IP=<pi-ip>/<lan-prefix>  GATEWAY=<gateway>  DNS=<dns-1>,<dns-2>

ping -c 2 -W 1 "${NODE_IP%/*}"   # must get no answer: the address is still free

sudo tee /etc/netplan/90-static.yaml >/dev/null <<EOF
network:
  version: 2
  wifis:
    wlan0:
      dhcp4: false
      addresses: ["$NODE_IP"]
      routes: [{ to: default, via: "$GATEWAY" }]
      nameservers: { addresses: [$DNS] }
EOF
sudo chmod 600 /etc/netplan/90-static.yaml
sudo netplan generate && sudo netplan get wifis.wlan0.addresses   # check before rebooting

# systemd-networkd must not remove Cilium's routes
sudo mkdir -p /etc/systemd/networkd.conf.d
printf '[Network]\nManageForeignRoutes=no\nManageForeignRoutingPolicyRules=no\n' \
  | sudo tee /etc/systemd/networkd.conf.d/90-cilium.conf

# no Wi-Fi power saving
sudo tee /etc/systemd/system/wifi-powersave-off.service >/dev/null <<'EOF'
[Unit]
After=sys-subsystem-net-devices-wlan0.device
BindsTo=sys-subsystem-net-devices-wlan0.device
[Service]
Type=oneshot
ExecStart=/usr/sbin/iw dev wlan0 set power_save off
[Install]
WantedBy=sys-subsystem-net-devices-wlan0.device
EOF
sudo systemctl enable wifi-powersave-off
sudo reboot
```

Check after the reboot:

```sh
ip -br -4 addr show wlan0                 # only the static address, with the LAN prefix
iw dev wlan0 get power_save               # off
ping -c 100 -i 0.2 <ip-of-a-talos-node>   # 0% loss, steady times
ping -c 20 -i 0.2 <ip-of-the-other-pi>    # must work too, once that one is set up
```

Don't continue with noticeable packet loss: the node would keep switching to `NotReady`.

## 3. Kernel settings and iSCSI

```sh
printf 'overlay\nbr_netfilter\niscsi_tcp\nwireguard\n' | sudo tee /etc/modules-load.d/kubernetes.conf

# same values as talos/all/40-sysctls.yaml
sudo tee /etc/sysctl.d/90-kubernetes.conf >/dev/null <<'EOF'
net.ipv4.ip_forward = 1
net.ipv6.conf.all.forwarding = 1
fs.inotify.max_user_watches = 1048576
fs.inotify.max_user_instances = 8192
net.core.rmem_max = 7500000
net.core.wmem_max = 7500000
EOF
sudo systemctl restart systemd-modules-load && sudo sysctl --system >/dev/null

# democratic-csi expects the Talos paths
sudo ln -sfn /usr/sbin/iscsiadm /usr/local/sbin/iscsiadm
sudo ln -sfn /etc/iscsi /var/iscsi
# wait 10 minutes instead of 2 for the connection before reporting disk errors
sudo sed -i 's/^node.session.timeo.replacement_timeout.*/node.session.timeo.replacement_timeout = 600/' /etc/iscsi/iscsid.conf
sudo systemctl enable --now iscsid

sudo cat /etc/iscsi/initiatorname.iscsi      # must be different on every node
sudo grep replacement_timeout /etc/iscsi/iscsid.conf   # 600
```

## 4. containerd

Kubernetes needs containerd 2.x, so use Docker's repository:

```sh
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo tee /etc/apt/keyrings/docker.asc >/dev/null
echo "deb [arch=arm64 signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release; echo $VERSION_CODENAME) stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list
sudo apt update && sudo apt install -y containerd.io

sudo mkdir -p /etc/cri/conf.d/hosts
sudo tee /etc/containerd/config.toml >/dev/null <<'EOF'
version = 3

[plugins."io.containerd.cri.v1.images"]
  discard_unpacked_layers = false # Spegel shares the layers with other nodes

[plugins."io.containerd.cri.v1.images".registry]
  config_path = "/etc/cri/conf.d/hosts" # written by Spegel

[plugins."io.containerd.cri.v1.runtime"]
  device_ownership_from_security_context = true

[plugins."io.containerd.cri.v1.runtime".containerd.runtimes.runc]
  runtime_type = "io.containerd.runc.v2"

[plugins."io.containerd.cri.v1.runtime".containerd.runtimes.runc.options]
  SystemdCgroup = true
EOF
sudo systemctl enable containerd && sudo systemctl restart containerd
```

## 5. Kubelet

A kubelet must never be newer than the API server. Use the version the cluster **runs**, not the one
in `talos/topf.yaml`, which may not be applied yet. On your PC, in this repository:

```sh
kubectl version -o json | jq -r .serverVersion.gitVersion   # e.g. v1.37.4
```

On the Pi:

```sh
VERSION=1.37.4   # from the command above, without the "v"
MINOR=v${VERSION%.*}
curl -fsSL https://pkgs.k8s.io/core:/stable:/$MINOR/deb/Release.key \
  | sudo gpg --dearmor --yes -o /etc/apt/keyrings/kubernetes.gpg
echo "deb [signed-by=/etc/apt/keyrings/kubernetes.gpg] https://pkgs.k8s.io/core:/stable:/$MINOR/deb/ /" \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt update && sudo apt install -y "kubelet=$VERSION-*" kubernetes-cni
sudo apt-mark hold kubelet
sudo systemctl stop kubelet

sudo mkdir -p /etc/kubernetes/pki /etc/systemd/system/kubelet.service.d
sudo tee /etc/systemd/system/kubelet.service.d/10-node.conf >/dev/null <<'EOF'
[Unit]
After=containerd.service haproxy.service network-online.target
Wants=containerd.service haproxy.service network-online.target

[Service]
EnvironmentFile=/etc/kubernetes/node.env
ExecStart=
ExecStart=/usr/bin/kubelet \
  --config=/etc/kubernetes/kubelet.yaml \
  --bootstrap-kubeconfig=/etc/kubernetes/bootstrap.kubeconfig \
  --kubeconfig=/etc/kubernetes/kubelet.kubeconfig \
  --cert-dir=/var/lib/kubelet/pki \
  --node-ip=${NODE_IP} \
  --node-labels=node.kubernetes.io/instance-type=rpi5,home-ops/uplink=wifi \
  --register-with-taints=home-ops/uplink=wifi:NoSchedule
EOF
```

## 6. Join

There is no `kubeadm join`: Talos doesn't create what it needs. The Pi joins with the cluster's
bootstrap token instead, and its certificate is approved automatically.

On your PC, in this repository. This reads all addresses from the cluster and `talos/topf.yaml`:

```sh
PI=<user>@<pi-ip>
PI_IP=<pi-ip>
OUT=$(mktemp -d)   # private directory; will contain the bootstrap token

# API proxy: Cilium and the kubelet expect the API on 127.0.0.1:7445 (KubePrism on Talos)
{
  cat <<'EOF'
global
  maxconn 2000
defaults
  mode tcp
  timeout connect 5s
  timeout client 1h
  timeout server 1h
frontend kubernetes
  bind 127.0.0.1:7445
  default_backend control-plane
backend control-plane
  balance roundrobin
  default-server check inter 5s fall 2 rise 2 on-marked-down shutdown-sessions
EOF
  yq -r '.nodes[] | select(.role == "control-plane") | "  server " + .host + " " + .ip + ":6443"' talos/topf.yaml
} > "$OUT/haproxy.cfg"

# cluster CA
kubectl config view --raw --minify --flatten \
  -o jsonpath='{.clusters[0].cluster.certificate-authority-data}' | base64 -d > "$OUT/ca.crt"

# kubelet settings, matching the Talos nodes
DNS=$(kubectl get --raw /api/v1/nodes/avarath/proxy/configz | jq -r '.kubeletconfig.clusterDNS[0]')
cat > "$OUT/kubelet.yaml" <<EOF
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
containerRuntimeEndpoint: unix:///run/containerd/containerd.sock
cgroupDriver: systemd
clusterDomain: cluster.local
clusterDNS: ["$DNS"]
resolvConf: /etc/resolv.conf
authentication:
  anonymous: { enabled: false }
  webhook: { enabled: true }
  x509: { clientCAFile: /etc/kubernetes/pki/ca.crt }
authorization: { mode: Webhook }
rotateCertificates: true
tlsMinVersion: VersionTLS13
seccompDefault: true
serializeImagePulls: false
maxParallelImagePulls: 3
imageMaximumGCAge: 168h
shutdownGracePeriod: 90s
shutdownGracePeriodCriticalPods: 60s
systemReserved: { cpu: 100m, memory: 512Mi, ephemeral-storage: 1Gi }
EOF
echo "NODE_IP=$PI_IP" > "$OUT/node.env"

# bootstrap credentials
TOKEN=$(kubectl -n kube-system get secrets --field-selector type=bootstrap.kubernetes.io/token -o json \
  | jq -r '.items[0].data | (."token-id" | @base64d) + "." + (."token-secret" | @base64d)')
cat > "$OUT/bootstrap.kubeconfig" <<EOF
apiVersion: v1
kind: Config
clusters:
  - name: kubernetes
    cluster:
      server: https://127.0.0.1:7445
      certificate-authority: /etc/kubernetes/pki/ca.crt
users:
  - name: bootstrap
    user: { token: "$TOKEN" }
contexts:
  - name: bootstrap
    context: { cluster: kubernetes, user: bootstrap }
current-context: bootstrap
EOF
unset TOKEN

ssh "$PI" 'install -d -m 700 ~/join' && scp "$OUT"/* "$PI":join/
rm -r "$OUT"
```

On the Pi:

```sh
cd ~/join
sudo install -m 644 haproxy.cfg /etc/haproxy/haproxy.cfg
sudo install -m 644 ca.crt /etc/kubernetes/pki/ca.crt
sudo install -m 644 kubelet.yaml node.env /etc/kubernetes/
sudo install -m 600 bootstrap.kubeconfig /etc/kubernetes/
cd && rm -r ~/join

sudo haproxy -c -f /etc/haproxy/haproxy.cfg && sudo systemctl restart haproxy
curl -sk -o /dev/null -w '%{http_code}\n' https://127.0.0.1:7445/version   # any code but 000

sudo systemctl daemon-reload
sudo systemctl enable --now kubelet
```

Once the node shows up, delete the token from the Pi; the kubelet now has its own certificate and
renews it:

```sh
sudo test -s /etc/kubernetes/kubelet.kubeconfig && sudo rm /etc/kubernetes/bootstrap.kubeconfig
```

## 7. Verify

On your PC. The node turns `Ready` after a few minutes, once Cilium is running on it.

```sh
NODE=<pi-hostname>
kubectl get node $NODE -o wide
kubectl label node $NODE node-role.kubernetes.io/worker=
kubectl get pods -A -o wide --field-selector spec.nodeName=$NODE

# must print nothing: the Pi must not offer a GPU
kubectl get node $NODE -o json | jq '.status.allocatable | with_entries(select(.key | startswith("devic.es"))) | select(. != {})'
```

Then test networking and DNS with a throwaway pod:

```sh
kubectl apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata: { name: pi-test, namespace: default }
spec:
  restartPolicy: Never
  nodeSelector: { kubernetes.io/hostname: $NODE }
  tolerations: [{ key: home-ops/uplink, operator: Exists }]
  containers:
    - name: test
      image: docker.io/library/busybox:1.37.0
      command: [sh, -c, "uname -m && nslookup postgres-rw.dbms.svc.cluster.local && echo ok"]
EOF
kubectl -n default wait --for=jsonpath='{.status.phase}'=Succeeded pod/pi-test --timeout=3m
kubectl -n default logs pi-test          # aarch64, an address, ok
kubectl -n default delete pod/pi-test
```

Reboot the Pi once and check that it comes back `Ready` by itself.

## Maintenance

**OS updates**

```sh
kubectl drain $NODE --ignore-daemonsets --delete-emptydir-data
# on the Pi: sudo apt update && sudo apt full-upgrade -y && sudo reboot
kubectl uncordon $NODE
```

**Kubernetes upgrades:** upgrade the control plane first (`just talos upgrade-k8s`), then each Pi. A
kubelet may lag behind the API server by up to three minor versions. For a new minor version, change
it in `/etc/apt/sources.list.d/kubernetes.list`, drain the node, then:

```sh
sudo apt update && sudo apt install -y --allow-change-held-packages "kubelet=<version>-*"
sudo apt-mark hold kubelet && sudo systemctl restart kubelet
```

**Control-plane changes:** if a Talos node is added, removed or gets a new IP, update
`/etc/haproxy/haproxy.cfg` on every Pi.

**Remove a Pi**

```sh
kubectl drain $NODE --ignore-daemonsets --delete-emptydir-data
# on the Pi: sudo systemctl disable --now kubelet
kubectl delete node $NODE
```

## Troubleshooting

| Symptom                                        | Look at                                                                                                                                                  |
| ---------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Node never appears                             | `journalctl -u kubelet -e` on the Pi, `kubectl get csr`, and the `curl` check from step 6                                                                |
| Node stays `NotReady`                          | Cilium on that node: `kubectl -n kube-system get pods -o wide`, then its logs. Usually the `wifi-nodes` config, the node label or the proxy on port 7445 |
| `no BTF found` in the Cilium log               | Wrong kernel, see step 1. The node can be `Ready` anyway                                                                                                 |
| Pods can't reach pods on other nodes           | Same network segment? `ip route` on the Pi must list the other nodes' pod ranges                                                                         |
| Node switches between `Ready` and `NotReady`   | Wi-Fi: signal (`iw dev wlan0 link`), power saving, packet loss, see step 2                                                                               |
| Pod hangs in `ContainerCreating` with a volume | `systemctl status iscsid`, both links from step 3, the NAS allow-list. `iscsi-nvme` isn't supported                                                      |
| `exec format error`                            | The image has no arm64 version: pin the app to amd64                                                                                                     |
| `Unsupported system page size` or jemalloc     | `getconf PAGESIZE` must print 4096, see step 1                                                                                                           |
