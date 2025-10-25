This Documents the steps I took to setup pfSense on my Home Lab The tools used for this projects was Virtual Box, my Kali Linux VM (attacker), pfSense (community edition), Ubuntu (target) Once I downloaded and install the iso file on Virtual box, I went through the prompts to configure pfs. 

I ran into some networking issues where I kept getting errors during installation. I discovered the two network adapters (on virtual box were not configured correctly to where the PFS VM was able to connect to the network. I changed my adapter configuration from: Adapter 1: NAT and Adapter 2: Bridged to....Adapter 1: Internal/LAN Adapter 2: Bridge/WAN. I did a ifconfig command to find the inet ip Once PFS completed its installation, it provided the assigned ip address. 

I used my Kali VM browser and typed in that ip address. It took me to the PFS gui and prompted me for the user name and password. since this is a community edition I used the default credentials for the initial sign in and completed the steps setup PFS. From here I'm able to set rules and do a detailed configuration of my firewall with my VMs.

<img width="1920" height="1080" alt="Screenshot (3)" src="https://github.com/user-attachments/assets/a6077abd-6c94-471e-ae72-15d281010181" />
<img width="1920" height="1080" alt="Screenshot (4)" src="https://github.com/user-attachments/assets/183ed6c6-509a-495f-9455-90a690bd7959" />
<img width="1920" height="1080" alt="Screenshot (1)" src="https://github.com/user-attachments/assets/26fa4e10-08bc-4f09-8946-95eadc6cc847" />
<img width="1920" height="1080" alt="Screenshot (2)" src="https://github.com/user-attachments/assets/f47528ce-af79-49a6-ac2e-ec32a135f120" />
