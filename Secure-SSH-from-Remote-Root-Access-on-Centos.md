1. Enter the commands _su techmint_ and then _sudo su -   # Drop privileges to root account_ in the server console.
2. After being logged in entering the command _vi /etc/ssh/sshd_config_ to get to the directories.
3. Search for the line that says PermitRootLogin yes, and change this yes to a no.
4. After making these changes, save the page and enter this command: _systemctl restart sshd_
5. After this is done access will be denied to the root account. 