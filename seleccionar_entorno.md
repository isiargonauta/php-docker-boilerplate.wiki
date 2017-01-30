Se trata de decidir la pila sobre la que se desea desarrollar, por ejemplo Apache+PHP+Posgresql en versiones oficiales Debian-Wheezy.
Para ello nos descargaremos el repositorio con las herramientas para selección y creación del entorno y realizaremos la selección.

# Seleccionar entorno

```bash
$> git clone --recursive https://github.com/isiargonauta/php-docker-boilerplate.git entornos_adlp
```
Si por ejemplo se desea selecciona una pila Apache+PHP+Posgresql bajo debian Jessie.
```bash
$> cd entornos_adlp
$> make select adlp tfg
```

# Comprobar

- No se produjo error.
- Si se ejecuta 'ls -l' se encuentran modificados ficheros Dockerfile, docker-compose.yml y directorio etc/environment.yml con la fecha/hora del momento de ejecución.
