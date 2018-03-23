## Easy way
* Choose your favorite linux distribution for Raspberry PI. We recommend [raspbian](https://www.raspberrypi.org/downloads/raspbian/).
* Connect your raspberry or raspberries to network using cable.
* Find out IPs addresses of raspberries
* Modify `$project-repository/Habarama/ansible/hosts/network_setup_hosts/hosts` to fit your configuration
* Run: 
```
cd $project-repository/Habarama/ansible
ansible-playbook -i hosts/network_setup_hosts/hosts_test playbooks/raspberry/configureNetwork.yml
```
* Now you are all good to go install [Habarama client](Raspberry)

### Gepardec Intern
* A configured image is provided on the NAS: Gepardec/Hogarama/raspbian_ssh_enabled_wifi_configured.img
* Copy the image to the sd-card: sudo dd if=raspbian_ssh_enabled_wifi_configured.img of=/dev/mmcblk0 status=progress

### From Scratch
Download raspberrian (with or without GUI)
https://www.raspberrypi.org/downloads/raspbian/
Put the sd-card into the laptop.
Console:
* df (the last three directories are from the sd-card)
* ls /dev/ (shows the partitions, mmc* from the sd-card)
* sudo umount /run/media/<username>/* (unmouts the Filesystems)
* unzip <Filename>.zip downloaded File
* parted <image_name>.img
   * unit B
   * print 
   * The partition-tables are shown, with number 1 and 2.
* ^C to break out
* mkdir boot (create directory for the system)
* sudo mount -o loop,offset=4194304 <imageName>.img boot (The offset is the same number as the beginningbyte of the partition 1)
* cd boot, touch ssh (create a ssh-File for the possibility to connect to raspi via ssh)
* cd .. && sudo umount boot
* sudo mount -o loop,offset=47185920 <imageName>.img boot (The offset is the same number as the beginningbyte of the partition 2)
* cd boot
* sudo vi /etc/wpa_supplicant/wpa_supplicant.conf (Change the configuration for the wifi)
```
country=GB
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
        ssid="{SSID}"
        scan_ssid=1
        psk="{PASSWORD}"
        mode=0
        proto=WPA2
        key_mgmt=WPA-PSK
        pairwise=CCMP
        group=CCMP
        auth_alg=OPEN
        id_str="raspi"
        priority=1
}
//change SSID and PASSWORD!
```

* cd .. && sudo umount boot
* df (shows that nothing is mounted)
* sudo dd if=2017-04-10-raspbian-jessie-lite.img of=/dev/mmcblk0 status=progress
* sync


Raspberry:
pi/raspberry. Change to germany keyboard layout:
* sudo vi /etc/default/keyboard ==> change en --> de and reboot