# Letterbox_Scrapper

Un scraper para extraer datos de películas y usuarios de Letterboxd.

## Descripción

Este proyecto permite scrapear información de películas (como nombre, directores, sinopsis, calificaciones) y usuarios (estadísticas de perfil, películas vistas) desde Letterboxd.com. Usa BeautifulSoup y requests para el scraping.

**Advertencia legal:** El scraping de sitios web puede violar los términos de servicio. Úsalo responsablemente y considera APIs oficiales si están disponibles.

## Instalación

1. Clona el repositorio:

   ```
   git clone https://github.com/LuisDavid0912/Letterbox_Scrapper.git
   cd Letterbox_Scrapper
   ```

2. Instala las dependencias:
   ```
   pip install -r requirements.txt
   ```

## Uso

### Para películas:

```python
from film import Film

film = Film()
film.set_film_name("the-substance")  # Nombre de la película en URL de Letterboxd
print(film.filmName)
print(film.filmSynopsis)
```

### Para usuarios:

```python
from user import PyBoxd

user = PyBoxd.user()
user.set_username("usuario_ejemplo")
user.get_profile_stats()
print(user)
```

## Mejoras pendientes

- Agregar logging para mejor depuración.
- Implementar tests unitarios.
- Manejar rate limiting y errores de red.
- Modularizar el código.

## Contribuciones

¡Bienvenidas! Abre issues o pull requests.
