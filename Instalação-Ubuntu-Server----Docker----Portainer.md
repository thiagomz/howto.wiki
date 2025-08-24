# Objetivo

Criar um servidor linux com Docker gerido com o Portainer para criação de stack de aplicações (Zabbix, Seafile, NGINX, etc)

# Roteiro

1. Contratar uma VPS ou suba em seu Virtualbox para estudos locais.

[Lista de Provedores VPS Linux](https://github.com/thiagomz/howto/wiki/Lista-de-Provedores-para-VPS-Linux)

2. Instalar Ubuntu Server 24.04 LTS (Virtualbox)

Habilitar SSH

   ```console
   $ apt install openssh-server`
   ```

Criar uma regra para redirecionar a porta 2222 para 22 da guest vm no Virtualbox.

<img src="https://github.com/thiagomz/howto/blob/main/port-forward-virtualbox.png" width=70% height=70%>

Acessar o servidor no virtualbox (local)

> Use seu cliente de ssh preferido, Terminal, Remina, MobaXterm, etc.

   ```console
   $ ssh localhost -l vboxuser -p 2222`
   ```
Atualizar o Linux

   ```console
   $ apt update ; apt upgrade -y
   ```

3. Instalar Docker

[Install using the apt repository](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository)

4. Instalar Portainer

Instalar o Portainer CE conforme a documentação [Install Portainer CE with Docker on Linux
](https://docs.portainer.io/start/install-ce/server/docker/linux)

Acesse a URL do Portainer `https://seu-ip:9443/timeout.html#!/auth` [Portainer local no Vbox](https://localhost:9443/timeout.html#!/auth).
> Mais tarde vamos registrar um dominio e publicar com certificado ssl.

Criar o `admin` local, no exemplo, `vboxuser` é o admin.

<img src="https://github.com/thiagomz/howto/blob/main/portainer-create-admin-user.png" width=70% height=70%>

Pronto, a base está pronta para subir seus containers locais.

<img src="https://github.com/thiagomz/howto/blob/main/portainer-primeiro-logon.png" width=70% height=70%>


