Pagina de documentación donde sale como usando lets encrypt redirigir peticiones http a https

https://geko.cloud/es/nginx-and-ssl-with-certbot-in-docker-alpine/

Al ser contenedores AWS gratuitos la IP no es estatica, se va a probar a implantar una ip dinamica con no-ip

bajarse make
bajarse gcc

https://www.noip.com/support/knowledgebase/installing-the-linux-dynamic-update-client-on-ubuntu/

una vez descargado y configurado el cliente hay que montarlo sobre un servicio de systemctl para ello creamos la configuración.

ubuntu@ip-172-31-39-95:/usr/local/src/noip-2.1.9-1$ sudo cat /etc/systemd/system/noip2.service
[Unit]
Description=noip client
After=network.target
StartLimitIntervalSec=0

[Service]
Type=simple
Restart=always
RestartSec=1
User=root
ExecStart=/usr/local/bin/noip2

[Install]
WantedBy=multi-user.target



https://geko.cloud/es/nginx-and-ssl-with-certbot-in-docker-alpine/

https://crt.sh/?q=keypax-api.hopto.org
https://github.com/JonasAlfredsson/docker-nginx-certbot/
https://www.noip.com/support/knowledgebase/installing-the-linux-dynamic-update-client-on-ubuntu/
https://letsencrypt.org/docs/rate-limits/
https://my.noip.com/#!/dynamic-dns