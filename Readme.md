# Ceph Home Lab

Create your own multi-node Ceph cluster on a single workstation and practice real-world operations in a safe environment. This guide walks you through provisioning the lab, deploying Ceph with Ansible, and exploring ongoing Day-2 workflows.

---

## 📌 Overview
- **Goal:** Build a 3-node Ceph cluster plus a dedicated Ansible controller using Vagrant and VirtualBox.
- **What you learn:** Provisioning, configuration management, verification commands, and daily operational tasks.
- **Why it exists:** Hands-on time is the fastest way to demystify Ceph. A repeatable lab lowers the barrier for experimentation.

![Ceph home lab topology](./ceph-entrytask.png)

---

## ✅ Prerequisites
- **Virtualisation:** [VirtualBox](https://www.virtualbox.org/wiki/Downloads) or VMware.
- **Automation:** [Vagrant](https://www.vagrantup.com/downloads.html)
- **Host resources:** At least 16 GB RAM and 60 GB of free disk space are recommended for a smooth experience.

### Install Vagrant dependencies
```bash
# Host machine
vagrant plugin install vagrant-hostmanager
vagrant plugin list
vagrant box add bento/ubuntu-16.04
```

---

## 🛠️ Provision the virtual machines

1. **Create a working directory on the host:**
   ```bash
   sudo mkdir -p /opt/vagrant-ceph
   cd /opt/vagrant-ceph
   ```

2. **Create and edit the `Vagrantfile`:**
   ```bash
   cat <<'VF' > Vagrantfile
   nodes = [
     { :hostname => 'ansible', :ip => '192.168.0.40', :ip_pub => '192.168.1.40', :box => 'xenial64' },
     { :hostname => 'osd1',  :ip => '192.168.0.51', :ip_pub => '192.168.1.51', :box => 'xenial64', :ram => 1024, :osd => 'yes' },
     { :hostname => 'osd2',  :ip => '192.168.0.52', :ip_pub => '192.168.1.52', :box => 'xenial64' , :ram => 1024, :osd => 'yes' },
     { :hostname => 'osd3',  :ip => '192.168.0.53', :ip_pub => '192.168.1.53', :box => 'xenial64' , :ram => 1024, :osd => 'yes' }
   ]

   Vagrant.configure("2") do |config|
     nodes.each do |node|
       config.vm.define node[:hostname] do |nodeconfig|
         nodeconfig.vm.box = "bento/ubuntu-16.04"
         nodeconfig.vm.hostname = node[:hostname]
         nodeconfig.vm.network :private_network, ip: node[:ip]

         memory = node[:ram] ? node[:ram] : 512;
         nodeconfig.vm.provider :virtualbox do |vb|
           vb.customize [
             "modifyvm", :id,
             "--memory", memory.to_s,
           ]
           if node[:osd] == "yes"
               #/dev/sdb
               vb.customize [ "createhd", "--filename", "disk_osd-sdb-#{node[:hostname]}", "--size", "5000" ]
               vb.customize [ "storageattach", :id, "--storagectl", "SATA Controller", "--port", 3, "--device", 0, "--type", "hdd", "--medium", "disk_osd-sdb-#{node[:hostname]}.vdi" ]

               #/dev/sdc
               vb.customize [ "createhd", "--filename", "disk_osd-sdc-#{node[:hostname]}", "--size", "5000" ]
               vb.customize [ "storageattach", :id, "--storagectl", "SATA Controller", "--port", 4, "--device", 0, "--type", "hdd", "--medium", "disk_osd-sdc-#{node[:hostname]}.vdi" ]

               #/dev/sdd
               vb.customize [ "createhd", "--filename", "disk_osd-sdd-#{node[:hostname]}", "--size", "5000" ]
               vb.customize [ "storageattach", :id, "--storagectl", "SATA Controller", "--port", 5, "--device", 0, "--type", "hdd", "--medium", "disk_osd-sdd-#{node[:hostname]}.vdi" ]
           end
         end
       end
       config.hostmanager.enabled = true
       config.hostmanager.manage_guest = true
     end
   end
   VF
   ```

3. **Start the environment:**
   ```bash
   vagrant up
   vagrant status
   ```

4. **Useful lifecycle commands:**
   ```bash
   vagrant halt     # Gracefully stop the lab VMs
   vagrant up       # Resume the lab
   vagrant destroy --force  # Remove the environment when finished
   ```

---

## 🧰 Configure the Ansible controller
1. **Access the controller VM (credentials: vagrant/vagrant):**
   ```bash
   vagrant ssh ansible
   ```
2. **Install Ansible and dependencies:**
   ```bash
   sudo apt-add-repository ppa:ansible/ansible-2.8
   sudo apt-get update && sudo apt-get install ansible -y
   ```
3. **Configure passwordless SSH from the controller to the OSD nodes:**
   ```bash
   ssh-keygen
   ssh-copy-id osd1
   ssh-copy-id osd2
   ssh-copy-id osd3
   ```
4. **Define the inventory:**
   ```bash
   sudo tee /etc/ansible/hosts <<'INV'
   [mons]
   osd1
   osd2
   osd3

   [mgrs]
   osd1

   [rgws]
   osd1
   osd2
   osd3

   [osds]
   osd1
   osd2
   osd3

   [ceph:children]
   mons
   osds
   mgrs
   INV
   ```
5. **Smoke-test connectivity:**
   ```bash
   ansible mons -m ping
   ansible osds -a 'uname -r'
   ```

---

## 📦 Install ceph-ansible and supporting packages
```bash
git clone https://github.com/ceph/ceph-ansible.git
cd ceph-ansible
git checkout stable-3.2
sudo cp -a ./* /etc/ansible/

sudo apt-get update -y
sudo apt-get install python-pip -y
sudo pip install --upgrade pip
sudo pip install notario netaddr
```

Create helper directories:
```bash
sudo mkdir -p /etc/ansible/group_vars
sudo mkdir -p /etc/ansible/fetch
sudo chown vagrant /etc/ansible/fetch
```

---

## ⚙️ Configure Ceph group variables
`/etc/ansible/group_vars/ceph`
```yaml
ceph_origin: 'repository'
ceph_repository: 'community'
ceph_mirror: http://download.ceph.com
ceph_stable: true
ceph_stable_key: https://download.ceph.com/keys/release.asc
ceph_stable_release: mimic
ceph_stable_repo: "{{ ceph_mirror }}/debian-{{ ceph_stable_release }}"
monitor_interface: eth1          # Update after checking `ip addr` inside the VMs
monitor_address_block: 192.168.1.0/24
public_network: 192.168.1.0/24
cluster_network: 192.168.0.0/24
radosgw_address_block: 192.168.1.0/24
```

`/etc/ansible/group_vars/osds`
```yaml
osd_scenario: lvm
lvm_volumes:
  - data: /dev/sdb
  - data: /dev/sdc
  - data: /dev/sdd
```

---

## 🚀 Deploy Ceph
```bash
cd /etc/ansible
sudo mv site.yml.sample site.yml
ansible-playbook -K site.yml
```

---

## 🔍 Validate the cluster
```bash
vagrant ssh osd1

ceph -s
ceph health detail
ceph df
ceph quorum_status
ceph mon stat
ceph osd stat
ceph osd tree
ceph mds stat
```

Celebrate—you now have a working Ceph lab! This environment is perfect for testing upgrades, new features, and failure scenarios without impacting production.

---

## 🧭 Day-2 operations roadmap
Use the running lab to explore real operational workflows.

### High-level operational playbooks
- Review the official guidance on monitoring, operating, and user management:  
  https://docs.ceph.com/docs/master/rados/operations/operating/
- Understand health checks and alerting:  
  https://docs.ceph.com/docs/master/rados/operations/health-checks/
- Dive into monitoring placement groups (PGs) and OSDs:  
  https://docs.ceph.com/docs/master/rados/operations/monitoring-osd-pg/
- Build dashboards and telemetry:  
  https://docs.ceph.com/docs/master/rados/operations/monitoring/
- Manage users, caps, and keys:  
  https://docs.ceph.com/docs/master/rados/operations/user-management/

### Low-level maintenance tasks
- Add or remove OSDs safely: https://docs.ceph.com/docs/master/rados/operations/add-or-rm-osds/
- Manage monitor quorum: https://docs.ceph.com/docs/master/rados/operations/add-or-rm-mons/
- Inspect device health and smart data: https://docs.ceph.com/docs/master/rados/operations/devices/
- Control the cluster from the CLI and dashboard: https://docs.ceph.com/docs/master/rados/operations/control/

### Data placement and optimisation
- Pool design fundamentals: https://docs.ceph.com/docs/master/rados/operations/pools/
- Erasure coding vs. replication: https://docs.ceph.com/docs/master/rados/operations/erasure-code/
- PG sizing and the balancer: https://docs.ceph.com/docs/master/rados/operations/balancer/
- Placement group mappings and upmaps: https://docs.ceph.com/docs/master/rados/operations/upmap/
- Master the CRUSH map:  
  https://docs.ceph.com/docs/master/rados/operations/crush-map/  
  https://docs.ceph.com/docs/master/rados/operations/crush-map-edits/

### Troubleshooting drills
- Monitor failures: https://docs.ceph.com/docs/master/rados/troubleshooting/troubleshooting-mon/
- OSD diagnostics: https://docs.ceph.com/docs/master/rados/troubleshooting/troubleshooting-osd/
- PG recovery: https://docs.ceph.com/docs/master/rados/troubleshooting/troubleshooting-pg/
- Log analysis and debugging: https://docs.ceph.com/docs/master/rados/troubleshooting/log-and-debug/
- Performance profiling:  
  https://docs.ceph.com/docs/master/rados/troubleshooting/cpu-profiling/  
  https://docs.ceph.com/docs/master/rados/troubleshooting/memory-profiling/

### Additional Day-2 exercises
- Simulate an OSD failure, replace the disk, and verify recovery timelines.
- Expand the cluster by adding a new OSD node and rebalance data.
- Enable and tune the `ceph balancer` module to even out PG distribution.
- Practice rolling updates of Ceph packages using `cephadm` or traditional package managers.
- Configure the RADOS Gateway and verify S3-compatible access.
- Experiment with MGR modules (Prometheus, Dashboard) and collect metrics.
- Test backup strategies by exporting and restoring the CRUSH map and keyrings.

---

## 🧪 Suggested lab exercises
1. **Baseline monitoring:** Capture `ceph -s` outputs over time to observe recovery operations.
2. **Failure scenarios:**
   - Stop an OSD service, watch PG states, and bring it back online.
   - Power off a monitor VM and restore quorum.
3. **Capacity planning:** Create new pools with different replication factors and measure utilisation.
4. **Performance testing:** Use `rados bench` to generate load and observe the impact on PG states.
5. **Automation:** Write an Ansible ad-hoc command to gather disk SMART data from all OSDs.

---

## 🧠 Common operational tasks & best practices
- **Balance placement groups (PGs):**
  - Enable the balancer module (`ceph balancer on`) and evaluate modes (`upmap`, `crush-compat`).
  - Regularly review `ceph balancer status` to ensure PGs remain evenly distributed.
- **Plan and test upgrades:**
  - Stage upgrades in the lab first, following the [official upgrade guide](https://docs.ceph.com/en/latest/releases/octopus/).  
    Validate each step with `ceph versions` and health checks before moving to production.
- **Tune I/O schedulers:**
  - For HDD-backed OSDs, set the Linux scheduler to `noop` or `none` to minimise latency spikes:  
    `echo none | sudo tee /sys/block/sdX/queue/scheduler`.
  - Automate scheduler settings via udev rules to survive reboots.
- **Maintain configuration management:** Track all overrides and custom configs in version control (e.g., `/etc/ceph/ceph.conf` templates).
- **Monitor utilisation:** Use `ceph df detail` and dashboards to catch hot spots early.
- **Protect critical data:** Backup keyrings, CRUSH map, and monitor stores before major changes.
- **Document runbooks:** Write down recovery procedures after each exercise—you will thank yourself later.

---

## 🧹 Clean up
When you are finished experimenting, tear down the lab:
```bash
vagrant destroy --force
```

Contributions and suggestions are welcome—have fun and let your laptop (gently) burn! 😄
