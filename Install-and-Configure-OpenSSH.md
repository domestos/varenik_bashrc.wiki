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
2) On Server Side: Add the public key to file  _/home/sshuser/ssh/knon_hosts_ . For this used command:
   ` ssh-copy-id -i name_key.pub sshuser@ub`
3) Provide the private key for the Client (ssh-client uses the private key)

#Edit sshd_config 
