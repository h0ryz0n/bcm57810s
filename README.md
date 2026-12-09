# Broadcom BCM57810S & MA5671A SFP+ GPON Notes
  
Experimenting with NICs, firmware, and kernel drivers to bypass an ISP router with an integrated/proprietary ONT.  
This repository collects technical resources gathered online alongside my personal documentation:  
background theory, command outputs, compiled drivers, source files, test logs, and notes that walk through my path to breaking free from ISP lock-in.  
Refer to the README.md files in each subdirectory for deep dives into specific topics and Linux distributions.  
  
## Hardware & Setup

* **Hardware:** 10Gtek® 10Gb PCI-E NIC Dual SFP+ Port board (Chipset: **Broadcom BCM57810S**)
* **Server:** Pure KVM/QEMU Debian hypervisor with board ports configured in PCI passthrough to an OPNsense guest.

![Broadcom BCM57810S NIC](https://github.com/user-attachments/assets/a4325746-ef76-478f-abaf-d6eac02da406)

> **Note:** As lots of 10G boards support just 1G/10G negotiation, it needs some tinkering to unlock 2.5G in order to couple with some ONT sticks. When fiber is not connected (or you are not in `O5`), you could incur the `tx fault` problem (the interface keeps staying down at the OS level). The reason is explained in the links below.

---

## Useful Resources & References

* **Original Post:** [DSLReports - Bypassing the HH3K up to 2.5Gbps using a BCM57810S NIC](https://www.dslreports.com/forum/r32230041-Internet-Bypassing-the-HH3K-up-to-2-5Gbps-using-a-BCM57810S-NIC)
* **Original Post Patch:** [DSLReports Thread](https://www.dslreports.com/forum/r32230853-)
* **Hack MA5671A:** [Hack-GPON - Huawei MA5671A](https://hack-gpon.org/ont-huawei-ma5671a/)
* **Other GitHub Steps:** [Berzerker - Google Fiber 2Gbps Bypass](https://github.com/Berzerker/google-fiber-2gbps-bypass/blob/main/README.md)
* **Reddit Discussion:** [r/googlefiber - 2Gbps gateway bypass confirmed](https://www.reddit.com/r/googlefiber/comments/lscvj5/2gbps_gateway_bypass_confirmed_full_speed_working/)
* **Patch Files by JAMESMTL:** [GitHub - bnx2x patches](https://github.com/JAMESMTL/snippets/tree/master/bnx2x/patches)
* **Debian/Ubuntu Procedure by JAMESMTL:** [GitHub - bnx2x Ubuntu DKMS README](https://github.com/JAMESMTL/snippets/blob/master/bnx2x/ubuntu/README-dkms.md)
* **Procedure by tonusoo:** [GitHub - koduinternet-cpe](https://github.com/tonusoo/koduinternet-cpe/blob/main/README.md)
* **OPNsense Forum:** [OPNsense BCM57810S Thread](https://forum.opnsense.org/index.php?topic=13664.msg62951#msg62951)
* **OPNsense No Carrier Issue:** [OPNsense MA5671A No Carrier Thread](https://forum.opnsense.org/index.php?topic=39696.0)
* **FreeBSD Source:** [FreeBSD bxe driver source](https://github.com/freebsd/freebsd-src/tree/main/sys/dev/bxe)
* **FreeBSD & Various Distros (Tutorial & Precompiled Modules):** [bxe.c-maxwell.net](https://bxe.c-maxwell.net/en/Opnsense/modified_modules)

---

## Link States

Check MA5671A states: `onu lanpsg 0` + `onu ploamsg`

**GPON States & Theory:**
* [Huawei Enterprise - GPON Introduction & Common PLOAM Messages](https://forum.huawei.com/enterprise/en/gpon-introduction-common-ploam-message-using-in-gpon-system/thread/667284668879355904-667213871523442688)
* [DrayTek - GPON Fibre ONU Subscriber Modem Activation](https://www.draytek.co.uk/information/blog/gpon-fibre-onu-subscriber-modem-activation)

### `onu lanpsg -h`

```text
root@SFP:~# onu lanpsg -h
Long Form: lan_port_status_get
Short Form: lanpsg
Input Parameter - uint32_t pport
Output Parameter
- enum onu_errorcode errorcode
- uint32_t pport
- enum lan_mode_interface mode
   LAN_MODE_OFF = 0
   LAN_MODE_GPHY = 1
   LAN_MODE_EPHY = 2
   LAN_MODE_SGMII = 3
   LAN_MODE_SGMII_FAST = 4
   LAN_MODE_RGMII_MAC = 5
   LAN_MODE_RMII_MAC = 6
   LAN_MODE_RMII_PHY = 7
   LAN_MODE_GMII_MAC = 8
   LAN_MODE_GMII_PHY = 9
   LAN_MODE_MII_MAC = 10
   LAN_MODE_MII_PHY = 11
   LAN_MODE_TMII_MAC = 12
   LAN_MODE_TMII_PHY = 13
   LAN_MODE_TBI_SERDES = 14
   LAN_MODE_TBI_AUTODETECT = 15
- uint32_t enable
- enum lan_phy_status link_status
   LAN_PHY_STATUS_OFF = 0
   LAN_PHY_STATUS_DOWN = 1
   LAN_PHY_STATUS_10_UP = 2
   LAN_PHY_STATUS_100_UP = 3
   LAN_PHY_STATUS_1000_UP = 4
   LAN_PHY_STATUS_2500_UP = 5
   LAN_PHY_STATUS_NONE = 6
   LAN_PHY_STATUS_UNKNOWN = 255
- enum lan_mode_duplex phy_duplex
   LAN_PHY_MODE_DUPLEX_AUTO = 0
   LAN_PHY_MODE_DUPLEX_FULL = 1
   LAN_PHY_MODE_DUPLEX_HALF = 2
   LAN_PHY_MODE_DUPLEX_UNKNOWN = 3
```

### `onu ploamsg -h`

```text
root@SFP:~# onu ploamsg -h
Long Form: ploam_state_get
Short Form: ploamsg
Output Parameter
- enum onu_errorcode errorcode
- enum ploam_state curr_state
   PLOAM_STATE_O0 = 0
   PLOAM_STATE_O1 = 1 (init)
   PLOAM_STATE_O2 = 2 (standby/holding)
   PLOAM_STATE_O3 = 3 (serial number)
   PLOAM_STATE_O4 = 4 (ranging/distance measuring)
   PLOAM_STATE_O5 = 5 (operational/running)
   PLOAM_STATE_O6 = 6 (popup)
   PLOAM_STATE_O7 = 7 (urgent halt)
- enum ploam_state previous_state
   PLOAM_STATE_O0 = 0
   PLOAM_STATE_O1 = 1
   PLOAM_STATE_O2 = 2
   PLOAM_STATE_O3 = 3
   PLOAM_STATE_O4 = 4
   PLOAM_STATE_O5 = 5
   PLOAM_STATE_O6 = 6
   PLOAM_STATE_O7 = 7
- uint32_t elapsed_msec
```

---

## PPPoE Connection & States

### Setup & Debugging
1. Create `vlan01`
2. Create PPPoE connection $\rightarrow$ related to VLAN
3. Assign interface $\rightarrow$ PPPoE
4. **Debugging:** `dmesg`, `/var/log/messages.log`, `tcpdump -vvvvvv -i xxxxx`

### References & Discovery Phases
* [Huawei Enterprise - WAN Basics: PPPoE](https://forum.huawei.com/enterprise/en/wan-basics-pppoe/thread/667246677108604928-667213852955258880)
* [Wikipedia - PPPoE (IT)](https://it.wikipedia.org/wiki/PPPoE)

| Acronym | Full Name |
| :--- | :--- |
| **PADI** | PPPoE Active Discovery Initiation |
| **PADO** | PPPoE Active Discovery Offer |
| **PADR** | PPPoE Active Discovery Request |
| **PADS** | PPPoE Active Discovery Session-confirmation |
| **PADT** | PPPoE Active Discovery Termination |

---

## Troubleshooting & Common Issues

### 1. Interface keeps going down if SFP is not connected to fiber (`tx_fault`)
Get a patch which disables the `tx-fault` check, recompile, and check `modprobe`.  
`tx_fault` mask values: `0` = disabled, `1` or `2` = enabled for single port, `3` = enabled for both ports.

* **Debian-based** (`/etc/modprobe.d/txfault_patch.conf`):
  ```ini
  options bnx2x debug=0x4102034
  options bnx2x mask_tx_fault=3
  ```

* **BSD-based** (`/boot/loader.conf.local`):
  ```ini
  # Fix states issues
  hw.bxe.interrupt_mode="1"
  net.inet.tcp.tso="0"

  # Force load module
  if_bxe_load="YES"

  # TX_FAULT MASK
  hw.bxe.mask_tx_fault=3
  hw.bxe.debug=0x00000041
  ```

### 2. Interface keeps negotiating to 1000Mbps (check both sides)

* **Ethernet side:**
  ```bash
  # Linux
  ethtool -s enp2s0f1 speed 2500
  ethtool enp2s0f1

  # FreeBSD / OPNsense
  ifconfig bxe1 media 2500Base-X mediaopt fullduplex
  ```

* **SFP side:**
  ```bash
  fw_setenv sgmii_mode 5
  # Check with the following command for link_status=5:
  onu lanpsg 0
  ```

### 3. GPON access from Debian host
*(Modded MA5671A SFP has IP `192.168.1.10` and no DHCP)*

In `/etc/network/interfaces`:
```text
auto enp2s0f1
iface enp2s0f1 inet static
       address 192.168.1.1/24
       gateway 192.168.1.1
```

### 4. SSH to SFP stick: Deprecated algorithms error
> **Error:** `Unable to negotiate with 192.168.1.10 port 22: no matching key exchange method found. Their offer: diffie-hellman-group14-sha1,diffie-hellman-group1-sha1,kexguess2@matt.ucc.asn.au`

Connect using legacy key exchange and host key algorithms (**Credentials:** `root:admin123`):
```bash
ssh -oKexAlgorithms=+diffie-hellman-group1-sha1 -oHostKeyAlgorithms=+ssh-dss root@192.168.1.10
# OR
ssh -oKexAlgorithms=+diffie-hellman-group1-sha1 -oHostKeyAlgorithms=+ssh-rsa root@192.168.1.10
```

### 5. OPNsense upgrade failed
> **Error:**
> ```text
> Installing kernel-24.7.3-amd64.txz...rm: /boot/kernel.old/if_bxe.ko: Operation not permitted
> rm: /boot/kernel.old: Directory not empty
>  failed, rm error 0
> ```

**Solution:** You forgot to remove the system immutable flag before upgrading:
```bash
chflags noschg /boot/kernel/if_bxe.ko
```
Upgrade everything, copy the modified module back into place, and set the immutable flag again (`chflags schg /boot/kernel/if_bxe.ko`).

---

**Big thanks to the original posters and all the people who contributed—they did an awesome work!**
