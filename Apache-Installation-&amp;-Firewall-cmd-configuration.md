Installing Apache:
1. Install httpd
yum install httpd

2. Enable httpd
systemctl enable httpd

3. Start httpd
systemctl start httpd

Firewall Configuration:

1. Add ports 80 and 443 to the firewall, permanently
firewall-cmd --add-port=(port#)/(protocol) --permanent

2. Reload the firewall
firewall-cmd --reload

3. List the firewall commands to make sure it worked
firewall-cmd --list-all