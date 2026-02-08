# Ansible Infrastructure

Simple Ansible playbooks for server provisioning and configuration.

## Structure

```   
├── ansible.cfg
├── inventories/dev/hosts.ini
├── README.md
│
├── playbooks/               
│   ├── bootstrap.yml        
│   ├── docker.yml           
│   ├── nginx.yml            
│   └── cicd.yml     
│    
└── roles/                   
    ├── common/              
    ├── security/            
    ├── docker/              
    ├── nginx/               
    └── cicd/                
```

## Quick Start

```bash
# Test connection
ansible all -m ping

# Run playbooks
ansible-playbook playbooks/bootstrap.yml
ansible-playbook playbooks/docker.yml
ansible-playbook playbooks/nginx.yml
ansible-playbook playbooks/cicd.yml
```

## Requirements

- Ansible 2.9+
- SSH access to target hosts