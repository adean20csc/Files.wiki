# docker-mediacascade

This repository contains the files necessary to build the slmzsync Docker container. This container will be scheduled to run a daily sync of the CAM /depot with an upstream media server.

## slm_mdeiacascade_ro_deployment_key_rsa

This is the deployment key that is used by the container to access the github.csc.com/Automation/ansible-mediacasade-role repository. It is added to the container in the Dockerfile and renamed to id_rsa:

```
ADD slm_mediacascade_ro_deployment_key_rsa /tmp/id_rsa
```

## Dockerfile




## Requirements

Since this project requires considerable amount of dependencies we currently require the use of a container.  Using Docker and docker-compose eases the requirements.
Use the most current version available of both Docker and docker-compose.  The links below describe how to install each requirement.

- [Docker](https://docs.docker.com/engine/installation/)
- [docker-compose](https://docs.docker.com/compose/install/)


## Execution of container
First things first we need to clone the project.

```bash
git clone https://github.csc.com/isrc/DevCloud.git
```

Next lets use `docker-compose` to build and run the container:

```bash
cd DevCloud
docker-compose run devcloud
```

After the build completes you should be dropped into a bash shell running as the ansible user.

```bash
Building devcloud
Step 1 : FROM williamyeh/ansible:master-centos7 
 ---> bf887210e8ef
Step 2 : MAINTAINER Joseph Callen <jcallen@csc.com>        
 ---> Running in c29843ef2e1e              
 ---> 5f690d1af860

...

Removing intermediate container 7c1e9ce51012
Step 12 : CMD /bin/bash
 ---> Running in 88a799522949
 ---> 22ea698496af
Removing intermediate container 88a799522949
Successfully built 22ea698496af
[ansible@a54df18d4ccb devcloud]$
```

## Inventory
The tree below lists the files required for the DevCloud inventory.  Each group_var and host_var yaml file has been documented.  Please
refer to the example inventory to make the proper modifications for your deployment.

```bash
inventory
├── group_vars
│   ├── all
│   │   └── main.yml
│   ├── confluence
│   │   └── main.yml
│   ├── github
│   │   └── main.yml
│   ├── github_backup
│   │   └── main.yml
│   ├── jenkins
│   │   └── main.yml
│   ├── jira
│   │   └── main.yml
│   ├── rds
│   │   └── main.yml
│   └── sonar
│       └── main.yml
├── hosts.ini
└── host_vars
    ├── confluence-1.yml
    ├── github-1.yml
    ├── github_backup-1.yml
    ├── jenkins-1.yml
    ├── jira-1.yml
    ├── rds-1.yml
    ├── sonar-1.yml
    ├── vpc-east-1.yml
    └── vpc-west-1.yml
```
### AWS Credentials
In order to access AWS we are using the access and secret key providing as variables in an Ansible Vault.  The first step 
is to create a `aws_vault.yml` file.

```bash
vim inventory/group_vars/all/aws_vault.yml
```

The `aws_vault.yml` needs to contain the following parameters:

```yaml
---
ec2_access_key: ""
ec2_secret_key: ""
```

Next we will encrypt `aws_vault.yml`

```
ansible-vault encrypt inventory/group_vars/all/aws_vault.yml
```

Finally we create a `.vault_pass.txt` in the ansible user's home folder that contains a single line with the password.

```bash
echo 'your_vault_password' > ~/.vault_pass.txt
```

## Execution of Ansible

```bash
ansible-playbook -u ansible site.yml 
```

## Volumes

To retain the following files that contain:

- Windows Administrator password
- MySQL (AWS RDS) root password
- Application specific database user password
- SSH Keys
- Ansible Inventory

We are using a [Docker named volume](https://docs.docker.com/engine/userguide/containers/dockervolumes/).  The example tree below lists the files that will be available under `/var/lib/docker/volumes`

```bash
devcloud_credentials
└── _data
    ├── credentials
    │   ├── confluence_db_pass
    │   ├── jenkins-1
    │   ├── jira_db_pass
    │   ├── rds-1
    │   ├── sonar-1
    │   └── sonar_db_pass
    └── ssh_keys
        ├── aws-ansible-external-confluence-customer-zero-development-private.pem
        ├── aws-ansible-external-jenkins-customer-zero-development-private.pem
        ├── aws-ansible-external-jira-customer-zero-development-private.pem
        └── aws-ansible-external-sonar-customer-zero-development-private.pem
devcloud_inventory
└── _data
    ├── group_vars
    │   ├── all
    │   │   ├── aws_vault.yml
    │   │   └── main.yml
    │   ├── confluence
    │   │   └── main.yml
    │   ├── jenkins
    │   │   └── main.yml
    │   ├── jira
    │   │   └── main.yml
    │   ├── rds
    │   │   └── main.yml
    │   └── sonar
    │       └── main.yml
    ├── hosts.ini
    └── host_vars
        ├── confluence-1.yml
        ├── jenkins-1.yml
        ├── jira-1.yml
        ├── rds-1.yml
        └── sonar-1.yml
```

The other option is to mount a host directory as a data volume.  This would require 
the creation of the directories and modification of the `docker-compose.yml` file. See [Compose file reference](https://docs.docker.com/compose/compose-file/#volumes-volume-driver) for more information regarding this change.