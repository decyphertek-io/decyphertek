Nextcloud is a self-hosted cloud suite and collaboration platform that provides secure business storage, document sharing, and real-time editing with full control over your data to ensure privacy. [AWS Marketplace: Nextcloud ](https://aws.amazon.com/marketplace/pp/prodview-7bloglkayfve2?sr=0-10&ref_=beagle&applicationId=AWSMPContessa)

SSH Into the server:
--------------------
1. Linux + MAC - add .pem key to ~/.ssh/id_rsa > change permissions > chmod 400 id_rsa
2. ssh core@ip-of-server 
3. If using putty or mobaxterm make sure to convert .pem using puttygen.

Passwords - DB AND/OR User:
----------------------------
1. ssh into server
2. cat ~/.podman/.env
3. This will display the randomly generated passwords for DB AND/OR User. 

NextCloud - Setup:
------------------
* Login > https://ip-of-server
* Create an admin username and password ( There is no default set )
* Skip install Recommended Apps, this takes a long time to work. 
* Install Recommended apps also sometimes fails to load. If that happens, just go directly to here.
* https://ip-of-server/apps/dashboard/
* If you want to download the recommended packages you can do it manually. 
* Optional: Login > Select Account Icon: Top Right > Select: Apps > Office & Text > Download & Enable: Calendar , Contacts , Nextcloud Office , 
* Optional: Login > Select Account Icon: Top Right > Select: Apps > Social & Communication > Download & Enable: talk 

Podman:
-------
* Podman is a daemonless, rootless container engine used to run Nextcloud, MariaDB, and Nginx securely.
* Check running containers:
```
podman ps
```
* Update containers — ssh into the server then run:
```
cd ~/.podman
podman-compose down
podman-compose pull
podman-compose up -d
```
* View container logs:
```
podman logs nginx-reverse-proxy
podman logs mariadb
podman logs redis
podman logs nextcloud-cron
podman logs nextcloud
```

FCOS Linux:
-----------
* Fedora CoreOS (FCOS) is an automatically updating, minimal, container-focused operating system.
* Check SELinux status:
```
getenforce
```
* Check firewall rules:
```
sudo firewall-cmd --list-all
```
* Check audit logs:
```
sudo aureport --summary
```
* Install additional packages (requires reboot to apply):
```
sudo rpm-ostree install <package>
sudo systemctl reboot
```
* Check system status:
```
sudo systemctl status
```

Security Features:
------------------
* [SE Linux](https://docs.fedoraproject.org/en-US/fedora-coreos/selinux/)
* [FirewallD](https://docs.fedoraproject.org/en-US/quick-docs/firewalld/#_managing_firewalld)
* [Auditd](https://docs.fedoraproject.org/en-US/fedora-coreos/audit/)
* [Encrypted DNS](https://quad9.net/)
* Automated Updates: ( Still requires a manual reboot )

Changelog:
---------
* After 4/16/26: Flatcar , Docker  & Portainer removed - Current images use FCOS , Podman & no longer include portainer.
* After 12/05/26: Quad9 Encrypted DNS was added. 
* Old images only: 
```
# Access Portainer:
https://ip-of-server:9443 
# If it times out before you create the admin account:
docker restart portainer
```

References:
-----------
* [Nextcloud Docs](https://docs.nextcloud.com/)
* [Podman Docs](https://docs.podman.io/en/latest/)
* [Fedora CoreOS Docs](https://docs.fedoraproject.org/en-US/fedora-coreos/)

