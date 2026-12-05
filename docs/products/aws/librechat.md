LibreChat is an open-source AI chat platform that provides users with a versatile interface for engaging with various AI models. It is enhanced with MeiliSearch for efficient data retrieval and Ollama for advanced conversational capabilities. Additionally, it incorporates robust security features to ensure a safe and secure user experience. [AWS Marketplace: Librechat AI](https://aws.amazon.com/marketplace/pp/prodview-5cnaldpehv6ru?sr=0-6&ref_=ucaf&applicationId=AWSMPContessa)

Note:
-----
* Please wait 10-15 minutes for Librechat to be accessible.
* Ollama is off by default and requires a GPU. To activate ollama run the following from terminal:
```
sudo systemctl start ollama
# To make persistent on reboot also run:
sudo systemctl enable ollama
```

SSH Into the server:
--------------------
```
ssh adminotaur@ip-of-server
```

Access The Server:
-------------------------
* Login > https://ip-of-server
* Create a new user to login
* This will redirect to a register page
* Enter your information , then login.

Manage Librechat:
-----------------
* Manage librechat , Meilisearch , Mongod and Ollama:
```
# Check the status
sudo systemctl status librechat mongod meilisearch nginx ollama
# By default ollama is not running, since it requires a GPU to run efficiently.
# Ollama can be up and running with a simple command. 
sudo systemctl start ollama
sudo systemctl enable ollama
sudo systemctl status ollama
# These same commands can be applied to librechat , Meilisearch , and Mongod
```

Librechat configuration update:
-------------------------------
* Any configuration changes to .env or librechat.yaml requires pm2 update for nodejs.
* To simplify this I have an librechat update script, for example:
```
# Let's say you want to add a new Ollama model and its not showing in librechat. We can fix that.
sudo su
cd /root/LibreChat/
# EX: You install ollama codeqwen model 
ollama run codeqwen
# These steps also apply to any changes made in .env for example. 
vim librechat.yaml

  custom:
    - name: "Ollama"
      apiKey: "ollama"
      baseURL: "http://localhost:11434/v1/chat/completions" 
      models:
        default: [
          "llama3.2:1b",
          "codeqwen"
          ]
        fetch: true
      titleConvo: true
      titleModel: "current_model"
      summarize: false
      summaryModel: "current_model"
      forcePrompt: false
      modelDisplayLabel: "Ollama"

sudo systemctl reload librechat.service

# Update additonal Librechat configuration changes. 
sudo su
cd /root/LibreChat/
vim .librechat.yaml
vim .env
systemctl reload librechat.service
```

Troubleshooting:
----------------
```
# Check which services are running:
sudo systemctl status librechat mongod meilisearch nginx ollama
# Check the logs:
sudo journalctl -u librechat -u mongod -u meilisearch -u nginx -u ollama -n 50 --no-pager
```

Security Features:
------------------
* [Auditd](https://decyphertek.readthedocs.io/en/latest/technotes/Auditd/)
* [OSSEC HIDS](https://decyphertek.readthedocs.io/en/latest/technotes/OSSEC/)
* [UFW](https://decyphertek.readthedocs.io/en/latest/technotes/UFW/)
* [Rsyslog](https://www.rsyslog.com/doc/index.html)
* [Encrypted DNS](https://quad9.net/)
* Automated Updates - Runs via crontab ( Will need to manually reboot periodically. )
* Security Reports:
```
# Daily Security report: Runs via crontab
sudo cat /var/log/decyphertek/security_report*
```

Changelog:
---------
* After 12/05/26: pm2-root.service changed to librechat.service .
* After 12/05/26: Ubuntu 24.04 LTS updated to Ubuntu 26.04. LTS .
* After 12/05/26: Ubuntu 26.04 LTS not supports Secure DNS via quad9 .

References:
-----------
* [LibreChat Docs](https://www.librechat.ai/)
* [Ollama Library](https://ollama.com/library)
* [Meilisearch Docs](https://www.meilisearch.com/docs/getting_started/overview)