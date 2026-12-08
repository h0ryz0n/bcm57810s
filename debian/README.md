# bnx2x 2.5G SGMII (HSGMII) + TX_FAULT Bypass on Debian

Compile and install the patched Broadcom `bnx2x` kernel module (e.g. BCM57810S) to enable 2.5 Gbps SGMII and ignore SFP `TX_FAULT` signals for GPON ONT sticks (such as Huawei MA5671A) on Debian.

> **Prerequisite:** Card NVM registers `35` (port 0) and `36` (port 1) must already be unlocked to `0x70` via Broadcom `ediag.efi`.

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
wget https://githubusercontent.com

# dry run, patch, compile, verify
patch --dry-run -p1 < bnx2x_warpcore_8727_2_5g_sgmii_txfault.patch
patch -p1 < bnx2x_warpcore_8727_2_5g_sgmii_txfault.patch
make -C /lib/modules/$(uname -r)/build M=$(pwd)/drivers/net/ethernet/broadcom/bnx2x modules
modinfo drivers/net/ethernet/broadcom/bnx2x/bnx2x.ko | grep -E "filename|vermagic|mask_tx_fault"

# compress the module (Debian 13 uses .xz)
xz -k drivers/net/ethernet/broadcom/bnx2x/bnx2x.ko
```

---

## INSTALL ON DESTINATION MACHINE

```bash
# if you compiled on a different machine, transfer bnx2x.ko.xz via scp to /tmp/ first
# note: build and destination machines must run the exact same kernel version (uname -r)
sudo mkdir -p /lib/modules/$(uname -r)/updates/
sudo mv /tmp/bnx2x.ko.xz /lib/modules/$(uname -r)/updates/

# assuming you want to mask tx_fault on both ports, but:
# mask_tx_fault=1 -> disable TX_FAULT on port0
# mask_tx_fault=2 -> disable TX_FAULT on port1
# mask_tx_fault=3 -> disable TX_FAULT on both ports
echo "options bnx2x mask_tx_fault=3" | sudo tee /etc/modprobe.d/bnx2x.conf
sudo depmod -a
sudo update-initramfs -u

# reload module (or reboot) and check it loads from updates/
sudo modprobe -r bnx2x && sudo modprobe bnx2x
modinfo bnx2x | grep -E "filename|mask_tx_fault"
```

---

## FORCE 2.5G LINK (MANUAL TEST)

```bash
# replace <iface> with your actual interface name (e.g. enp1s0f0)
sudo ethtool -s <iface> autoneg off speed 2500 duplex full
sudo ip link set <iface> up
ethtool <iface> | grep -E "Speed|Link detected"
```

---

## PERSISTENT NETWORK CONFIG (`/etc/network/interfaces`)

```text
# physical interface forced to 2.5G (replace <iface> with your interface, e.g. enp1s0f0)
auto <iface>
iface <iface> inet manual
    pre-up /sbin/ethtool -s <iface> autoneg off speed 2500 duplex full
    up ip link set \$IFACE up

# management IP to reach the GPON stick (e.g. Huawei MA5671A on 192.168.1.10)
auto <iface>:1
iface <iface>:1 inet static
    address 192.168.1.1/24

# ISP VLAN sub-interface (e.g. VLAN 835 for TIM/Vodafone/Dimensione, VLAN 100 for Fastweb/WindTre)
auto <iface>.835
iface <iface>.835 inet manual
    vlan-raw-device <iface>
```

*(If your ISP uses IPoE/DHCP instead of PPPoE on the VLAN, change `inet manual` to `inet dhcp` on `<iface>.835`)*

---

## ROLLBACK

```bash
# remove override module and options to revert to stock Debian driver
sudo rm -f /lib/modules/\$(uname -r)/updates/bnx2x.ko.xz
sudo rm -f /etc/modprobe.d/bnx2x.conf
sudo depmod -a
sudo update-initramfs -u
sudo modprobe -r bnx2x && sudo modprobe bnx2x
```

---

## NOTES

* You have to repeat this at every kernel upgrade.
* Alternatively, install `dkms` and `linux-headers` on the destination machine and register the patched `bnx2x` sources (I'll publish how to do it once tested).
