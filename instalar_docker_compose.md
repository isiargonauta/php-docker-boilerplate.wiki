Instala la versión de *docker-compose 1.6.0* que usamos en el equipo Alianza con estas indicaciones válidas para:
- Debian jessie
- Ubuntu Xenial 16.04
- Trusty 14.04.

# Instalar

```bash
$> sudo curl -L "https://github.com/docker/compose/releases/download/1.6.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```

# Comprobar

Comprueba que está bien instalado y con la versión correcta.

```bash
$ docker-compose -v
docker-compose version 1.6.0, build ...
```
