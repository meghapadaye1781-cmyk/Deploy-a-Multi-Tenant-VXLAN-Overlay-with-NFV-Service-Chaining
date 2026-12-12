# Multi-Tenant VXLAN Overlay with NFV Firewall Service Chaining
set -e

cleanup() {
    echo "[*] Cleaning up OVS bridges, namespaces, and veth pairs..."
    ovs-vsctl --if-exists del-br br-underlay
    ovs-vsctl --if-exists del-br br-vtep1
    ovs-vsctl --if-exists del-br br-vtep2
    ip -all netns delete 2>/dev/null || true
    for dev in veth-a1 veth-a2 veth-b1 veth-b2 ovs-fw-in ovs-fw-out; do
        ip link del "\$dev" 2>/dev/null || true
    done
    echo "[+] Cleanup complete."
}

attach_vm() {
    local ns=\$1 br=\$2 tmp_if=\$3 ovs_if=\$4 ip=\$5 tag=\$6
    ip link add "\$tmp_if" type veth peer name "\$ovs_if"
    ip link set "\(tmp_if" netns "\)ns"
    ip netns exec "\$ns" ip link set "\$tmp_if" name eth0
    ovs-vsctl add-port "\$br" "\(ovs_if" tag="\)tag"
    ip link set "\$ovs_if" up
    ip netns exec "\$ns" ip addr add "\$ip/24" dev eth0
    ip netns exec "\$ns" ip link set eth0 up
    ip netns exec "\$ns" ip link set lo up
}

deploy() {
    cleanup
    echo "[*] Starting Open vSwitch and loading kernel modules..."
    service openvswitch-switch start
    modprobe openvswitch
    modprobe vxlan
    modprobe br_netfilter

    echo "[*] Creating Underlay and VTEP bridges..."
    ovs-vsctl add-br br-underlay
    ovs-vsctl add-br br-vtep1
    ovs-vsctl add-br br-vtep2

    ovs-vsctl add-port br-underlay vtep1-ip -- set interface vtep1-ip type=internal
    ovs-vsctl add-port br-underlay vtep2-ip -- set interface vtep2-ip type=internal
    ip addr add 192.168.50.1/24 dev vtep1-ip
    ip addr add 192.168.50.2/24 dev vtep2-ip
    ip link set vtep1-ip up
    ip link set vtep2-ip up
    ip link set br-underlay up
    ip link set br-vtep1 up
    ip link set br-vtep2 up

    echo "[*] Configuring Multi-Tenant VXLAN Tunnels (VNI 100 & VNI 200)..."
    ovs-vsctl add-port br-vtep1 vxlan-a1 tag=100 -- set interface vxlan-a1 type=vxlan \
        options:remote_ip=192.168.50.2 options:local_ip=192.168.50.1 options:key=100
    ovs-vsctl add-port br-vtep2 vxlan-a2 tag=100 -- set interface vxlan-a2 type=vxlan \
        options:remote_ip=192.168.50.1 options:local_ip=192.168.50.2 options:key=100

    ovs-vsctl add-port br-vtep1 vxlan-b1 tag=200 -- set interface vxlan-b1 type=vxlan \
        options:remote_ip=192.168.50.2 options:local_ip=192.168.50.1 options:key=200
    ovs-vsctl add-port br-vtep2 vxlan-b2 tag=200 -- set interface vxlan-b2 type=vxlan \
        options:remote_ip=192.168.50.1 options:local_ip=192.168.50.2 options:key=200

    echo "[*] Deploying Tenant Namespaces..."
    for ns in host-a1 host-a2 host-b1 host-b2; do ip netns add "\$ns"; done
    attach_vm host-a1 br-vtep1 tmp-a1 veth-a1 10.10.1.11 100
    attach_vm host-a2 br-vtep2 tmp-a2 veth-a2 10.10.1.12 100
    attach_vm host-b1 br-vtep1 tmp-b1 veth-b1 10.10.2.11 200
    attach_vm host-b2 br-vtep2 tmp-b2 veth-b2 10.10.2.12 200

    echo "[*] Inserting Virtual Firewall NFV into Tenant A path..."
    ip netns add nfv-fw
    ip link add tmp-fw0 type veth peer name ovs-fw-in
    ip link add tmp-fw1 type veth peer name ovs-fw-out
    ip link set tmp-fw0 netns nfv-fw
    ip link set tmp-fw1 netns nfv-fw
    ip netns exec nfv-fw ip link set tmp-fw0 name eth0
    ip netns exec nfv-fw ip link set tmp-fw1 name eth1

    ovs-vsctl add-port br-vtep1 ovs-fw-in tag=100
    ovs-vsctl add-port br-vtep1 ovs-fw-out tag=101
    ovs-vsctl set port vxlan-a1 tag=101
    ip link set ovs-fw-in up
    ip link set ovs-fw-out up

    sysctl -qw net.bridge.bridge-nf-call-iptables=1
    ip netns exec nfv-fw bash -c "
        ip link set lo up
        ip link set eth0 up
        ip link set eth1 up
        ip link add br-fw type bridge
        ip link set eth0 master br-fw
        ip link set eth1 master br-fw
        ip link set br-fw up
        iptables -F
        iptables -A FORWARD -p icmp -j ACCEPT
        iptables -A FORWARD -p tcp --dport 80 -j DROP
    "
    echo "[+] Deployment complete!"
}

