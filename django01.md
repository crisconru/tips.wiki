# Crear proyecto Django

Instalamor Django

```bash
pip install django
```

## Django CLI

Django tiene un CLI (menu de comandos) llamado `django-admin` que es con el que se trabaja. Desde una terminal donde este Django instalado lo ejecutamos y salen todas las opciones que tiene

```bash
django-admin
```

## Crear Proyecto

Para crear nuestro primer proyecto hacemos

```bash
django-admin startproject <proyecto>
```

Veremos que se ha generado una con la siguiente estructura (supongamos que he llamado al proyecto `miproyecto`):

* miproyecto -> Proyecto Django
  * miproyecto -> App principal del proyecto, contiene configuracion inicial y despliegue.
    * __init__.py -> Para inicializar el proyecto e indicar que es un paquete.
    * settings.py -> Toda la configuración del proyecto Django.
    * urls.py -> Punto de entrada de todas nuestras peticiones http (ver una web, consumir un webservice, etc).
    * wsgi.py -> Encargado del despliegue (implementar el protocolo WSGI que usan todas las apps webs hechas en Python).
  * manage.py -> Script para gestionar el proyecto desde la terminal.

El otro CLI con el que cuenta Django es ese último fichero llamado `manage.py`. Si lo ejecutamos en la terminal tal cual, veremos todas las opciones que tiene (ordenadas ademas por temáticas). 

### Lanzar servidor

Si ejecutamos ahora el comando

```bash
python manage.py runserver
```

Veremos como ha arrancado un servidor de pruebas para poder ver desde el navegador (http://127.0.0.1:8000) nuestro proyecto Django. Para pararlo es tan fácil como usar Ctrl+C

### Sincronizar BBDD -> Migraciones

Una vez arrancado, necesitamos generar las bases de datos y demás. Paramos el servidor y hacemos

```bash
python manage.py migrate
```

## Crear APP


