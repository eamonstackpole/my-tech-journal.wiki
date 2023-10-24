# Install Realmd
* To install Realmd, type the following command: **sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd**
# Join the Domain
* To join the Domain, use the following command (without "s): **realm join --user=your-domain-admin-username"@"yourdomain.local yourdomain.local
realm list**
* To make sure you joined the domain type **realm list**

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/fbcdeaa2-8281-4057-a43e-4ece3006ffe5)

# Issues
* Was unable to login using PUTTY, however could login with SSH (**No Solution has been found yet**)
* * Time zones were the same, system was in the domain
* * Double checked Records and PUTTY configs

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/fbdd178c-cf58-4415-967e-ad7feec6bbbc)

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/655e5911-e9ef-400e-9607-186b66594991)
