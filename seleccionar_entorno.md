Se trata de decidir la pila sobre la que se desea desarrollar, por ejemplo Apache+PHP+Posgresql en versiones oficiales Debian-Wheezy.
Para ello nos descargaremos el repositorio con las herramientas para selección y creación del entorno y realizaremos la selección.

# Seleccionar entorno

```bash
$> git clone --recursive https://github.com/isiargonauta/php-docker-boilerplate.git entornos_adlp
```
Si por ejemplo se desea selecciona una pila Apache+PHP+Posgresql bajo debian Jessie.
```bash
$> cd entornos_adlp
$> make select adlp tfg (para una pila Apache+PHP+Posgresql bajo debian Jessie)
```

# Comprobar

- No se produjo error.
- Si se ejecuta 'git status' se encuentran modificados ficheros Dockerfile, docker-compose.yml y etc/environment.yml
