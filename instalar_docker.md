Instala la versión de *docker 1.13.0* que usamos en el equipo Alianza con estas indicaciones válidas para:
- Debian jessie
- Ubuntu Xenial 16.04
- Trusty 14.04.

Por convención se muestran en bold las instrucciones de shell que se deban ejecutar en el contenedor por oposición a las que se ejecutan en el host.

# Instalar

```bash
$> sudo apt-get update

$> sudo apt-get install curl linux-image-extra-$(uname -r) linux-image-extra-virtual

En trusty no es necesario porque ya viene en el repositorio en vez de ello:
$> sudo apt-get install linux-lowlatency-lts-utopic

$> sudo apt-get install apt-transport-https ca-certificates
```

Añade la clave oficial GPG de Docker:
```bash
$> curl -fsSL https://yum.dockerproject.org/gpg | sudo apt-key add -
```

Retira cualquier repo previo de docker que tuvieras en /etc/apt/sources.list o /etc/apt/sources.list.d/ y lanza este comando:
```bash
$> sudo add-apt-repository "deb https://apt.dockerproject.org/repo/ ubuntu-$(lsb_release -cs) main"
```

Actualiza fuentes e instala versión 1.13 de docker.
```bash
$> sudo apt-get update
```
Si tienes xenial 16.04) ejecuta:
```bash
$> sudo apt-get -y install docker-engine=1.13.0-0~ubuntu-xenial
```
Si tienes trusty 14.04 ejecuta:
```bash
$> sudo apt-get -y install docker-engine=1.13.0-0~ubuntu-trusty
```

# Comprobar

Comprueba que puedes ejecutar y tienes la versión correcta:

```bash
$> docker -v
Docker version 1.13.0 (...)
$> docker run hello-world
```
Si el último comando no funciona e indica que no puedes conectar al daemon de docker es que debes añadir el usuario con el que estés ejecutado el comando al grupo docker `$> sudo usermod -aG docker tu_usuario`.
