# Deploying a Web Application Using Ansible (Nginx)

Course-end project: *Configuration Management with Ansible and Terraform*.

An Ansible playbook deploys a static web application (DigitalOcean's open-source demo site) to a remote **Nginx** server on a Hetzner Cloud VPS (Ubuntu).

> For security, the server IP, host names and personal details are replaced with placeholders (`<SERVER-IP>`, `user@laptop`).

## Project structure

```
ansible-nginx-demo/
├── ansible.cfg              # points Ansible to the local inventory
├── inventory.example.ini    # copy to inventory.ini and add your server IP
├── playbook.yml             # installs Nginx, copies the app, deploys config, enables site
├── templates/
│   └── nginx.conf.j2        # Jinja2 template for the Nginx site
└── html_demo_site-main/     # the web application files
```

## Inventory (example)

```ini
[webservers]
webserver ansible_host=<SERVER-IP> ansible_user=root
```

## Run

```bash
cp inventory.example.ini inventory.ini    # then put in your server IP
ansible webservers -m ping
ansible-playbook playbook.yml --syntax-check
ansible-playbook playbook.yml
```

## Ports on the server (no conflicts)

| Port | Service |
|------|---------|
| 80   | Nginx (this project) |
| 8081 | Jenkins (Docker) |
| 8090 | Apache (from earlier lessons) |
| 22   | SSH / Ansible |

## Screenshots

| # | Screenshot |
|---|-----------|
| 01 | ![Firewall](screenshots/01_hetzner_firewall_port80.png) |
| 02 | ![Inventory and ping](screenshots/02_inventory_and_ping.png) |
| 03 | ![Nginx template](screenshots/03_nginx_template.png) |
| 04 | ![Syntax check](screenshots/04_playbook_handler_and_syntax_check.png) |
| 05 | ![First run](screenshots/05_first_playbook_run.png) |
| 06 | ![Nginx and ports](screenshots/06_nginx_active_and_ports.png) |
| 07 | ![Web app](screenshots/07_web_app_in_browser.png) |
| 08 | ![Jenkins](screenshots/08_jenkins_still_running.png) |

The full writeup is in [`Project Writeup - Ansible Nginx Deployment.pdf`](docs/Project%20Writeup%20-%20Ansible%20Nginx%20Deployment.pdf).
