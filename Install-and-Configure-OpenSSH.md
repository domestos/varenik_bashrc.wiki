#Update and Upgrade 
`sudo apt update && upgrade`

#Install SSH Server
`sudo apt install openssh-server`

#Check port
`netstat -t -l -n`

#Create a simple user without sudo permission for ssh connecting.
    `sudo adduser sshuser`

#Generate the keys on the Client or Server-side with a passphrase. 
1) On Server Side: Generation ssh key
   ` ssh-keygen -t rsa` (set passphrase)
2) On Server Side: Add the public key to file  _/home/sshuser/ssh/authorized_keys_ . For this used command:
   ` ssh-copy-id -i name_key.pub sshuser@hostname`
3) Provide the private key for the Client (ssh-client uses the private key)

#Edit sshd_config 
   `sudo nano /etc/ssh/sshd_config`
1) Edit port: _**Port 2222**_
2) Enable ssh_key Auth: _**PubkeyAuthentication yes**_
3) Disable root access:  _**PermitRootLogin no**_
4) Disable password access: **_PasswordAuthentication no_**
5) Disable access with empty password: _**PermitEmptyPasswords no**_

#Restar ssh service
`service sshd restart`
# Config SFTP
https://www.cloudbooklet.com/how-to-setup-sftp-chroot-jail-on-linux-google-cloud/