case "\${1:-deploy}" in
    deploy)  deploy ;;
    cleanup) cleanup ;;
    *)       echo "Usage: \$0 {deploy|cleanup}"; exit 1 ;;
esac
EOF

chmod +x deploy_vxlan_nfv.sh

cat << 'EOF' > README.md
# Multi-Tenant VXLAN Overlay with NFV Service Chaining

## Overview
This project implements a multi-tenant Layer 2 overlay network using **Open vSwitch (OVS)**, **VXLAN**, and **Linux Network Namespaces (`ip netns`)**. It demonstrates strict traffic isolation across two tenants (`VNI 100` and `VNI 200`) and dynamic service chaining by inserting a transparent Layer 2 **Virtual Firewall (`iptables` NFV)** into Tenant A's data path.

---

## Network Architecture

### 1. Baseline Multi-Tenant VXLAN Overlay (Before NFV)
* **Underlay Network (`192.168.50.0/24`):** Connects `br-vtep1` (`192.168.50.1`) and `br-vtep2` (`192.168.50.2`).
* **Tenant A (`VNI 100` / `10.10.1.0/24`):** Isolated via OVS internal VLAN `tag=100`.
* **Tenant B (`VNI 200` / `10.10.2.0/24`):** Isolated via OVS internal VLAN `tag=200`.

```text
   [host-a1: 10.10.1.11]                     [host-a2: 10.10.1.12]

            | (tag=100)                               | (tag=100)
      +-----+-----+                             +-----+-----+

      |  br-vtep1 | === VXLAN Tunnel (VNI 100) =|  br-vtep2 |
      |           | === VXLAN Tunnel (VNI 200) =|           |
      +-----+-----+   (192.168.50.1 <-> .2)     +-----+-----+

            | (tag=200)                               | (tag=200)
   [host-b1: 10.10.2.11]                     [host-b2: 10.10.2.12]
```

### 2. Service Chaining Path (After NFV Insertion on VTEP-1)
Tenant A's VXLAN port (`vxlan-a1`) is reassigned to `tag=101`, forcing traffic between `host-a1` (`tag=100`) and `vxlan-a1` (`tag=101`) through the `nfv-fw` transparent bridge (`br-fw`):

```text
[host-a1] ─> (veth-a1: tag 100) ─> (ovs-fw-in: tag 100) ─> [nfv-fw: eth0 -> br-fw -> eth1] ─> (ovs-fw-out: tag 101) ─> (vxlan-a1: tag 101)
```

---

## IP & VNI Allocation Table

| Entity / Namespace | Role | Bridge / VTEP | Internal VLAN Tag | VXLAN VNI | IP Address |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `vtep1-ip` | VTEP-1 Underlay | `br-underlay` | — | — | `192.168.50.1/24` |
| `vtep2-ip` | VTEP-2 Underlay | `br-underlay` | — | — | `192.168.50.2/24` |
| `host-a1` | Tenant A Host 1 | `br-vtep1` | `100` | `100` | `10.10.1.11/24` |
| `host-a2` | Tenant A Host 2 | `br-vtep2` | `100` / `101` | `100` | `10.10.1.12/24` |
| `host-b1` | Tenant B Host 1 | `br-vtep1` | `200` | `200` | `10.10.2.11/24` |
| `host-b2` | Tenant B Host 2 | `br-vtep2` | `200` | `200` | `10.10.2.12/24` |
| `nfv-fw` | Virtual Firewall NFV | `br-vtep1` | `100` ↔ `101` | `100` | Transparent L2 Bridge |

---

## Usage

### Prerequisites
```bash
sudo apt update && sudo apt install -y openvswitch-switch iproute2 iptables
```

### Deploy & Cleanup
```bash
chmod +x deploy_vxlan_nfv.sh
sudo ./deploy_vxlan_nfv.sh deploy   # Builds VTEPs, VXLAN tunnels, tenants, and NFV firewall
sudo ./deploy_vxlan_nfv.sh cleanup  # Removes all bridges, namespaces, and veth interfaces
```

---

## Verification Tests

1. **Intra-Tenant Connectivity (Passes):**
   ```bash
   sudo ip netns exec host-a1 ping -c 3 10.10.1.12
   sudo ip netns exec host-b1 ping -c 3 10.10.2.12
   ```
2. **Cross-Tenant Isolation (Blocked):**
   ```bash
   sudo ip netns exec host-a1 ping -c 2 10.10.2.11
   ```
3. **NFV Firewall Enforcement (ICMP Allowed, HTTP Port 80 Dropped):**
   ```bash
   sudo ip netns exec host-a2 python3 -m http.server 80 >/dev/null 2>&1 &
   sudo ip netns exec host-a1 curl -I --connect-timeout 2 http://10.10.1.12
   sudo ip netns exec nfv-fw iptables -L FORWARD -v -n
   ```
<img width="954" height="496" alt="Screenshot 2026-12-12 182037" src="https://github.com/user-attachments/assets/389225ad-e586-445a-a9c2-713f293ff09b" />
<img width="957" height="503" alt="Screenshot 2026-12-12 181959" src="https://github.com/user-attachments/assets/bc7998cc-faf5-49ca-a912-d556b82b099a" />
