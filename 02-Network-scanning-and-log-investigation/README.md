# Network scanning & log investigation

## Objective
Test to see if we can brute force our way into the hardened server

## Lab Setup
- Hypervisor: VirtualBox
- Network: Isolated NAT Network (10.0.2.0/24)
- Target Machine: Ubuntu Server (10.0.2.3) 
- Attack Machine: Kali Linux (10.0.2.4)
- Security Controls: UFW (Host Firewall), OpenSSH Hardening, Fail2Ban (Intrusion Prevention)
- Tools: Hydra

## Steps Taken
1. Used nmap `nmap -sn 10.0.2.0/24` to discover what's live on my network and 4 host were found and I run `ip a` on the attack machine to see what ip address belogned to the attack machine and also on the target machine. Run `nmap 10.0.2.3` to see which ports are open and it was only port 22.

2. Tried to brute-force my way into the server using `hydra -l kb -P text.txt ssh://10.0.2.3` and this was the output

    ![output of brute-forcing when password authentication isn't supported](screenshots/brute-force_attempt_passwordauthentication_disable.png)
 
    So basically our configuration worked as it requires public key authentication and password authentication doesn't work.

4. Changed the configuration of fail2ban from

   ![configuration of fail2ban](<screenshots/configuration.png>)

   to

   ![changed configuration of fail2ban](screenshots/changed_configuration(fail2ban).png)

   to see if it will work when we try to brute-force our way in when password authentication is on and so it doesn't ban us for a long time. Restarted the ssh   server using `sudo systemctl restart ssh` so the new configuration can apply.

6. This is before we try to brute-force when password authentication is set to yes ![current failed logins and banned ip](screenshots/current_failed_logins_banned_ip.png)

7. Tried brute-force using `hydra -l kb -P text.txt ssh://10.0.2.3` and this was the output
  ![failed attempt of brute-force](screenshots/failed_attempt_brute-force.png)

  as you can see when i try to run it again it says connection refused. So fail2ban works.

7. This is the output of failed logins and banned ip addresses
 
  ![status of current failed logins and banned ip addresses](screenshots/status_current_banned_ip.png)
  
  When I check the logs in /var/log/fail2ban.log it shows the attack machine's ip was blocked after 4 tries each time
  
  ![logs of fail2ban.log](screenshots/logs_fail2ban-1.png)

## Challenges
After changing the configuration I tried to run brute-force again and it said password authentication isn't supported so then I remember that I forgot to restart the ssh server so that the new configurations can apply, and after restarting the ssh server it worked password authentication was enabled meaning I could try to brute force my way in.

## Security Takeaway
So basically this highlights the importance harderning your server to restrict access. If you enabled password authentication and enabled root login on your server then people might try to brute-force their way in as there are many automated brute-force tools and they might get the right password which could mean someone could login as the root user and have access to sensitive information. So to prevent this is best to disable password authentication and root login. You may also use fail2ban if password authentication is enabled to try to mitigate brute-force login attempts.
