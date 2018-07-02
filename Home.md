Welcome to the SIMPLE Grid Specification Wiki!

# SIMPLE Grid

The SIMPLE Grid project is a solution for installation, management and provisioning of lightweight elements on the Worldwide LHC Computing Grid.
 
# SIMPLE GRID Components

## Site Level Configuration File
The Site Level Configuration File is a YAML file where the site admin describes all information related to the infrastructure and provisioning of the site. The information contained in the Site Level Configuration File can be broken down into the following sections:
1. Site Infrastructure:
    - Hostnames, IP Addresses, OS/Kernel, SSH access, Disk/Memory/CPU
1. Grid Components:
    - CE/Batch/WN/Middleware
    - Node on which they should be configured
    - Repository
1. Generic Site Info
    - Users
    - Groups
    - VO's
    - Host Certificates
1. Misc Site Info:
    - Security emails, support emails etc.
1. Background Technologies:
    - Docker Swarm/Kubernetes
    - Puppet/Ansible
### Template
```
---
site-infrastructure: [
{
    hostname: host-name0.domain,
    ip-address: 173.192.1.3,
    host-certificate-directory-path: ../host-certificate
},
{
    hostname: host-name1.domain,
    ip-address: 173.192.45.31
}
]
lightweight-components: [
{
    name: ce,
    repo: http://github.com/…,
    node: ..,
    definitions:{
        repo-data-category-1:[],
        repo-data-category-optional:[]
    }
},
{
    name:wn,
    repo: …,
    node: …,
    definitions: {
        repo-data-category-1:[
        ],
        repo-data-category-optional:[],
       
    }
}
]
```
