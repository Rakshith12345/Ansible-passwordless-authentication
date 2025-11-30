Two ways for password Authentication

1)# Ansible-passwordless-authentication
From Host Server generate ssh-keygen and type this command ssh-copy-id -f "-o IdentityFile mumbaikeypair.pem" ubuntu@13.201.57.27

Next ssh ubuntu@public_ip

2) vim /etc/ssh/sshd_config
   change passwordauthentication yes
   generate one password using sudo passwd ubuntu
   sudo systemctl restart ssh
-------------------------------------On HOST Server
   ssh-copy-id ubuntu@<ip>
   ssh ubuntu@<ip>

