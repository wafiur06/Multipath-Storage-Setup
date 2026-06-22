Multipath iSCSI Storage Setup Oracle Linux Lab
Environment Setup Overview

    Oracle Linux nodes
    isolated storage networks
    shared iSCSI storage disk
    Dual network paths for multipath testing

🏗️ Architecture Diagram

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

⚙️ Prerequisites

    Must have VirtualBox and Vagrant installed

Lab Environment Setup

Change Directory to Your VagrantFile Directory

# Use the command below to provision the lab
vagrant up
# SSH into both node
vagrant ssh dc-node1
vagrant ssh dc-node2

Phase 01: Configure the Storage Target Server dc-node2

Step 1: Install Target Subsystem Utilities

sudo dnf install -y targetcli

Step 2: Clean and Reconfigure the Target Engine

# Open the interactive layout tool
sudo targetcli

Inside the interactive prompt (/>), execute these precise configuration commands line-by-line:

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
/iscsi/iqn.2026-05.storage.local:target1/tpg1/acls create 1988-12.com.oracle:dc-node1

# 6. Save modifications and exit the shell
exit

Step 3: Enable the Network Ports and Restart the Service

sudo firewall-cmd --add-service=iscsi-target --permanent
sudo firewall-cmd --reload
sudo systemctl restart target
sudo systemctl enable target

Phase 02: Configure the Client Node (dc-node1)

Step 1: Install the Multipath and Network Storage Engines

sudo dnf install -y device-mapper-multipath iscsi-initiator-utils

Step 2: Establish the Client Identity Name

echo "InitiatorName=iqn.1988-12.com.oracle:dc-node1" | sudo tee /etc/iscsi/initiatorname.iscsi

Step 3: Initialize the Multipath System Topology

sudo mpathconf --enable --with_multipathd y

Step 4: Discover and Log In to the Storage Targets

# Force rediscovery over both paths
sudo iscsiadm -m discovery -t sendtargets -p 192.168.56.12
sudo iscsiadm -m discovery -t sendtargets -p 192.168.70.12

# Establish active concurrent sessions
sudo systemctl restart iscsid iscsi
sudo iscsiadm -m node -l

Phase 03: Verify and Mount the Multipath Storage Array

Step 1: Confirm Multipath Device Maps

sudo multipath -ll

Step 2: Format and Mount the Unified Target

#verify
lsblk
# Create an XFS file system directly on the multipath device mapper path
sudo mkfs.xfs /dev/mapper/mpathb

# Mount the device mapping onto your system
sudo mkdir -p /mnt/shared_storage
sudo mount /dev/mapper/mpathb /mnt/shared_storage

Step 3: Verify Disk Allocation Space

df -h /mnt/shared_storage

Phase 04: Automating and Troubleshooting Boot Persistence

Step 1: Synchronize Network Dependencies

sudo systemctl enable NetworkManager-wait-online.service

Step 2: Configure an Automated Storage Login Hook

sudo tee -a /etc/rc.d/rc.local << 'EOF'
# Force log in to all iSCSI targets and wait 2 seconds for paths to settle
sudo iscsiadm -m node -l > /dev/null 2>&1
sleep 2
# Force systemd to process /etc/fstab and mount the multipath volume
sudo mount -a
EOF
# Grant Execution Rights to the Startup Script
sudo chmod +x /etc/rc.d/rc.local

Step 3: Verify the Safe Network Mount Table Rules

sudo vi /etc/fstab

Verify or append this exact entry at the bottom of your file [OL8-STORDEV]:

/dev/mapper/mpathb  /mnt/shared_storage  xfs  _netdev,defaults,nofail  0  0

Step 4: Perform the Final Validation Check

sudo reboot

Wait 30 seconds, reconnect via vagrant ssh dc-node1, and check your storage structure right away:

lsblk

