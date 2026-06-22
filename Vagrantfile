Vagrant.configure("2") do |config|
  # Create Oracale Linux 9 basebox
  config.vm.box = "generic/oracle9" 

  # Client Node
  config.vm.define "dc-node1" do |node1|
    node1.vm.hostname = "dc-node1"
    node1.vm.network "private_network", ip: "192.168.56.11"
    node1.vm.network "private_network", ip: "192.168.70.11"
    node1.vm.provider "virtualbox" do |vb|
      vb.memory = "1024"
      vb.cpus = 1
    end
  end

  # Storage Node
  config.vm.define "dc-node2" do |node2|
    node2.vm.hostname = "dc-node2"
    node2.vm.network "private_network", ip: "192.168.56.12"
    node2.vm.network "private_network", ip: "192.168.70.12"
    node2.vm.provider "virtualbox" do |vb|
      vb.memory = "1024"
      vb.cpus = 1
      
      # Create 10GB virutal disk and add  
      disk_path = "./shared_disk.vdi"
      unless File.exist?(disk_path)
        vb.customize ['createhd', '--filename', disk_path, '--size', 10240]
      end
      vb.customize ['storageattach', :id, '--storagectl', 'SATA Controller', '--port', 1, '--device', 0, '--type', 'hdd', '--medium', disk_path]
    end
  end
end
