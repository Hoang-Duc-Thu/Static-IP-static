# Config IP address static using  Netplan Ubuntu 20.04

**Step 1: Check Netword Name**

- Open terminal on linux

Run:
```Bash
ip a
```
You will see the results:
- ens33 → Ethernet interface
- wlan0 → WiFi interface (if available)
- docker0 → Docker network interface

Ouput:
![alt text](image.png)

Find the network interface that you want to configure.

**Step 2: View the Netplan configration file**
Move to the **netplan** folder:
```Bash
cd /etc/netplan
```
You may see file "01-network-manager-all.yaml" ,we will be editing this file 

Output:
![alt text](image-1.png)

**Step 3: Open file "01-network-manager-all.yaml"**

Open the file using **Nano** editor:

```Bash
sudo nano 01-network-manager-all.yaml
```
Enter your Linux password

Ouput:
![alt text](image-2.png)

**Step 4: Add text**

Add the Configuration below:
```Bash
network:
  version: 2
  renderer: networkd
  ethernets:
    ens33:
      dhcp4: false
      addresses:
        - 192.168.1.100/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses:
          - 8.8.8.8
          - 1.1.1.1
```
Output:
![alt text](image-4.png)

Explanation:

- ens33 → Network interface name
- dhcp4: false → Disable automatic DHCP IP
- 192.168.1.100/24 → Static IP address
- /24 → Subnet mask 255.255.255.0
- 192.168.1.1 → Gateway router address
- 8.8.8.8, 1.1.1.1 → DNS servers

**Step 5: Apply Netplan Configuration**

Test configuration first:
```Bash
sudo netplan try
``` 
If everything works correctly, apply it:
```Bash
sudo netplan apply
```
Output:
![alt text](image-5.png)

**Step 6: Verify static IP address**
```Bash
ip a
```
Output:
![alt text](image-6.png)
