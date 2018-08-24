Welcome to the devops-intro-project wiki!
https://www.arresteddevops.com

# Vagrant commands
```
$ vagrant scp local_file_path_in_HostOS [vm_name]:remote_file_path_in_GuestOS
```
The SSH session can be terminated with CTRL+D.

use this to clean up
```
vagrant global-status --prune
```

# github ssh problem: solution
```
eval `ssh-agent -s`
ssh-add .ssh/[id_rsa]
```