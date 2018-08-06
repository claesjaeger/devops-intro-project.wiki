Welcome to the devops-intro-project wiki!

## Vagrant commands
```
$ vagrant scp local_file_path_in_HostOS [vm_name]:remote_file_path_in_GuestOS
```
## SSH
```
vagrant@vagrant:~$ git clone git@github.com:claesjaeger/devops-kungfu.git
Cloning into 'devops-kungfu'...
Warning: Permanently added the RSA host key for IP address '192.30.253.113' to the list of known hosts.
Permission denied (publickey).
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
```
This is solved by using `ssh-add`
```
ssh-add .ssh/id_rsa
```
Test with `ssh -T git@github.com`
