# Ansible Server Automation

This project demonstrates server configuration automation using Ansible.

## Project Overview

The playbook configures a Linux web server by installing Nginx, starting and enabling the service, and deploying a custom HTML page.

## Tools Used

- Ansible
- Linux
- Nginx
- AWS EC2 or Ubuntu Server

## Folder Structure

```text
ansible-server-automation/
├── ansible.cfg
├── inventory.ini
├── playbook.yml
├── README.md
└── roles/
    └── webserver/
        ├── handlers/
        │   └── main.yml
        ├── tasks/
        │   └── main.yml
        └── templates/
            └── index.html.j2
```

## How to Run

Update `inventory.ini` with your server IP address:

```ini
[web]
your-server-ip ansible_user=ubuntu
```

Run the playbook:

```bash
ansible-playbook playbook.yml
```

## What This Project Does

- Installs Nginx
- Starts and enables the Nginx service
- Deploys a custom HTML page
- Uses Ansible roles for reusable automation
- Uses handlers to restart Nginx when configuration changes

## Resume Bullet Points

- Automated server provisioning and configuration using Ansible playbooks
- Created reusable Ansible roles for application deployment and system setup
- Reduced manual configuration effort through repeatable automation workflows

## Author

Parth Patel  
GitHub: https://github.com/Parth765
