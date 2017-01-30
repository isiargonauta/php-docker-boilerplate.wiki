Se trata de recoger los fuentes del proyecto de desarrollo sobre el que se desea trabajar bajo la pila tecnológica seleccionada en el paso anterior (WS-PHP-DB). Para ello se ejecuta un comando que hace referencia al repositorio que se desea recoger y al tipo de proyecto.

# Lanzar proyecto

```bash
$> make create symfony git@machine:user/myrepo.git
$> make up
```

# Comprobar

```bash
$> make shell
```

El comando anterior abre una shell en el contenedor. Ahora desde el contenedor se pueden lanzar los comandos típicos de carga de datos en nuestros proyectos.

```bash
application@7b3da95e8ea7:/app$> php composer.phar install
application@7b3da95e8ea7:/app$> php app/console doctrine:database:create
application@7b3da95e8ea7:/app$> php app/console doctrine:schema:update --force
application@7b3da95e8ea7:/app$> php app/console doctrine:fixtures:load --fixtures=src/App/BackendBundle/
application@7b3da95e8ea7:/app$> php app/console assets:install --symlink
```

Y el panel de control la aplicación queda accesible en:

http://localhost:8000/admin/campaign/list

Y el interfaz de control de envíos de email desde la aplicación en:

http://localhost:8025
