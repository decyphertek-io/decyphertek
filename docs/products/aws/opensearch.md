OpenSearch is an adaptable, scalable open-source platform designed for creating solutions for data-heavy applications. OpenSearch provides features that include search, security, observability, robust performance, developer-friendly tools, and strong integration capabilities.  [AWS Marketplace: OpenSearch ]()

Note:
-----
* Please be patient , it takes 5-10 minutes for OpenSearch to be accessible. 

SSH Into the server:
--------------------
* Linux + MAC - add .pem key to 
```
~/.ssh/id_rsa
# change permissions
chmod 400 id_rsa
ssh adminotaur@ip-of-server
```
* If using putty or mobaxterm make sure to convert .pem using puttygen.

Hardening Changes:
------------------
* Starting with version 3.6.0 +, this image ships hardened by default:
    * The OpenSearch Security demo configuration has been fully removed.
    * The internal user database has been reduced to only the accounts required for operation
      (`adminotaur` for administration and `kibanaserver` for the Dashboards service account).
    * Self-signed TLS certificates and all account passwords are generated uniquely on first boot,
      so no two deployments share the same credentials or keys.

Passwords:
----------
* Credentials are now generated on first boot and stored in the `adminotaur` home directory:
```
sudo cat /home/adminotaur/opensearch-credentials.txt
# adminotaur password=...   (OpenSearch admin user)
# kibanaserver password=... (internal Dashboards <-> OpenSearch user, do not use to log in)
```

Login:
------
* Login to the OpenSearch Dashboard:
```
https://IP-OF-SERVER
Username: adminotaur
Password: (sudo cat /home/adminotaur/opensearch-credentials.txt)
```

OpenSearch GET/POST:
--------------------
* The default `admin` user has been replaced with `adminotaur`. Examples:
```
# Basic health check
curl -k -u 'adminotaur:PASSWORD' "https://IP-OR-DOMAIN:9443/"
# Cluster check
curl -k -u 'adminotaur:PASSWORD' "https://IP-OR-DOMAIN:9443/_cluster/health?pretty"
# List all indices
curl -k -u 'adminotaur:PASSWORD' "https://IP-OR-DOMAIN:9443/_cat/indices?v"
# Create an index for the data
curl -k -u 'adminotaur:PASSWORD' -X PUT "https://IP-OR-DOMAIN:9443/data"
# Get API data and Post json to _doc
curl -s "https://api.crossref.org/journals?query=pharmacy+health" -H "Accept: application/json" -o health.json
curl -k -u 'adminotaur:PASSWORD' -X POST "https://IP-OR-DOMAIN:9443/data/_doc/" -H "Content-Type: application/json" -d @health.json
# Verify posted data was indexed
curl -k -u 'adminotaur:PASSWORD' "https://IP-OR-DOMAIN:9443/data/_search?pretty"
```

Optional - Nginx:
-----------------
* To change your SSL certs:
```
sudo vim /etc/nginx/conf.d/custom.conf
    # Replace with your SSL cert
    ssl_certificate      /etc/ssl/certs/self-signed-crt.pem;
    ssl_certificate_key  /etc/ssl/private/self-signed-key.pem;

sudo nginx -t
sudo systemctl daemon-reload
sudo systemctl reload nginx
sudo systemctl restart nginx
```

Troubleshooting:
----------------
* If you are getting a 502 bad gateway , please wait, opensearch isnt ready yet.
* You can check to see if there are any errors by running systemctl status. 
```
sudo systemctl status opensearch opensearch-dashboards
sudo systemctl start opensearch opensearch-dashboards
```

Security Features:
------------------
* [Auditd](https://ubuntu.com/server/docs/how-to/security/auditd/)
* [OSSEC HIDS](https://www.ossec.net/docs/)
* [UFW](https://ubuntu.com/server/docs/how-to/security/firewalls/)
* [Rsyslog](https://www.rsyslog.com/doc/index.html)
* [Nginx](https://nginx.org/en/docs/)
* Automated Updates - Update script upon first boot and daily.
* Daily Security Report: ( Scheduled via crontab )
```
cd /var/log/decyphertek/
ls
sudo cat security_report_DATE-HERE.log
```

Changelog:
---------
* After 4/19/26: The username is adminotaur not admin. 
* After 4/19/26: Credentials are store adminotaur home directory /home/adminotaur/opensearch-credentials.txt
* Old images only - Password: (sudo cat /root/opensearch_admin_password.txt ) , Username: admin , dashboard at https://IP-OF-SERVER. The curl examples work the same - just use admin instead of adminotaur.

References:
-----------
* [Opensearch](https://opensearch.org/docs/latest/)