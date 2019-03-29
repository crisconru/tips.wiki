# Django Intermedio

## Relación entre modelos

Los modelos se pueden conectar, a través de las claves foráneas, con dos tipos de relaciones:

* One-To-Many -> Uno a muchos
  * Relacionas un campo de una tabla con varias tablas.
* Many-To-Many -> Machos a muchos
  * Relacionas varios campos de una tabla con varias tablas.

Ejemplo de una one-to-many con el proyecto anterior. Creamos una app `blog` que va a contener dos modelos, uno categoría y otro post:

* Cada post solo tiene un autor, pero cada autor (usuario) puede tener varias entradas (one-to-many).
  * Si se elimina a un autor, se deben de eliminar todos sus post (en cascada).
  * Cuando la relación es one-to-many se usa un campo `ForeignKey` (clave foránea).
  * La relación one-to-many es `User`-`Post`.
* Cada post podrá tener varias categorías, y cada categoría puede estar en varios post (many-to-many).
  * Cuando la relación es many-to-many se usa un campo `ManyToManyField`
  * La relación many-to-many es `Category`-`Post`.

Así que el `models.py` quedaría

```python
from django.db import models
from django.utils.timezone import now
from django.contrib.auth.models import User


# Create your models here.
class Category(models.Model):
    name = models.CharField(max_length=100, verbose_name='Nombre')
    created = models.DateTimeField(auto_now_add=True, verbose_name='Creado')
    updated = models.DateTimeField(auto_now=True, verbose_name='Actualizado')

    class Meta:
        verbose_name = 'categoría'
        verbose_name_plural = 'categorias'
        ordering = ['-created']

    def __str__(self):
        return self.name


class Post(models.Model):
    title = models.CharField(max_length=200, verbose_name='Título')
    content = models.TextField(verbose_name='Contenido')
    published = models.DateTimeField(default=now,
                                     verbose_name='Publicado')
    image = models.ImageField(upload_to='blog', null=True, blank=True,
                              verbose_name='Imagen')
    author = models.ForeignKey(User, on_delete=models.CASCADE,
                               verbose_name='Autor')
    categories = models.ManyToManyField(Category, related_name='get_posts',
                                        verbose_name='Categorías')
    created = models.DateTimeField(auto_now_add=True, verbose_name='Creado')
    updated = models.DateTimeField(auto_now=True, verbose_name='Actualizado')

    class Meta:
        verbose_name = 'entrada'
        verbose_name_plural = 'entradas'
        ordering = ['-created']

    def __str__(self):
        return self.title

```

## Personalizar el Admin

El Admin permite ser customizado, para poder tener una mejor UX. Todos los cambios para que surtan efecto tendrán que estar hechos en el `admin.py`, ya sea del proyecto o de cada apps.

### Añadir más columnas

Igual que teníamos el campo `readonly_fields` para mostrar campos ocultos, existe otro comando `list_display`, al cual se le pasa una tupla con todos las columnas/campos que queremos tener.

### Ordenar columnas

Para poder ordenador columnas se usa `ordering`, donde se le pasa una tupla donde se ordena en función de izquierda a derecha (por ejemplo, primero por autor, luego por fecha de publicación, etc).

### Formulario de búsqueda

Con `search_fields` y una tupla con los campos. Hay que tener cuidado porque por ejemplo, si un campo en realidad se busca por subcampos que tiene dentro, hay que especificarlo y sino dará error. Por ejemplo, si quiero buscar por autor, en realidad quiero buscar por su usuario. O si quiero buscar por categorías, lo que quiero encontrar es el nombre de la categoŕia. La nomemclatura es `<campos>__<subcampo>` (2 barras bajas). Por ejemplo:

```python
ordering =('author__username', 'categories__name')
```

### Campos con fechas

Para los campos `datetime` y similares, hay que definir una jerarquía de fechas con `date_hierarchy` y la tupla con los campos.

### Filtros de búsqueda

Para filtrar por campos se usa `list_filter` seguida de la tupla de campos.

#### Crear campos propios para los filtros

Hay campos que pueden dar problemas, por ejemplo los many-to-many. Para eso, se crea una función auxiliar que devuelva lo que realmente quiero. Luego reescribo el método `short_description` pasándole el nombre del nuevo campo.

En la siguiente sección hay un ejemplo final donde se ve esto en el `post_categories()`.

