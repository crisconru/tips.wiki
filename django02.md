# Primera app -> Core

Un proyecto Django está compuesto por muchas apps. Todas estas apps son independientes y pueden compartir recursos. Normalmente se suele crear una app "central" llamada **CORE**. Para crear una app se hace

```bash
python manage.py startapp <app>
```

En este caso creamos `core`, y al hacerlo se crea una carpeta `core` con los siguientes ficheros:

* core
  * migrations -> Carpeta donde se guardan los cambios del modelo de la bbdd
  * __init__.py -> Definir paquete
  * admin.py -> Fichero encargado de la configuracion de la app en el Django Admin
  * apps.py -> Configuracion de la app.
  * models.py -> Es donde se definen el modelo de la bbdd para la app.
  * tests.py -> Fichero de pruebas.
  * views.py -> Es donde se definen las Vistas (las funciones / clases que se ejecutan cuando se accede a una url).

## Vistas

Cada vez que marca una url en el navegador, el proceso que sigue Django para ofrecer la web es el siguiente:

1. Se entra al fichero `urls.py` de la app principal del proyecto (la que se llama como el propio proyecto).
2. En ese fichero se busca en que vista despacha esa url.
   1. Puede haber una vista definida.
   2. Puede haber una redicción a otro fichero `urls.py` de la app encargada de despachar esa vista.
3. Dentro del `urls.py` final se indica que vista del `views.py` de la app ejecuta.
4. En el `views.py` de la app se ejecuta la vista correspondiente y se devuelve la respuesta para el navegador.

Existen 2 tipos de vistas:

* Function views -> El encargado de generar la vista es una función.
  * Son para vistas que apenas tienen operaciones, más simples.
* Class-based views -> El encargado de generar la vista es una clase.
  * Son para vistas mas complejas.
  * Son las más usadas.

### Ejemplo de como se carga una vista en el navegador

Un ejemplo donde se pasa por `urls.py` de **miproyecto** que redirecciona al `urls.py` de **core** y despacha la function view **home**:

miproyecto -> urls.py

```python
from django.urls import path, include

urlpatterns = [
    # Path del core
    path('', include('core.urls')),
]
```

core -> urls.py

```python
from django.urls import path
from core import views

urlpatterns = [
    path('', views.home, name='home'),
]
```

core -> views.py

```python
from django.shortcuts import HttpResponse


def home(request):
    return HttpResponse('<h1>Vista home</h1>')
```

## Templates

En el ejemplo anterior poníamos código HTML, ***a pelo***, para generar las vistas. Esto no es ni óptimo ni escalable. Lo normal es usar plantillas HTML / templates, que son ficheros HTML que se van a usar para generar cada vista.

Para usar templates en una app hay que crear dentro de la app:

1. Carpeta **templates**.
2. Dentro de esta otra carpeta que se llama igual que la app.

Es decir que en **core** tendríamos

* miproyecto
  * core
    * templates
      * core

Esto se hace así porque Django cuando se despliega el proyecto, busca todas las carpetas **templates** dentro de cada app y mete lo que haya dentro en una carpeta **templates** genérica para él.

Supongamos que hemos creado el fichero **home.html** en el directorio **miproyecto/core/templates/core**, la forma de despacharlo en **views.py** de **core** se hace:

1. Poner la app **core** en el `settings.py` del proyecto Django

   ```python
   # Application definition

   INSTALLED_APPS = [
       'core.apps.CoreConfig',
       'portfolio.apps.PortfolioConfig',
       'django.contrib.admin',
       'django.contrib.auth',
       'django.contrib.contenttypes',
       'django.contrib.sessions',
       'django.contrib.messages',
       'django.contrib.staticfiles',
   ]
   ```

2. Modificar el **views.py** con

   ```python
   from django.shortcuts import render


   def home(request):
       # Template -> fichero html para devolver
       template = 'core/home.html'
       # Context -> diccionario con variables para el html
       context = {mivariable: 'Hola home'}
       return render(request, template, context)
   ```

### Herencia

La gracia de las plantillas es poder reutilizar código html. Lo normal es definir una plantilla base, **base.html**, o varias, y reusarla en las demás.

Creo un fichero **base.html**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>{% block title %}{% endblock %}</title>
</head>
<body>
    <!-- Cabecera -->
    {% block header %}{% endblock %}
    <!-- Contenido -->
    {% block content %}{% endblock %}
    <!-- Pie de página -->
    {% block footer %}{% endblock %}
</body>
</html>
```

Las partes que van entre `{% block <bloque> %}{% endblock %}`, serán las partes que se harán en cada fichero a parte. Todo lo demás es común.

Ahora en el **home.html** haríamos lo siguiente

```html
{% extends 'core/base.html' %}

{% block title %}Home{% endblock %}

{% block header %}
<h1>HOME</h1>
{% endblock %}

{% block content %}
<h2>{{ mivariable }}</h2>
{% endblock %}

{% block footer %}
<p>Footer de la home</p>
{% endblock %}
```

1. Extendemos la plantilla base
2. Generamos el contenido de cada bloque
3. Si se pasa alguna variable en el context de la vista, podemos ponerla con `{{ <variable> }}`

