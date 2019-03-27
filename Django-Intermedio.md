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