### Ejemplo con todo

Ejemplo en el `admin.py` de un blog:

```python
from django.contrib import admin
from .models import Category, Post


# Register your models here.
class CategoryAdmin(admin.ModelAdmin):
    readonly_fields = ('created', 'updated')


class PostAdmin(admin.ModelAdmin):
    readonly_fields = ('created', 'updated')
    list_display = ('title', 'author', 'published', 'post_categories')
    ordering = ('author', 'published')
    search_fields = ('title', 'content', 'author__username',
                     'categories__name')
    date_hierarchy = 'published'
    list_filter = ('author__username', 'categories__name',)

    def post_categories(self, obj):
        return ', '.join(
            [c.name for c in obj.categories.all().order_by('name')])
    post_categories.short_description = 'Categorias'


admin.site.register(Category, CategoryAdmin)
admin.site.register(Post, PostAdmin)

```

## Filtros / opciones en los template tags

En los template tags se le pueden añadir funcionalidades a las variables que se ponen, la forma es

```django
{{<mivariable>|<filtro>}}
```

### Formatear fechas

Por ejemplo para poner un campo fecha en format `DD/MM/YYYY` podríamos hacer

```html
{{post.published|date:"SHORT_DATE_FORMAT"}}
```

### Añadir saltos de línea

```html
{{post.content|linebreaks}}
```

### Bucles for - primera y última iteración

Supongamos que queremos sacar todas las catergorías de un post. Esto es una relación many-to-many. Si uso

```html
{{post.categories}}
```

Devuelve `None`, porque la query no se ejecuta. Para que esto no pase haríamos

```html
{{post.categories.all}}
```

Pero esto devuele algo que no es legible, lo lógico sería usar un bucle for así

```html
{% for category in post.categories.all %}
  {{category.name}}
{% endfor %}
```

Lo que pasa que esto no los pone separados por coma. Y si pongo la coma en el bucle, también la va a poner en el último elemento. Para que eso no pase existe un campo `forloop`, que cuenta entre otras cosas con dos variables `forloop.first` y `forloop.last`. Así que ahora podríamos hacer


```html
{% for category in post.categories.all %}
  {{category.name}}{% if not forloop.last %}, {% end if%}
{% endfor %}
```

## Pasar parámetros a las vistas

Todos los parámetros que se pasan en la url, se toman como `string`, pero se pueden formatear. Si se manda un parámetro que no existe, debemos lanzar un `404`.

Ejemplo:

* En el `urls.py`

  ```python
  from django.urls import path
  from . import views
  
  
  urlpatterns = [
      path('', views.blog, name='blog'),
      path('category/<int:category_id>', views.category, name='category'),
  ]
  
  ```

* En el `views.py`

  ```python
  from django.shortcuts import render, get_object_or_404
  from .models import Post, Category
  
  
  # Create your views here.
  def blog(request):
      template = 'blog/blog.html'
      context = {'posts': Post.objects.all()}
      return render(request, template, context)
  
  
  def category(request, category_id):
      template = 'blog/category.html'
      category = get_object_or_404(Category, id=category_id)
      context = {'category': category}
      return render(request, template, context)
  
  ```

## Buscar inversamente en relaciones

Cuando se tiene una relación entre campos, se puede buscar tanto en un sentido como en otro. Veámoslo con un ejemplo:

* Tenemos `Post` relacionado many-to-many con `Category`.
* Si quiera buscar todos los post que hay en una categoria podría
  1. Buscar por cada post y filtrar por categoría.
  2. Buscar por categoría y sacar todos los posts
* La segunda opción de búsqueda es más eficiente y para hacerla tendría que hacer

  ```html
  {{category.post_set.all}}
  ```

* Pero esta forma queda bastante poco intuitiva.
* Para customizar esto usamos el campo `related_name` en el modelo del `models.py`

  ```python
  class Post(models.Model):
      categories = models.ManyToManyField(Category, related_name="get_posts")
  ```

* Y ahora en el template

  ```html
  {{category.get_posts.all}}
  ```

## Procesador de contexto

El contexto en programación se refiere al estado de variables, objetos, etc, y su estado, que hay en un momento concreto. Cuando procesamos una vista, hasta ahora lo que devolvemos es la función `render` a la que se le pasa:

