# bnx2x 2.5G SGMII (HSGMII) + TX_FAULT Bypass on Debian

Compile and install the patched Broadcom `bnx2x` kernel module (e.g. BCM57810S) to enable 2.5 Gbps SGMII and ignore SFP `TX_FAULT` signals for GPON ONT sticks (such as Huawei MA5671A) on Debian.

> **Prerequisite:** Card NVM registers `35` (port 0) and `36` (port 1) must already be unlocked to `0x70` via Broadcom `ediag.efi` (and `33`/`34` set to `0x30` if `Invalid link_config` appears in `dmesg`).

---

## BUILD PROCESS

```bash
# let's get the source and create the working directory
mkdir -p ~/bnx2x-build && cd ~/bnx2x-build
apt update
apt install -y build-essential linux-headers-$(uname -r) linux-source patch xz-utils
tar -xf /usr/src/linux-source-*.tar.xz
cd linux-source-*/

# let's get the patch from JAMESMTL repo
wget https://raw.githubusercontent.com/JAMESMTL/snippets/refs/heads/master/bnx2x/patches/bnx2x_warpcore_8727_2_5g_sgmii_txfault.patch

# dry run, patch, compile, verify
patch --dry-run -p1 < bnx2x_warpcore_8727_2_5g_sgmii_txfault.patch
patch -p1 < bnx2x_warpcore_8727_2_5g_sgmii_txfault.patch
make -C /lib/modules/$(uname -r)/build M=$(pwd)/drivers/net/ethernet/broadcom/bnx2x modules
modinfo drivers/net/ethernet/broadcom/bnx2x/bnx2x.ko | grep -E "filename|vermagic|mask_tx_fault"

# the module is in drivers/net/ethernet/broadcom/bnx2x/bnx2x.ko
```

---

## INSTALL ON DESTINATION MACHINE

```bash
# if you compiled on a different machine, transfer bnx2x.ko via scp
# note: build and destination machines must run the exact same kernel version (uname -r)

# assuming you are root on dest machine
mkdir -p /lib/modules/$(uname -r)/updates/
xz -k --check=crc32 bnx2x.ko  # CAVEAT: try without compression if this doesn't work
cp bnx2x.ko.xz /lib/modules/$(uname -r)/updates/

# assuming you want to mask tx_fault on both ports, but:
# mask_tx_fault=1 -> disable TX_FAULT on port0
# mask_tx_fault=2 -> disable TX_FAULT on port1
# mask_tx_fault=3 -> disable TX_FAULT on both ports
echo "options bnx2x mask_tx_fault=3" | tee /etc/modprobe.d/bnx2x.conf

# reload module (or reboot) and check it loads from updates/
modprobe -r bnx2x && modprobe bnx2x
modinfo bnx2x | grep -E "filename|mask_tx_fault"

# if OK, force module update on initramfs and rebuild to make persistent on reboot
echo "bnx2x" | tee -a /etc/initramfs-tools/modules
depmod -a
update-initramfs -u
```

---

## FORCE 2.5G LINK (MANUAL TEST)

```bash
# replace <iface> with your actual interface name (e.g. enp8s0)
ethtool -s <iface> autoneg off speed 2500 duplex full
ip link set <iface> up
ethtool <iface> | grep -E "Speed|Link detected"
```

---

## PERSISTENT NETWORK CONFIG (`/etc/network/interfaces.d/bnx2x`)

```text
# physical interface forced to 2.5G (replace <iface> with your interface, e.g. enp8s0)
allow-hotplug <iface>
auto <iface>
iface <iface> inet manual
    pre-up /sbin/ethtool -s <iface> autoneg off speed 2500 duplex full
    up ip link set \$IFACE up

# management IP to reach the GPON stick (e.g. Huawei MA5671A on 192.168.1.10)
auto <iface>:1
iface <iface>:1 inet static
    address 192.168.1.1/24

# ISP VLAN sub-interface (e.g. VLAN 1036 for Vodafone, VLAN 835 for TIM, VLAN 100 for Fastweb/WindTre)
auto <iface>.1036
iface <iface>.1036 inet manual
    vlan-raw-device <iface>

# automatic PPPoE connection at boot (uses /etc/ppp/peers/isp)
auto ppp0
iface ppp0 inet ppp
    provider isp
    pre-up /sbin/ip link set <iface>.1036 up
```

*(If your ISP uses IPoE/DHCP instead of PPPoE on the VLAN, remove the `ppp0` block and change `inet manual` to `inet dhcp` on `<iface>.1036`)*

---

## ROLLBACK

```bash
# remove override module and options to revert to stock Debian driver
rm -f /lib/modules/\$(uname -r)/updates/bnx2x.ko.xz
rm -f /etc/modprobe.d/bnx2x.conf
sed -i '/^bnx2x\$/d' /etc/initramfs-tools/modules
depmod -a
update-initramfs -u
modprobe -r bnx2x && modprobe bnx2x
```

---

## PPPOE SETUP (E.G. VODAFONE ITALIA FTTH)

```bash
# install required packages (ppp includes kernel-mode rp-pppoe.so)
apt update && apt install -y ppp vlan ethtool

# check GPON stick optical sync first (must return curr_state=5 / O5)
# ssh root@192.168.1.10 "onu ploam_state_get"

# add PPPoE credentials (e.g. vodafoneadsl / vodafoneadsl)
echo '"vodafoneadsl" * "vodafoneadsl"' | tee -a /etc/ppp/chap-secrets /etc/ppp/pap-secrets

# create peer config (replace <iface> and VLAN ID: 1036 for Vodafone, 835 for TIM/Dimensione/Aruba, etc.)
cat << 'EOF' | tee /etc/ppp/peers/isp
plugin rp-pppoe.so
<iface>.1036
user "vodafoneadsl"
noauth
defaultroute
replacedefaultroute
usepeerdns
mtu 1492
mru 1492
persist
maxfail 0
lcp-echo-interval 10
lcp-echo-failure 3
EOF

# manual test
pon isp
ip addr show ppp0
ping -I ppp0 -c 4 1.1.1.1
# poff isp  # to disconnect

# check PPPoE logs & status
journalctl -t pppd -n 30 --no-pager   # or -f to follow live
# Common errors:
# - "Timeout waiting for PADO packets" -> wrong VLAN ID (try 1036 vs 835) or GPON stick not in O5 state
# - "CHAP/PAP authentication failed"   -> check /etc/ppp/chap-secrets & pap-secrets credentials
```

---

## NOTES

* You have to repeat this at every kernel upgrade.
* Alternatively, install `dkms` and `linux-headers` on the destination machine and register the patched `bnx2x` sources (I'll publish how to do it once tested).
