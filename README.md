# Welcome to Sammy's HTML demo site!

This is a repostitory containing the files for the [demonstration website](https://html.sammy-codes.com) in the DigitalOcean tutorial series [How To Build a Website With HTML](https://www.digitalocean.com/community/tutorial_series/how-to-build-a-website-with-html).

You can follow along the tutorial series to recreate these files while learning how to use HTML. Or use these files as a test site for following our tutorial [How To Deploy a Static Website to the Cloud with DigitalOcean’s App Platform](https://www.digitalocean.com/community/tutorials/how-to-deploy-a-static-website-to-the-cloud-with-digitalocean-s-app-platform).  


This is also was done using ansible as part of my automation testing project!

Deploying a Web Application
Using Ansible
Configuration Management with Ansible and Terraform
Admin: Catharina Kaltenbach Target server: Hetzner Cloud VPS (Ubuntu),
204.168.xxx.xxx


1. Objective
The objective of this project was to create an automation script that deploys a web
application using Ansible. XYZ Pvt. Ltd. runs a platform where people create profiles and
write blog posts. The application was ready to be hosted, and my task was to write an
Ansible playbook that deploys it on a remote Nginx server, so the deployment is
repeatable and consistent instead of done by hand.
2. Environment and tools
Component Role in this project
Ubuntu laptop (control node) Ansible installed here; all playbooks are written and run from
the laptop
Hetzner Cloud VPS (managed
node)
Remote Ubuntu server reached over SSH (port 22) as root with
key-based login
Ansible Inventory, playbook, variables, template, handlers and
modules (apt, copy, template, file, ufw, service)
Nginx Web server that hosts the application on port 80
Jinja2 template Generates the Nginx site configuration from playbook
variables
Hetzner Cloud Firewall Allows inbound HTTP (TCP 80) to the server
Demo web application DigitalOcean's open-source static demo site (html_demo_site,
"Sammy the Shark")
NOTE
The course labs use AWS. I carried out this project on my own Hetzner Cloud server instead. The
Ansible part is identical, because Ansible only needs SSH access and Python on the target,
whichever cloud runs it.
3. Architecture
Course-End Project Writeup – Deploying a Web Application Using Ansible Page 2
Ubuntu laptop (Ansible control node)
~/Fortray/ansible-nginx-demo/
ansible.cfg, inventory.ini, playbook.yml,
templates/nginx.conf.j2, html_demo_site-main/
|
| SSH (port 22), key-based login
v
Hetzner VPS 204.168.xxx.xxx
Nginx :80 -> /var/www/html_demo_site-main (this project)
Jenkins :8081 (Docker, existing, untouched)
Apache :8090 (from the Ansible lessons, untouched)
^
| HTTP (port 80) allowed by the Hetzner Cloud Firewall
Browser: http://204.168.xxx.xxx
4. Port and firewall planning
The server already runs other services, so I checked the ports before deploying to make
sure nothing would conflict:
Port Service Decision
80 Nginx (this project) Freed beforehand by removing an unused
Dokploy/Traefik installation
8081,
50000
Jenkins (Docker) Kept unchanged
2376, 8888 Jenkins Docker-in-Docker
helper
Kept unchanged
8090 Apache from the Ansible
lessons
Moved off port 80 earlier, kept unchanged
22 SSH / Ansible Kept unchanged
I verified port 80 was free with ss -tlnp run through an Ansible ad hoc command, and
added an inbound TCP 80 rule to the Hetzner Cloud Firewall.
5. Implementation (task by task)
Task 1 – Inventory file for the remote server
# inventory.ini
[webservers]
hetzner ansible_host=204.168.xxx.xxx ansible_user=root
# ansible.cfg (applies only inside the project folder)
[defaults]
inventory = inventory.ini
Connectivity was confirmed with ansible webservers -m ping, which returned "pong".
Task 3 – Templates directory with the Nginx configuration
I created a templates/ directory with a Jinja2 template. Ansible replaces the {{ }}
placeholders with the playbook's variables when it deploys the file.
Course-End Project Writeup – Deploying a Web Application Using Ansible Page 3
server {
listen {{ http_port }} default_server;
listen [::]:{{ http_port }} default_server;
root {{ document_root }}/{{ app_root }};
index index.html index.htm;
server_name {{ server_name }};
location / {
default_type "text/html";
try_files $uri.html $uri $uri/ =404;
}
}
Tasks 2, 4 and 5 – Playbook with variables and tasks
Variables (Task 4) hold the application details and the Nginx settings, so they're
defined in one place:
vars:
app_name: xyz-blog
app_root: html_demo_site-main
document_root: /var/www
http_port: 80
server_name: "{{ ansible_default_ipv4.address }}" # taken from Ansible facts
Tasks (Task 5), in order:
Task Module Purpose
Update apt cache and install
Nginx
apt Installs the latest Nginx
Copy website files to the
document root
copy Uploads the application to /var/www
Apply Nginx template template Writes the site configuration from the
template; notifies the handler
Enable new site file (link) Links the site into sites-enabled; notifies the
handler
Disable the default Nginx site file (absent) Removes the default site so the application
answers on port 80
Allow all access to tcp port 80 ufw Adds an allow rule for HTTP in the server's
firewall
Handler: Restart Nginx service Restarts Nginx only when its configuration
changed
become: yes runs the tasks with administrator rights. ansible-playbook playbook.yml
--syntax-check confirmed the playbook is valid before the first run.
Task 6 – Execute the playbook
ansible-playbook playbook.yml # first run: installs and configures (changed > 0, failed=0)
ansible-playbook playbook.yml # second run: nothing to change (changed=0)
Course-End Project Writeup – Deploying a Web Application Using Ansible Page 4
The first run installed and configured everything, and the handler restarted Nginx. On
the second run every task reported ok with changed=0. That shows the playbook is
idempotent: it can be run again safely, and it only changes what differs from the
desired state.
6. Verification
• systemctl is-active nginx → active; curl -I http://localhost on the server →
HTTP 200 OK
• ss -tlnp shows Nginx on :80 next to Jenkins on :8081 and Apache on :8090, with no
conflicts
• The application opens in the browser at http://204.168.213.109 and shows the
"Sammy the Shark" page
• Jenkins still answers on port 8081, so the existing services were unaffected
7. Challenges and solutions
Challenge Solution
Port 80 was taken by an old
Dokploy/Traefik installation (Docker)
Removed Dokploy completely and kept Jenkins'
Docker containers; checked the ports before
deploying
Apache from an earlier lesson could clash
with Nginx
Apache was already moved to port 8090 with
Ansible, so both can run side by side
The public site had to be reachable
without exposing other services
Opened only TCP 80 in the Hetzner Cloud Firewall;
Jenkins stays limited as before
The lab examples target AWS Adapted the inventory to the Hetzner server; the
playbook itself is cloud-independent
Risk of locking out SSH via ufw The ufw task only adds an allow rule for port 80 and
does not switch ufw on
8. Screenshots submitted
# Screenshot Task
01 Hetzner firewall rule for port 80 Preparation
02 Inventory file and successful ping 1
03 Nginx template (templates directory) 3
04 Playbook with variables and tasks 2, 4, 5
05 Syntax check passed 2
06 First playbook run (PLAY RECAP, failed=0) 6
07 Second run, idempotent (changed=0) 6
08 Nginx active, and ports showing no conflict 6
09 Web application in the browser 6
Course-End Project Writeup – Deploying a Web Application Using Ansible Page 5
# Screenshot Task
10 Jenkins still running on 8081 —
9. Conclusion
With one Ansible playbook, a web application was deployed on a remote Nginx server
from start to finish: installing the web server, copying the application, generating the
configuration from a template with variables, enabling the site and opening the firewall.
Because the playbook is idempotent and driven by variables, the same deployment can
be repeated on any number of servers, for example new servers created with Terraform,
with consistent results. Planning ports and firewall rules beforehand made sure the new
site ran alongside the existing services without conflicts.