1. La request -> Que no deja de ser un objeto / variable que contiene información sobre la petición http.
2. El template -> El html (y css+js+media) que tiene que cargar.
3. El contexto -> Es un diccionario con variables que le pasamos para que puedan ser usadas en el template.

Hay veces en las que se necesita información de una app en distintas apps. Una buena manera es extender el contexto, añadiendo esa info de una app para poder ser consumida en las demás. Para hacer eso, usamos lo que se llama el **Procesador de contexto**. Para crear uno hacemos:

1. En la app de la que queremos compartir su información, creamos un archivo llamado `processors.py`.
  1. Creamos dentro una función, a la que se le pasa la `request` como parámetro.
  2. Dentro creamos un diccionario con información.
  3. Devolvemos ese diccionario.
2. En el `settings.py` debemos de darlo de alta.
  1. Vamos a la sección `TEMPLATES`.
  2. Dentro de está `OPTIONS`, y dentro de esta se encuentra `context_processors`.
  3. Añadimos lo siguiente `'<app>.processors.<funcion>'`.

Esto se ve más fácil con un ejemplo, donde vamos a añadir las RRSS a una web. Todas las RRSS están en una app `social`

1. Crear app `social` y darla de alta en el `settings.py`
2. Modificar su `models.py`.

  ```python
  from django.db import models


  # Create your models here.
  class Link(models.Model):
      key = models.SlugField(verbose_name='Nombre clave', max_length=100,
                             unique=True)
      name = models.CharField(verbose_name='Red social', max_length=200)
      url = models.URLField(verbose_name='Enlace', max_length=200, null=True,
                            blank=True)
      created = models.DateTimeField(auto_now_add=True, verbose_name='Creado')
      updated = models.DateTimeField(auto_now=True, verbose_name='Actualizado')

      class Meta:
          verbose_name = 'enlace'
          verbose_name_plural = 'enlaces'
          ordering = ['name']

      def __str__(self):
          return self.name
  ```

3. Modificar el `admin.py`, hacer las migraciones y migrarlas

  ```python
  from django.contrib import admin
  from .models import Link


  # Register your models here.
  class LinkAdmin(admin.ModelAdmin):
      readonly_fields = ('created', 'updated')


  admin.site.register(Link, LinkAdmin)

  ```

4. Como no hay vista, ni template pasamos directamente a la fase de procesador de contexto.
5. Crear el `processor.py`

  ```python
  from .models import Link


  def ctx_dict(request):
      ctx = {}
      for link in Link.objects.all():
          ctx[link.key] = link.url
      return ctx

  ```

6. Darlo de alta en el `settings.py`
7. Arrancar el server, entrar al Admin y crear un par de objetos con por ejemplo las claves LINK_FACEBOOK, LINK_TWITTER y LINK_INSTAGRAM.
8. Modificar el `base.html`

  ```html
  <!-- Pié de página -->
    <footer class="footer text-faded text-center py-5">
      <div class="container">
        <p class="m-0">
          {% if LINK_TWITTER %}
            <a href="{{LINK_TWITTER}}" class="link">
              <span class="fa-stack fa-lg">
                <i class="fa fa-circle fa-stack-2x"></i>
                <i class="fa fa-twitter fa-stack-1x fa-inverse"></i>
              </span>
            </a>
          {% endif %}
          {% if LINK_FACEBOOK %}
            <a href="{{LINK_FACEBOOK}}" class="link">
              <span class="fa-stack fa-lg">
                <i class="fa fa-circle fa-stack-2x"></i>
                <i class="fa fa-facebook fa-stack-1x fa-inverse"></i>
              </span>
            </a>
          {% endif %}
          {% if LINK_INSTAGRAM %}
            <a href="{{LINK_INSTAGRAM}}" class="link">
              <span class="fa-stack fa-lg">
                <i class="fa fa-circle fa-stack-2x"></i>
                <i class="fa fa-instagram fa-stack-1x fa-inverse"></i>
              </span>
            </a>
          {% endif %}
      </p>
        <p class="m-0 mbt">
          <a href="{% url 'sample' %}" class="link">Política de privacidad</a> ·
          <a href="{% url 'sample' %}" class="link">Aviso legal</a> ·
          <a href="{% url 'sample' %}" class="link">Cookies</a>
    </p>
        <p class="m-0 mbt1">&copy; La Caffettiera 2018</p>
      </div>
  </footer>
  ```

  