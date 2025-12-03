## 0. Big picture: what we’re building

Network layout (inside UTM):

```text
          [Internet]
              |
          (UTM Shared / NAT)
              |
           [pfSense]
        WAN: DHCP from host
        LAN: 10.0.0.1/24
              |
        Host-only network "LAB"
         /                    \
 [Kali attacker]       [Metasploitable2]
  DHCP from pfSense     DHCP from pfSense
```

So:

* **pfSense** = router/firewall (2 NICs: WAN+LAN)
* **Kali** = attacker box on LAN
* **Metasploitable 2** = vulnerable target on LAN

All three are **x86_64 “Emulate” VMs** in [UTM](https://mac.getutm.app/?utm_source=chatgpt.com), so they can talk to each other cleanly via a shared **Host-only LAN**.

---

## 1. Prerequisites

### 1.1 Install UTM

1. Go to the official UTM site.([UTM][1])
2. Download and install UTM (DMG or Mac App Store).
3. Move **UTM.app** to `/Applications` and open it once so macOS approves it.
4. When prompted, allow any **network-related permissions**.

> Under the hood, UTM uses **QEMU** and can **emulate x86/x64 on Apple Silicon**, which is what makes this work.([[Wikipedia](https://en.wikipedia.org/wiki/UTM_%28software%29?utm_source=chatgpt.com)][2])

### 1.2 Download the images

Do these on the host macOS:

* **Metasploitable 2**

  * Search: **“Rapid7 Metasploitable 2 download”**.
  * From Rapid7/Metasploit site or SourceForge, download the **Metasploitable 2 VM** (usually `.zip` with a `.vmdk`).([[Rapid7 Docs](https://docs.rapid7.com/metasploit/metasploitable-2/?utm_source=chatgpt.com)][3])
  * Unzip it somewhere like `~/VMs/metasploitable2/`.
  * Default creds: `msfadmin / msfadmin`.([[SourceForge](https://sourceforge.net/projects/metasploitable/?utm_source=chatgpt.com)][4])

* **Kali Linux**

  * Go to Kali’s download page and grab a **standard amd64 installer ISO** (not the prebuilt VM or ARM image).([[Kali Linux](https://www.kali.org/get-kali/?utm_source=chatgpt.com)][5])

    * Type: “Installer Images”
    * Architecture: **64-bit (amd64)**

* **pfSense CE**

  * Go to pfSense’s download page.([[pfsense.org](https://www.pfsense.org/download/?utm_source=chatgpt.com)][6])
  * Options:

    * Architecture: **AMD64 (64-bit)**
    * Installer: **CD/DVD ISO**
    * Mirror: any
  * Download and save the `.iso`.

---

## 2. Create the shared “LAB” host-only network in UTM

We’ll use a **Host-only network** so pfSense can be the DHCP server and router for Kali + Metasploitable.

In UTM (macOS, QEMU backend):([[UTM Documentation](https://docs.getutm.app/settings-qemu/devices/network/network/?utm_source=chatgpt.com)][7])

1. Open **UTM** → menu bar: **UTM → Settings…** (or add it when editing a VM; the UI varies slightly by version).
2. Find the **Network** / **Host Networks** section (QEMU docs call this “Host Network”).([[UTM Documentation](https://docs.getutm.app/settings-qemu/devices/network/network/?utm_source=chatgpt.com)][7])
3. Create a new host-only network:

   * Name: `LAB`
   * Mode: **Host Only**
   * Don’t enable DHCP here; we want **pfSense** to handle DHCP.

If your UI doesn’t expose a global host network editor, you can instead:

* On the **first VM** you make (pfSense), set one NIC to **Host Only**, tell UTM to create a new host network, and name it `LAB`.
* On the other VMs, pick the same host network name `LAB` for their NIC in Host-only mode.

---

## 3. Metasploitable 2 VM (Emulated x86)

### 3.1 Create the VM shell

1. Open **UTM** → click **“+” → Create New → Emulate**.
2. OS type: **Other** or **Linux** (depending on your UTM version).
3. Architecture: **x86_64**.
4. **Skip ISO boot** (we’re using a pre-built disk). If that’s not an option, pick any ISO now; we’ll remove it later.
5. CPU: 2 cores is plenty.
6. Memory: **1024–2048 MB**.
7. Disk:

   * Set a tiny default disk (e.g., 1 GB) – we’ll delete it.
8. Finish the wizard and create the VM.

### 3.2 Import the Metasploitable VMDK

UTM can import VMDK/VDI images as drives and will convert them to QCOW2 internally.([[Medium](https://medium.com/tales-from-the-binary-forge/migrating-an-x86-x86-64-virtual-machine-from-vmware-or-virtualbox-to-apple-silicon-using-utm-8c5a08bffe5f?utm_source=chatgpt.com)][8])

1. With the new VM selected, click **Edit**.
2. In the left sidebar, go to **Drives**.
3. Delete the placeholder hard disk UTM created (right-click → **Delete**).
4. Click **New… → Import…** (or “Import Drive”):

   * Choose the **Metasploitable 2 `.vmdk`** file.
   * Interface: `IDE` or `SATA` is fine.
   * Make sure it’s **non-removable** so it becomes the main disk.
5. Make sure this imported disk is at the **top** of the boot order.

### 3.3 Configure Metasploitable networking

Still in VM **Edit → Network** (QEMU backend):([[UTM Documentation](https://docs.getutm.app/settings-qemu/devices/network/network/?utm_source=chatgpt.com)][7])

* Add **one** network device:

  * Mode: **Host Only**
  * Host Network: **LAB** (the one you created).
  * Emulated NIC: default `virtio-net-pci` is usually fine.

> This NIC will be on the **lab LAN behind pfSense**.

### 3.4 Boot and test

1. Start the VM.
2. Metasploitable should boot straight into Ubuntu console.
3. Log in: `msfadmin / msfadmin`.([[SourceForge](https://sourceforge.net/projects/metasploitable/?utm_source=chatgpt.com)][4])
4. For now, IP might be 0.0.0.0 or something random; once pfSense is up and running DHCP, this will get a **10.0.0.x** address.

---

## 4. Kali Linux VM (Emulated x86)

We’re intentionally using the **amd64 ISO** under emulation so all three VMs share the same x86 environment and network stack.

### 4.1 Create the Kali VM

1. **+ → Create New → Emulate**.
2. OS: **Linux**.
3. Architecture: **x86_64**.
4. When asked for an ISO:

   * Select the **Kali amd64 installer ISO** you downloaded.([[Kali Linux](https://www.kali.org/get-kali/?utm_source=chatgpt.com)][5])
5. CPU: **4 cores** if your Mac can spare it (2 also works).
6. Memory: **4096 MB** or more (Kali + GUI).
7. Disk: **40–60 GB** virtual disk.

### 4.2 Kali networking

In VM **Edit → Network**:

* Add **one** NIC:

  * Mode: **Host Only**
  * Host Network: **LAB**
  * NIC model: `virtio-net-pci` (default).

This puts Kali on the same LAN as Metasploitable, and pfSense will later give it an IP and default gateway.

### 4.3 Install Kali

1. Start the VM; boot from the Kali ISO.
2. Use **Graphical Install**.
3. Partition however you like (guided “use entire disk” is fine).
4. Create a user + password.
5. Install the default tools set.
6. After installation, **eject the ISO** (remove optical drive or uncheck boot from it) and reboot into the installed system.

Once pfSense is configured (next section), Kali should show an IP like `10.0.0.10` via `ip addr`.

---

## 5. pfSense VM (Emulated x86, dual NIC)

pfSense will be your **router + firewall** between the internet (host) and the `LAB` network. pfSense is FreeBSD-based and ships as an amd64 ISO.([[pfsense.org](https://www.pfsense.org/download/?utm_source=chatgpt.com)][6])

### 5.1 Create the pfSense VM shell

1. **+ → Create New → Emulate**.
2. OS: **Other** or **BSD**.
3. Architecture: **x86_64**.
4. ISO: choose the **pfSense CE amd64 ISO**.
5. CPU: 2 cores.
6. Memory: **1024–2048 MB**.
7. Disk: **10–20 GB** is plenty.

### 5.2 pfSense networking (2 NICs)

Open **Edit → Network** for the pfSense VM and add **two** NICs:

1. **WAN NIC**

   * Mode: **Shared Network** (NAT via macOS).([[UTM Documentation](https://docs.getutm.app/settings-qemu/devices/network/network/?utm_source=chatgpt.com)][7])
   * NIC type: default `virtio-net-pci`.
   * This will get an IP via DHCP from the host’s NAT (e.g., 192.168.64.x).

2. **LAN NIC**

   * Mode: **Host Only**.
   * Host Network: **LAB**.
   * NIC type: `virtio-net-pci`.
   * This is the LAN side that Kali + Metasploitable attach to.

> Order matters: pfSense will ask you which NIC is WAN and which is LAN during initial setup. Just remember:
>
> * **NIC 1 = WAN (Shared)**
> * **NIC 2 = LAN (Host-only LAB)**

### 5.3 Install pfSense

1. Boot the pfSense VM from the ISO.
2. Accept the default **Install**.
3. Partition: auto / Guided ZFS or UFS is fine for a lab.
4. Let it install, then reboot and remove the ISO (eject in UTM).

### 5.4 Initial pfSense interface assignment

On first boot, pfSense console will ask you to assign interfaces:

* It will list two NICs (e.g. `vtnet0` and `vtnet1`).
* Assign:

  * **WAN** → the one that corresponds to the **Shared Network** NIC.
  * **LAN** → the one that corresponds to the **LAB host-only** NIC.

If you forget which is which, just try; you can re-run interface assignment from the console menu.

Then:

1. Accept default LAN IP like `192.168.1.1/24` **or** set your own (I recommend **10.0.0.1/24** to avoid conflicts).
2. Enable **DHCP on LAN**:

   * Range: `10.0.0.100` – `10.0.0.200`.

Once done, from the pfSense console you should see:

* WAN: getting an IP via DHCP from UTM’s shared/NAT network (e.g., 192.168.64.x).
* LAN: static 10.0.0.1/24 with DHCP running.

---

## 6. Wiring it all together & testing

Boot **pfSense first**, then Kali and Metasploitable.

### 6.1 Check IP addresses

On **Metasploitable**:

```bash
ifconfig
# or
ip addr
```

You should see something like:

* `eth0` → `10.0.0.101` (DHCP from pfSense)
* Gateway: `10.0.0.1`

On **Kali**:

```bash
ip addr
ip route
```

Expect:

* `eth0` → `10.0.0.100` (or similar)
* Default route → `10.0.0.1`

If either VM doesn’t get an IP:

* Check they are on **Host Only → LAB**.
* Check pfSense **LAN** is on the LAB host-only network and **DHCP is enabled**.

### 6.2 Test connectivity

From **Kali**:

```bash
ping 10.0.0.1        # pfSense LAN
ping 10.0.0.101      # Metasploitable (or whatever its IP is)
ping 8.8.8.8         # outbound internet via pfSense
```

From **Metasploitable**:

```bash
ping 10.0.0.100      # Kali
```

If pings between VMs fail but pfSense works, double-check all three VMs are indeed using the same Host-only **LAB** network.

---

## 7. Using this for Metasploit labs

Now you can:

* Run **Metasploit on Kali** and target Metasploitable’s IP (`10.0.0.101`, etc.).
* Use pfSense to:

  * Create firewall rules (e.g., block certain ports, test stealth).
  * Capture traffic with **packet capture** in the pfSense UI.
  * Simulate DMZ, VLANs, etc. later if you want to get fancy.

---

If you’d like, next step we can:

* Turn this into a **student-friendly checklist PDF**, or
* Design a couple of **intro labs** (“Verify connectivity”, “Scan with nmap”, “exploit vsftpd on Metasploitable2”, “watch traffic in pfSense capture”).

[1]: https://mac.getutm.app/?utm_source=chatgpt.com "UTM | Virtual machines for Mac"
[2]: https://en.wikipedia.org/wiki/UTM_%28software%29?utm_source=chatgpt.com "UTM (software)"
[3]: https://docs.rapid7.com/metasploit/metasploitable-2/?utm_source=chatgpt.com "Metasploitable 2"
[4]: https://sourceforge.net/projects/metasploitable/?utm_source=chatgpt.com "Metasploitable download"
[5]: https://www.kali.org/get-kali/?utm_source=chatgpt.com "Get Kali"
[6]: https://www.pfsense.org/download/?utm_source=chatgpt.com "Download pfSense Community Edition"
[7]: https://docs.getutm.app/settings-qemu/devices/network/network/?utm_source=chatgpt.com "Network"
[8]: https://medium.com/tales-from-the-binary-forge/migrating-an-x86-x86-64-virtual-machine-from-vmware-or-virtualbox-to-apple-silicon-using-utm-8c5a08bffe5f?utm_source=chatgpt.com "Migrating an x86/x86–64 Virtual Machine from VMware or ..."