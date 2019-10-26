1. Install realmd:
sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd

2. Join the domain
realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local
realm list

3. Enter command 'realm list' to make sure it worked. 

