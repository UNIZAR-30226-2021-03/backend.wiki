## PASO 1 Installar en la máquina remota docker y docker compose:
https://docs.docker.com/engine/install/ubuntu/

## PASO 2 Configurar cliente noip:
Como usamos máquinas virtuales gratuitas no tienen ip estática, por lo tanto ulizaremos noip para actualizar la redirección ip-nombredns cuando se arranque la máquina virtual.

Instalamos el cliente de noip https://www.noip.com/support/knowledgebase/installing-the-linux-dynamic-update-client-on-ubuntu/
(necesario instalar make y gcc).
Se deberá iniciar sesión, asociar el cliente a la interfaz correcta (eth0) y asociar la interfaz al dominio correcto.
Desde el dashboard de control de noip se puede ver el estado de la redirección https://my.noip.com/ (cuenta: barbarosoft@gmail.com pswd el común).

Para configurar el arranque automático se define un servicio sobre systemclt:
/etc/systemd/system/noip2.service
```
[Unit]
Description=noip client
After=network.target
Wants=network.target
StartLimitIntervalSec=0

[Service]
ExecStartPre=ExecStartPre=/bin/sh -c 'until ping -c1 google.com; do sleep 1; done;' #Así espera a que tenga Ip pública
Type=simple
Restart=always
RestartSec=1
User=root
ExecStart=/usr/local/bin/noip2

[Install]
WantedBy=multi-user.target
```

A partir de este punto se puede usar la directiva habitual para controlar el servicio: sudo systemctl (start/stop/enable/status) noip2.service

## PASO 3 Contenedor de nginx con configuración para https:

Utilizaremos la siguiente imágen: https://github.com/JonasAlfredsson/docker-nginx-certbot/
Se encarga de arrancar un nginx según la configuración en /etc/nginx/conf.d/nginx.conf, solicitar certificados mediante certobot y renovarlos cuando haga falta.
Importante crear un volumen para almacenar los certificados en la máquina local para no solicitar certificados continuamente (hay un límite).
Utilizar como fichero de configuración de ejemplo el disponible en backend/nginx y el docker-compose situado en desployment/docker-compose.

## PASO 4 Despliegue y prueba:

Usar los scripts de despliegue automático y comprobar el acceso al dominio a través del navegador.

Usar https://crt.sh/ para comprobar los certificados en curso para un dominio.
