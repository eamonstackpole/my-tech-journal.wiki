# Overview



## Windows
* Go to Services to see if SSH is running
* Make sure Windows Update is enabled to download SSH if needed.

# Notes
## Issues
* Issue with DNS **(RESOLVED)**
* * need to make sure that in netplan config file that the search option is set to the domain. 
* Issue with Semuadmin
* * github for the role download is gone [Link to Semuadmin github](https://github.com/semuconsulting/ansible_webmin_role)

# Commands
* sudo mkhomedir-helper (user):

# Sources
* [DNS Solution](https://askubuntu.com/questions/1402116/netplan-dns-nameserver-setting-not-being-applied)
* [NGinx Role](https://galaxy.ansible.com/ui/standalone/roles/geerlingguy/nginx/)