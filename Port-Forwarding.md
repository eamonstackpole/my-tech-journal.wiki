# Port Forwarding

## Removing Static Route
* ``sudo ip route del 172.16.50.0/29 via 10.0.17.125``
* check with ``ip route``

![image](https://github.com/user-attachments/assets/b8478718-eab1-4d9e-9060-1424fdc18d7f)

## NAT configuration

## Configure Jump Box
### 
### Create Jump User
* ``useradd jump-eamon``
* ``mkhomedir_helper jump-eamon``
## Firewalls & SSH

### Jump SSH Key
![image](https://github.com/user-attachments/assets/a38cc0af-e519-49e4-9d9e-ffb8fb9da5b7)

### Copying Key to Jump
* First move to MGMT01
* Use MGMT01's ssh abilit to use the scp command

## Wazuh Agent on Jump


# Sources
* https://docs.vyos.io/en/equuleus/configuration/service/ssh.html
* https://serverfault.com/questions/63764/create-home-directories-after-create-users
 