# Contents
1. Install RancherOS on Virtualbox
2. Test the RancherOS VM
3. Make the RancherOS permanent

## Install RancherOS on Virtualbox

1. Download the RacherOS ISO from [here](https://rancher.com/docs/os/v1.x/en/installation/workstation//docker-machine/)

2. Build a new VM with the following specs
> * Name: rancherOS
> * ISO Image: Pick the one you have downloaded in Step 1
> * Type: Linux
> * Version: Other Linux (64-bit)
> * Base Memory: 2048 MB (Memory requirement for RancherOS is 1 GB)
> * Processors: 2
> * Create a Virtual Hard Disk: 20 GB
> * Network Adapter 1: NAT
> * Network Adapter 2: Bridged Network

4. Start the VM with the ISO

5. RancherOS is auto-login. I prefer to use ssh, so I have to change the password of the default account. 
```
[rancher@rancher ~]$ sudo passwd rancher
```

6. Check the IP of your RancherOS VM
```
[rancher@rancher ~]$ ip a
```

7. Login to your VM via ssh to its IP address


## Test the RancherOS VM by installing [Linux-Dash](https://afaqurk.github.io/linux-dash/#/system-status)
1. Run the Linux Dash container in System Docker
```
$ sudo system-docker run -d --net=host --name busydash husseingalal/busydash
```
2. After running the container, you can see the monitoring server by accessing `http://<IP_OF_MACHINE>`.

## Install the rancher image on Virtual Harddisk

By default, Rancher OS won’t let you login using password. When using the native Busybox console, any changes to the console will be lost after reboots, only changes to `/home` or `/opt` will be persistent. Hence, we need to ssh via key. You have to generate SSH public and private key pairs on your computer from where you are planning to access Rancher OS. 

1. Reboot the VM

2. Verify the VM
> a. `ssh` into the VM, you will not be able to ssh into the VM
> b. Verify the linux-dash using `http://<IP_OF_MACHINE>`, the Linux-Dash has disappeared

3. Generate SSH key pair on mac
> a. Open a new Terminal window <br>
> b. Type `ssh-keygen -b 4096 -t rsa` <br> 
> c. You will be prompted to enter a filename. By default, your keys will be saved as id_rsa and id_rsa.pub. Simply press Enter to confirm the default. <br>
> d. When prompted, enter a passphrase. <br>
> e. This will created a hidden directory called .ssh that contains both your public (id_rsa.pub) and private (id_rsa.) key files. <br>

2. Create `cloud-config.yml`
A [cloud-config](https://rancher.com/docs/os/v1.2/en/configuration/) file can be used to provide configuration when first booting RancherOS.

```
#cloud-config
  
ssh_authorized_keys:
- <Replace this with the contents of the `cat ~/.ssh/id_rsa.pub` command>
```

3. Upload the config file into rancher VM
```
$ sftp rancher@<IP_OF_MACHINE>
$ put cloud-config.yml
$ exit
```

4. SSH into the rancher VM by setting the password for rancher or login to the console of VM and run the command
`sudo ros install -c cloud-config.yml -d /dev/sda`
Do not reboot the VM

5. Unmount the rancher.iso on the rancher VM from the Virtualbox and reboot the VM

6. SSH into the rancher VM
`ssh rancher@<IP_OF_MACHINE>`

## Make permanent on the startup script

1. Run the Linux Dash container in System Docker as above

2. Create the `/opt/rancher/bin/start.sh` script, and add the Docker start line to launch the Docker at each startup.
```
$ sudo mkdir -p /opt/rancher/bin
$ echo "sudo system-docker start busydash" | sudo tee -a /opt/rancher/bin/start.sh
$ sudo chmod 755 /opt/rancher/bin/start.sh
```
3. Reboot the VM
`$ sudo shutdown -r now`

4. Verify the linux-dash using `http://<IP_of_machine>`

5. If you want to see what services are available, just run: `sudo ros service list`

6. Run the internal rancher-server service: 
```
sudo ros service enable rancher-server
sudo ros service up rancher-server
```
7. Goto `http://<IP_of_machine>:8080
