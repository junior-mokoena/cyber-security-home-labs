# Linux Hardening

## Objective
I set up an Ubuntu Linux server in Virtualbox and hardened it's access. The goal was to block unauthorized connection and ban brute-force login attempts automatically.

## Lab Setup
- Hypervisor: VirtualBox
- Network: Isolated NAT Network (10.0.2.0/24)
- Target Machine: Ubuntu Server (4GB RAM)
- Security Controls: UFW (Host Firewall), OpenSSH Hardening, Fail2Ban (Intrusion Prevention)

## Steps Taken
1. Installed OpenSSH using the command `sudo apt install openssh-server`
 
2. Configured the default-deny inbound and outbound policy  and allowed traffic only at port 22/tcp using the command
  ```bash
  sudo ufw default deny incoming
  sudo ufw default deny outgoing
  sudo ufw allow 22/tcp
  sudo ufw enable
  ```
  and when I run the command `sudo ufw status verbose` the output is:
  
  ![output of sudo ufw status verbose](<screenshots/ufw_status-1.png>)

4. Generated an Ed25519 key pair authentication and copied it to the server using `ssh-copy-id kb@10.0.2.3` and tested it by logging to see if it will require a password when I try to login. 

5. Changed the configuratuion of sshd_config found in /etc/ssh/ to set PermitRootLogin to no, PasswordAuthentication to no and PubkeyAuthentication to yes.

6. Installed fail2ban using `sudo apt install fail2ban` and created a copy of jail.conf to jail.local in /etc/fail2ban/. Changed the configuration of jail.local and this is what was changed
  ![configuration of fail2ban](<screenshots/configuration.png>)

## Challenges
I wasn't aware that I changed the firewall rules to deny outgoing traffic so when I tried to install fail2ban it didn't work so I checked the firewall rules using `sudo ufw status verbose` to see what might be a problem and I found out that I denied outgoing traffic so I just fixed it by using `sudo ufw default allow outgoing` and I tried installing fail2ban and it worked. 

## Security Takeaway
By emplementing the firewall to only allow incoming traffic from port 22 we are reducing the attack surface, by changing the configuration of sshd_config to not allow root login and password authentication and allowing public key authentication we make our server secure as attackers may not use automated tools to try logging in our server. Fail2ban is just an extra measure of protection and if we did not disable password authentication it would have blocked an ip address for a certain period from trying to login to our server after it failed to login after a few attempts. The next step is to test it and here is the link where I'm gonna test it [Network scanning & log investigation](https://github.com/junior-mokoena/cyber-security-home-labs/tree/main/02-Network-scanning-and-log-investigation)
