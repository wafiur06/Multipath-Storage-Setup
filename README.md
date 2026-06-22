
```
# Multipath iSCSI Storage Setup - Oracle Linux Lab

## 📌 Environment Setup Overview
This project demonstrates how to set up an iSCSI storage target and initiator using Oracle Linux 9. It focuses on implementing **Multipath I/O** across dual isolated network paths to ensure high availability and network redundancy.

* **Operating System:** Oracle Linux 9 (via Vagrant)
* **Networking:** Isolated dual storage networks
* **Storage:** Shared iSCSI storage disk (10GB VDI)
* **Core Concept:** Dual network paths for multipath failover testing

---

## 🏗️ Architecture Diagram

```text
                          +----------------------------------+
                          |           dc-node2               |
                          |        (iSCSI Target)            |
                          |----------------------------------|
                          |  Oracle Linux 9                  |
                          |                                  |
                          |  iSCSI Target IQN:               |
                          |  iqn.2026-05.storage.local:target1
                          |                                  |
                          |  Shared Disk Backend             |
                          |  /dev/sdb (10GB VDI)             |
                          +----------------------------------+
                               |                  |
                Path-A --------|                  |-------- Path-B
                               |                  |
                     192.168.56.12         192.168.70.12
                               |                  |
               ==================      ==================
                 storage_net1             storage_net2
               ==================      ==================
                               |                  |
                     192.168.56.11         192.168.70.11
                               |                  |
                          +----------------------------------+
                          |           dc-node1               |
                          |      (iSCSI Initiator)           |
                          |----------------------------------|
                          | Oracle Linux 9                   |
                          |                                  |
                          | iscsiadm + multipathd            |
                          |                                  |
                          | Multiple iSCSI Sessions          |
                          |                                  |
                          | /dev/sdb + /dev/sdc              |
                          |        ↓                         |
                          |  Multipath Device                |
                          |  /dev/mapper/mpatha              |
                          +----------------------------------+

```

---

## ⚙️ Prerequisites

Before starting, ensure you have the following installed on your host machine:

* [VirtualBox](https://www.virtualbox.org/)
* [Vagrant](https://www.vagrantup.com/)

---

## 🚀 Lab Environment Setup

1. Clone or download this repository.
2. Change the directory to where your `Vagrantfile` is located.
3. Use the following commands to provision the lab and SSH into the nodes:

```bash
# Provision the Vagrant lab environment
vagrant up

# Open two separate terminals to SSH into both nodes
vagrant ssh dc-node1
vagrant ssh dc-node2

```

---

## Phase 01: Configure the Storage Target Server (`dc-node2`)

**Step 1: Install Target Subsystem Utilities**

```bash
sudo dnf install -y targetcli

```

**Step 2: Clean and Reconfigure the Target Engine**
Open the interactive layout tool:

```bash
sudo targetcli

```

Inside the interactive prompt (`/>`), execute these exact configuration commands line-by-line:

```bash
# 1. Clear any broken auto-generated configurations
/iscsi/iqn.2026-05.storage.local:target1/tpg1/portals/ delete 0.0.0.0 3260

# 2. Register the raw 10GB drive as a block backend storage object
/backstores/block create name=shared_lun0 dev=/dev/sdb

# 3. Bind the block storage disk to LUN 0
/iscsi/iqn.2026-05.storage.local:target1/tpg1/luns create /backstores/block/shared_lun0

# 4. Create explicit individual portals for your two isolated network subnets
/iscsi/iqn.2026-05.storage.local:target1/tpg1/portals create 192.168.56.12
/iscsi/iqn.2026-05.storage.local:target1/tpg1/portals create 192.168.70.12

# 5. Authorize access to dc-node1 using the standardized "iqn." prefix
/iscsi/iqn.2026-05.storage.local:target1/tpg1/acls create iqn.1988-12.com.oracle:dc-node1

# 6. Save modifications and exit the shell
exit

```

*(Note: Ensure the ACL name exactly matches the InitiatorName you will set in Phase 02).*

**Step 3: Enable the Network Ports and Restart the Service**

```bash
sudo firewall-cmd --add-service=iscsi-target --permanent
sudo firewall-cmd --reload
sudo systemctl enable target --now

```

---

## Phase 02: Configure the Client Node (`dc-node1`)

**Step 1: Install the Multipath and Network Storage Engines**

```bash
sudo dnf install -y device-mapper-multipath iscsi-initiator-utils

```

**Step 2: Establish the Client Identity Name**

```bash
echo "InitiatorName=iqn.1988-12.com.oracle:dc-node1" | sudo tee /etc/iscsi/initiatorname.iscsi

```

**Step 3: Initialize the Multipath System Topology**

```bash
sudo mpathconf --enable --with_multipathd y

```

**Step 4: Discover and Log In to the Storage Targets**

```bash
# Force rediscovery over both paths
sudo iscsiadm -m discovery -t sendtargets -p 192.168.56.12
sudo iscsiadm -m discovery -t sendtargets -p 192.168.70.12

# Establish active concurrent sessions
sudo systemctl restart iscsid iscsi
sudo iscsiadm -m node -l

```

---

## Phase 03: Verify and Mount the Multipath Storage Array

**Step 1: Confirm Multipath Device Maps**

```bash
sudo multipath -ll

```

**Step 2: Format and Mount the Unified Target**

```bash
# Verify the disks
lsblk

# Create an XFS file system directly on the multipath device mapper path (e.g., mpatha or mpathb)
sudo mkfs.xfs /dev/mapper/mpatha

# Mount the device mapping onto your system
sudo mkdir -p /mnt/shared_storage
sudo mount /dev/mapper/mpatha /mnt/shared_storage

```

**Step 3: Verify Disk Allocation Space**

```bash
df -h /mnt/shared_storage

```

---

## Phase 04: Automating and Troubleshooting Boot Persistence

**Step 1: Synchronize Network Dependencies**

```bash
sudo systemctl enable NetworkManager-wait-online.service

```

**Step 2: Configure an Automated Storage Login Hook**

```bash
sudo tee -a /etc/rc.d/rc.local << 'EOF'
# Force log in to all iSCSI targets and wait 2 seconds for paths to settle
sudo iscsiadm -m node -l > /dev/null 2>&1
sleep 2
# Force systemd to process /etc/fstab and mount the multipath volume
sudo mount -a
EOF

# Grant Execution Rights to the Startup Script
sudo chmod +x /etc/rc.d/rc.local

```

**Step 3: Verify the Safe Network Mount Table Rules**
Open the `fstab` file:

```bash
sudo vi /etc/fstab

```

Verify or append this exact entry at the bottom of your file (ensure the `mpath` device name matches yours):

```text
/dev/mapper/mpatha  /mnt/shared_storage  xfs  _netdev,defaults,nofail  0  0

```

**Step 4: Perform the Final Validation Check**

```bash
sudo reboot

```

Wait 30 seconds, reconnect via `vagrant ssh dc-node1`, and check your storage structure right away:

```bash
lsblk
df -h /mnt/shared_storage

```

```

```
