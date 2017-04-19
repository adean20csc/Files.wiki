# ACSD AWS Development Lab 

This project contains the Ansible playbooks and roles to deploy a:

- Bastion Host (Ubuntu - used for access to lab resources)
- Management Host (Ubuntu - hosts Jenkins and other management tools)
- CAM Host (Ubuntu - provides all CAM capabilities)
- Red Hat Enterprise Linux 6.x Host
- Red Hat Enterprise Linux 7.x Host
- Windows 2008R2 Host
- Windows 2012R2 Host

It uses the following Amazon Web Services:

- [Virtual Private Cloud (VPC)](https://aws.amazon.com/vpc/)
- [Elastic Compute Cloud (EC2)](https://aws.amazon.com/ec2/)

## Prerequisites

This project has the following prerequisites:

- Ansible => 2.2.0
- AWS EC2 Credentials for the account
- EC2 Credentials vaulted into file group_vars/all/aws_vault.yml

## AWS Credentials

Access to AWS requires the use of an access and secret key. These are stored as variables in an Ansible Vault file. First, create a `aws_vault.yml` file.

```bash
vim group_vars/all/aws_vault.yml
```

Add the following variables:

```yaml
---
ec2_access_key: 'your ec2 access key'
ec2_secret_key: 'your ec2 secret key'
```

Next encrypt the `aws_vault.yml` file.

```
ansible-vault encrypt group_vars/all/aws_vault.yml
```

Finally create a `.vault_pass.txt` in the ansible user's home folder that contains a single line with the password used to create the vault.

```bash
echo 'your_vault_password' > ~/.vault_pass.txt
```

Keep the vaulted credentials file out of Git using the .gitignore file in that folder.
* Optionally a `~/.vault_pass.txt` file `chmod 600 ...` with your vault password (only use this option if you can ensure its security - i.e. NOT on a shared system)

## Apply Playbook

### Build AWS Lab Bastion, Management and Jenkins Service
```bash
ANSIBLE_SSH_ARGS="-F ssh.cfg" ansible-playbook -i hosts site.yml --vault-password-file ~/.vault_pass.txt
```
or for demo:
```bash
ANSIBLE_SSH_ARGS="-F ssh_demo.cfg" ansible-playbook -i hosts site.yml --vault-password-file ~/.vault_pass.txt --extra-vars "site_name=slmdemo"
```

### Build CAM in AWS LAB for Unit-Testing
```bash
ANSIBLE_SSH_ARGS="-F ssh.cfg" ansible-playbook -i hosts build_cam.yml --vault-password-file ~/.vault_pass.txt
```
or for demo:
```bash
ANSIBLE_SSH_ARGS="-F ssh_demo.cfg" ansible-playbook -i hosts build_cam.yml --vault-password-file ~/.vault_pass.txt --extra-vars "site_name=slmdemo"
```

### Layer on Demo Environment (if deploying the demo site)
```bash
ANSIBLE_SSH_ARGS="-F ssh_demo.cfg" ansible-playbook -i hosts demo.yml --vault-password-file ~/.vault_pass.txt --extra-vars "site_name=slmdemo"
```

## SSH Tunneling and Proxy Access

Actual shell sessions are disabled on the Bastion SSH jumpbox, use tunnel to endpoints in the Lab using:

for an ssh target:
```bash
ssh -i username/id_rsa bastion_public_ip -l username -L port:targethost:22 -N
```
and then ssh to localhost -p port

for rdp target:
```bash
ssh -i username/id_rsa bastion_public_ip -l username -L port:targethost:3389 -N
```
and point remote desktop at localhost and port number

### Bastion
```bash
ssh -F ssh.cfg bastion.slmlab
ssh -F ssh_demo.cfg bastion.slmdemo
```

### Manager
```bash
ssh -F ssh.cfg manager1.slmlab -l ubuntu
ssh -F ssh_demo.cfg manager1.slmdemo -l ubuntu
```

### Jenkins
Establish an ssh tunnel on a free local port (e.g. 8081):
```bash
ssh -F ssh.cfg bastion.slmlab -l ubuntu -L 8081:172.16.2.10:8080 -N
ssh -F ssh_demo.cfg bastion.slmdemo -l ubuntu -L 8081:172.16.2.10:8080 -N
```
Then point your browser as http://127.0.0.1:8081 and create a user.

### Build CAM
```bash
ssh -F ssh.cfg buildcam1.slmlab -l ubuntu
ssh -F ssh_demo.cfg buildcam1.slmdemo -l ubuntu
```

## Git Subtrees

This project uses git subtrees to pull in roles from CSC GitHub

Pull updates using:
### slmcam
```bash
$ git subtree pull --prefix=roles/slmcam git@github.csc.com:Automation/ansible-slmcam-role.git master --squash
```
### slmawsinstance
```bash
$ git subtree pull --prefix=roles/slmawsinstance git@github.csc.com:Automation/ansible-slmawsinstance-role.git master --squash
```

## Deploying SLM Lab Demo Sites
The site.yml playbook defaults to a site_name of slmlab.  You can override these on the ansible command line by passing --extra-vars "site_name=slmdemo".  You will also need to reference an alternate ssh_*.cfg.

### Layering on the Demo Accessability
```bash
ANSIBLE_SSH_ARGS="-F ssh_demo.cfg" ansible-playbook -i hosts demo.yml --vault-password-file ~/.vault_pass.txt --extra-vars "site_name=slmdemo"
```
#### temp tunnel for testing nginx on bastion
```bash
ssh -F ssh_demo.cfg bastion.slmdemo -l ubuntu -L 8082:127.0.0.1:80 -N
and
ssh -F ssh_demo.cfg bastion.slmdemo -l ubuntu -L 8443:127.0.0.1:443 -N
```

#### Tunnel to Windows 2008 & 2012 host via RDP
```bash
ssh -F ssh_demo.cfg bastion.acsdlab -l ubuntu -L 3389:`ip of host`:3389 -N
```