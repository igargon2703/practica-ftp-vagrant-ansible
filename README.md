# Despliegue Automatizado de Servicios FTP, Web y DNS con Vagrant y Ansible

## 1. Objetivo

El objetivo es el despliegue automatizado de una infraestructura virtualizada en Debian Bookworm utilizando Vagrant y Ansible. Se configuran tres servidores principales dentro de una red privada (`192.168.57.0/24`):

- **dns** (`192.168.57.5`): Servidor DNS autoritativo (BIND9) para la resolución de nombres del entorno (`.ignacio.test`).
- **ansible** (`192.168.57.6`): Nodo de control de Ansible para la gestión y provisionamiento centralizado de los servidores.
- **negocio** (`192.168.57.7`): Servidor que aloja los servicios web (Apache) y FTP seguro (vsftpd) con aislamiento de usuarios, enjaulamiento (`chroot`) y soporte para transferencias cifradas mediante TLS.

## 2. Herramientas utilizadas

- **GitHub**: Control de versiones y gestión de proyectos (GitHub Projects).
- **Vagrant**: Creación y gestión automatizada de entornos de máquinas virtuales mediante código.
- **Ansible**: Automatización de la configuración, despliegue de software y provisión centralizada de los servidores.
- **BIND9**: Servidor de nombres de dominio.
- **Apache2**: Servidor web.
- **vsftpd**: Servidor FTP seguro con soporte TLS.

## 3. Requisitos previos

- Tener instalado **VirtualBox**.
- Tener instalado **Vagrant** y **Ansible** en la máquina anfitriona (o ejecutar los playbooks desde el nodo `ansible`).
- Un cliente FTP compatible con FTPS explícito (como **WinSCP** o **FileZilla**) para las pruebas de transferencia segura.

## 4. Instrucciones iniciales de uso

1. Clonar el repositorio en tu equipo local:

   ```bash
   git clone <url-del-repositorio>
   cd <nombre-del-repositorio>

   ```

2. Iniciar las máquinas virtuales definidas en el Vagrantfile:

   ```bash
   vagrant up
   vagrant status
   ```
![Máquinas levantadas con vagrant status](img/image.png)

3. Acceder al nodo de control ansible y ejecutar los playbooks de aprovisionamiento desde /vagrant:
   ```bash
   vagrant ssh ansible
   cd /vagrant
   ansible-playbook -i inventory.yml dns/dns.yml
   ```

Playbook del servidor DNS:
  ```bash
   ansible-playbook -i inventory.yml dns/dns.yml
   ```
![Ejecución del playbook DNS](img/image2.png)

 Playbook del servidor web:

   ```bash
   ansible-playbook -i inventory.yml web/web.yml
   ```
   ![Ejecución del playbook Web](img/image3.png)

Playbook del servidor FTP:

   ```bash
   ansible-playbook -i inventory.yml ftp/ftp.yml --vault-password-file vault_pass.txt
   ```
![Ejecución del playbook FTP](img/image4.png)


## 5. Pruebas y Comprobaciones

### 5.1. Comprobación de la resolución DNS (dns - 192.168.57.5)

Desde la máquina anfitriona (Windows PowerShell) o desde cualquier cliente de la red privada, se verifica que el servidor DNS resuelve correctamente los registros A de www.ignacio.test y ftp.ignacio.test apuntando a la IP de negocio (192.168.57.7):

```bash
Resolve-DnsName -Name www.ignacio.test -Server 192.168.57.5
Resolve-DnsName -Name ftp.ignacio.test -Server 192.168.57.5
```

![Resolución DNS desde Windows](img/image5.png)
![Resolución DNS desde Windows](img/image6.png)

Desde entornos Linux también puede comprobarse mediante dig:

```bash
dig @192.168.57.5 www.ignacio.test +short
dig @192.168.57.5 ftp.ignacio.test +short
```

Resultado esperado: Ambos nombres devuelven la dirección IP 192.168.57.7.

### 5.2. Comprobación del servicio Web (www.ignacio.test)

Se verifica que el servicio Apache2 está activo en negocio (192.168.57.7) y responde peticiones HTTP en el puerto 80:

```bash
# En la máquina negocio
sudo systemctl status apache2
sudo ss -tulnp | grep ":80"
```

![Apache activo en negocio](img/image7.png)

Resultado esperado: El servicio apache2 figura como active (running) escuchando en el puerto 80, siendo accesible vía navegador mediante http://www.ignacio.test (configurando 192.168.57.5 como DNS primario del equipo cliente).

![Página web servida en www.ignacio.test](img/image8.png)

### 5.3. Comprobación del servidor FTPS y aislamiento de usuarios (ftp.ignacio.test)

Verificación de configuración y permisos en negocio
En el servidor negocio, se comprueba que vsftpd exige cifrado TLS para usuarios locales, mantiene el enjaulamiento activo (chroot) y asigna los permisos adecuados a los directorios personales de juan y ana:

```bash
grep -E "^(chroot_local_user|allow_writeable_chroot|ssl_enable|force_local_logins_ssl)" /etc/vsftpd.conf
ls -ld /home/juan /home/ana
```

Resultado esperado:
chroot_local_user=YES y allow_writeable_chroot=YES activos.
Directorios /home/juan y /home/ana con permisos drwxr-xr-x (755) pertenecientes a cada usuario respectivo.

![Configuración de vsftpd en negocio](img/image9.png)

### Prueba de conexión cifrada y permisos desde WinSCP

## Usuario Juan

1. Abrir WinSCP en el equipo anfitrión y crear una nueva sesión con los siguientes parámetros:

- Protocolo de archivo: FTP

- Cifrado: Requerir FTP explícito sobre TLS/SSL

- Nombre del servidor: ftp.ignacio.test (puerto 21)

- Usuario: juan (y posteriormente repetir con ana)

![Certificado TLS del servidor FTP](img/image10.png)


2. Aceptar el certificado TLS/SSL del servidor al iniciar sesión.

3. Comprobar en el panel derecho que:

- La sesión muestra el icono de candado de conexión cifrada en la barra inferior.

- El usuario queda enjaulado en su directorio raíz (/) sin posibilidad de navegar hacia /home ni carpetas del sistema.

- Ambos usuarios (juan y ana) pueden listar contenido, crear nuevos directorios/archivos y eliminarlos correctamente.

   ![juan enjaulado en su home con conexión cifrada](img/image11.png)
   ![](img/image12.png)
   ![](img/image13.png)

## Usuario Ana
   4. Repetir la conexión con el usuario ana. Al estar incluida en /etc/vsftpd.chroot_list, ana no queda enjaulada: inicia sesión en /home/ana y puede navegar fuera de su directorio.

   ![ana inicia sesión fuera del chroot](img/image14.png)

5. Al pertenecer al grupo webpublish, ana puede publicar contenido en el document root de Apache (/var/www/html):

   ![ana sube una página a /var/www/html](img/image15.png)

6. La página subida por ana es accesible desde el navegador en http://www.ignacio.test/prueba.html:

   ![Página publicada por ana en www.ignacio.test](img/image16.png)



## 6. Apagado del entorno
Una vez finalizadas las pruebas, para detener todas las máquinas virtuales de forma limpia sin perder la configuración aplicada:

```bash 
vagrant halt
```
