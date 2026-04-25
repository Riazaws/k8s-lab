Vagrant.configure("2") do |config|

  # ── Common settings for all VMs ──
  config.vm.box = "ubuntu/jammy64"   # Ubuntu 22.04
  config.vm.box_check_update = false

  # ── Master Node ──
  config.vm.define "k8s-master" do |master|
    master.vm.hostname = "k8s-master"
    master.vm.network "private_network", ip: "192.168.56.10"
    master.vm.provider "virtualbox" do |vb|
      vb.name   = "k8s-master"
      vb.memory = 2048
      vb.cpus   = 2
    end
  end

  # ── Worker Node 1 ──
  config.vm.define "k8s-worker1" do |worker1|
    worker1.vm.hostname = "k8s-worker1"
    worker1.vm.network "private_network", ip: "192.168.56.11"
    worker1.vm.provider "virtualbox" do |vb|
      vb.name   = "k8s-worker1"
      vb.memory = 2048
      vb.cpus   = 2
    end
  end

  # ── Worker Node 2 ──
  config.vm.define "k8s-worker2" do |worker2|
    worker2.vm.hostname = "k8s-worker2"
    worker2.vm.network "private_network", ip: "192.168.56.12"
    worker2.vm.provider "virtualbox" do |vb|
      vb.name   = "k8s-worker2"
      vb.memory = 2048
      vb.cpus   = 2
    end
  end

end
