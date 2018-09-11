### From binary

Install prerequisites:
> apt install wget unzip nano

Create directory:
> mkdir /opt/secpass && cd /opt/secpass

Download binary (replace VERSION-TAG with the latest version-tag):
> wget https://lheinrich.de/secpass/releases/download/VERSION-TAG/secpass-linux-amd64

Download resources.zip (replace VERSION-TAG with the latest version-tag):
> wget https://lheinrich.de/secpass/releases/download/VERSION-TAG/resources.zip

Extract resources.zip and make the the file executable:
> unzip resources.zip && rm resources.zip && chmod +x secpass-linux-amd64

Edit resources/config.json:
> nano resources/config.json

Create a systemd file:
> nano /etc/systemd/system/secpass.service && systemctl daemon-reload

`[Unit]`<br>
`Description=secpass (secure web-based password manager)`<br>
`After=syslog.target`<br>
`After=network.target`<br>
`After=postgresql.service`<br>
<br>
`[Service]`<br>
`RestartSec=2s`<br>
`Type=simple`<br>
`User=root`<br>
`Group=root`<br>
`WorkingDirectory=/opt/secpass/`<br>
`ExecStart=/opt/secpass/secpass-linux-amd64`<br>
`Restart=always`<br>
`CapabilityBoundingSet=CAP_NET_BIND_SERVICE`<br>
`AmbientCapabilities=CAP_NET_BIND_SERVICE`<br>
<br>
`[Install]`<br>
`WantedBy=multi-user.target`<br>

Enable and start:
> systemctl enable secpass && systemctl start secpass


### From source

Install prerequisites:
> apt install git golang-go

Create directory:
> mkdir /root/go && mkdir /root/go/src && mkdir /root/go/src/lheinrich.de && cd /root/go/src/lheinrich.de

Clone repository:
> git clone https://lheinrich.de/secpass && cd secpass

Edit resources/config.json:
> nano resources/config.json

Create a systemd file:
> nano /etc/systemd/system/secpass.service && systemctl daemon-reload

`[Unit]`<br>
`Description=secpass (secure web-based password manager)`<br>
`After=syslog.target`<br>
`After=network.target`<br>
`After=postgresql.service`<br>
<br>
`[Service]`<br>
`RestartSec=2s`<br>
`Type=simple`<br>
`User=root`<br>
`Group=root`<br>
`WorkingDirectory=/root/go/src/lheinrich.de/secpass/`<br>
`ExecStart=/usr/bin/go run main.go`<br>
`Restart=always`<br>
`CapabilityBoundingSet=CAP_NET_BIND_SERVICE`<br>
`AmbientCapabilities=CAP_NET_BIND_SERVICE`<br>
<br>
`[Install]`<br>
`WantedBy=multi-user.target`<br>

Enable and start:
> systemctl enable secpass && systemctl start secpass
