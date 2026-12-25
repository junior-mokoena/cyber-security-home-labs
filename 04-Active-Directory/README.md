# Active Directory

## Objective
I set up an Active Directory environment and applied security configurations.

## Lab setup
- Hypervisor: VirtualBox
- Network: Internal Network
- VM1 - Windows 2025 server
- VM2 - Windows 11(client)
- Domain name: test.local

## Identity & Access Setup
Created an OU for department. Then under it created OUs for the IT department, Sales department, Finance department and HR department. Under each department created security group for the departments user if it was the IT department it would be called IT_Users and if it was for sales it would be Sales_Users. Added members to the security groups for each department. This is how it looks:
   
![Departments](<screenshots/Organizational_Units.png>)

## Department Folder permission
I created a folder called Shares and inside it created folders for each department, right clicked the HR folder > Properties > Sharing tab and clicked the Advanced Sharing, ticked the share this folder then clicked Permissions. Removed Everyone and added HR_Users and ticked Change under Allow then apply then OK. I did this for other departments as well so users from different departments cannot access files from other departments. Here is when I tried to access the HR's files when I was an IT_User:

![Access denied](<screenshots/Access_denied.png>)

## Password Policy GPO
On the server I edited the Default Domain Policy and went to Computer Configuration > Policies > Windows Setting > Account Policies >   Password Policy and set the minimum password length to be 12 as before it was 7:

![Password Policy](<screenshots/Password_policy.png>)

I know the most common length was 8 but I think is better 12.

## Department Wallpaper
I changed the wallpaper of the IT department to:

![Wallpaper](<screenshots/wallpaper.png>)

I had to create a folder in the windows folder and put a wallpaper in there then allow everyone to have the permission to read it
The second step was to create a group policy for the IT department and edit it on User Configuration > Policies > Administrative Templates > Desktop > Desktop then click the Desktop Wallpaper and enable it and the path was `\\WIN-K5UC877JE1N\Wallpaper\wallpaper.jpg`. For other departments I left it as the default one.

## Control Panel    
On the server I opened gpmc.msc and clicked the Sales OU and clicked the create a GPO in this domain, and Link it here, I named it Sales - Block Control Panel. Right clicked the GPO and edit on User Configuration > Policies > Administrative Templates > Control Panel and clicked the Prohibit access to Control Panel and PC settings and enabled it. I also did the same to the HR department. I think they don't need access to the control panel. When I try to open setting it doesn't work.

## Challenges
When I tried to change the wallpaper of the IT department users, the wallpaper was black. I wondered what the problem was and when I checked the path I gave was `\WIN-K5UC877JE1N\Wallpaper\wallpaper.jpg` and my teacher said that there should be 2 backslashes so when I changed it to `\\WIN-K5UC877JE1N\Wallpaper\wallpaper.jpg` it worked. The wallpaper was visible.

## Key Takeaways
Configured the password policy so that the minimum password length can be 12 to improve password security. Each department has their folders and a person can only access their own department's files which they have permission to. Used group policy to block Control Panel and Windows setting for non-technical users.
