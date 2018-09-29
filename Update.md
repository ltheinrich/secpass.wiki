### From binary

Change directory:
> cd /opt/secpass

Stop:
> systemctl stop secpass

Delete old binary and download new binary (replace VERSION-TAG with the latest version-tag):
> rm secpass-linux-amd64 && wget https://github.com/lheinrichde/secpass/releases/download/VERSION-TAG/secpass-linux-amd64

Download resources.zip (replace VERSION-TAG with the latest version-tag):
> wget https://github.com/lheinrichde/secpass/releases/download/VERSION-TAG/resources.zip

Save config:
> cp resources/config.json .

Save modified files (optional):
> cp -R resources resources_old

Delete old resources, extract new resources.zip and make the the file executable:
> rm -r resources && unzip resources.zip && rm resources.zip && chmod +x secpass-linux-amd64

Replace config with old:
> rm resources/config.json && mv config.json resources/config.json

Start:
> systemctl start secpass

### From source

Change directory:
> cd /root/go/src/lheinrich.de/lheinrich

Stop:
> systemctl stop secpass

Save config:
> cp secpass/resources/config.json .

Save modified files (optional):
> cp -R secpass/resources resources_old

Delete old files:
> rm -rf secpass

Clone repository:
> git clone https://lheinrich.de/lheinrich/secpass

Replace config with old:
> rm secpass/resources/config.json && mv config.json secpass/resources/config.json

Start:
> systemctl start secpass