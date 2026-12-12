# Práctica 9. Hola Docker

Proyecto de Frameworks de Software II. Django renderiza la plantilla de inicio con el mensaje **¡Hola desde Docker!**. La configuración de desarrollo usa `DEBUG = True` y SQLite.

## Ejecutar desde cero

Con Docker Desktop abierto en macOS:

```bash
git clone https://github.com/soofigw/hola-docker.git
cd hola-docker
docker compose up --build -d
docker compose ps
docker compose exec web python manage.py check
docker compose exec web python -m black --version
```

Abre [http://127.0.0.1:8080/](http://127.0.0.1:8080/). Para revisar los registros, usa `docker compose logs -f web`. Para detener la práctica, usa `docker compose down`.

## Versiones comprobadas

| Componente | Versión observada |
| --- | --- |
| Docker Desktop | 4.102.0 (247973) |
| Docker Engine (cliente y servidor) | 29.10.1 |
| Docker Compose | v5.8.1 |
| Imagen oficial | `python:3.13-slim-trixie` |
| Python | 3.13.18 |
| Django | 5.2.20 LTS |
| Black | 26.12.0 |
| SQLite | 3.46.1 |
| Ubuntu del reto | 24.04.5 LTS |

Docker Engine y Compose cumplen la recomendación de Docker 29 o posterior y Compose v5.

## Tema 3.1.2 · Ubuntu interactivo

Se ejecutó `docker run -it` con `ubuntu:24.04` y Bash. `pwd`, `ls -la /` y `cat /etc/os-release` mostraron la raíz y la versión Ubuntu 24.04.5 LTS. `uname -r` identificó el kernel LinuxKit que usa Docker Desktop.

Se escribió un archivo en `/tmp` y otro en `/datos`, un volumen con nombre. Al salir de Bash el contenedor quedó en estado `exited`. Después de arrancar el mismo contenedor, ambos archivos seguían presentes. Tras eliminar ese contenedor y crear otro con el mismo volumen, el archivo de `/tmp` desapareció y el de `/datos` persistió.

Una **imagen** es la plantilla de solo lectura. Un **contenedor** es una instancia con sus procesos y una capa escribible propia. Las **capas** conservan los cambios de sistema de archivos incorporados al construir una imagen. Un **volumen** de Docker almacena datos fuera de la capa escribible. La rúbrica menciona preguntas específicas del reto, cuyo texto no aparece en el material disponible.

## Tema 3.1.3 · Puertos, montaje y caché

- **Puerto.** Compose publica `127.0.0.1:8080:8000`. El primer puerto pertenece a la Mac y el segundo al contenedor. `EXPOSE 8000` declara el puerto de la imagen.
- **Prueba de loopback.** Con un archivo de Compose temporal, el comando se cambió a `python manage.py runserver 127.0.0.1:8000`. La petición interna obtuvo HTTP 200 y desde la Mac `curl` devolvió código 52 (`Empty reply from server`). Docker reenvía a la interfaz de red del contenedor y el proceso escuchaba solo en su loopback. Al restaurar `0.0.0.0:8000` se recuperó HTTP 200 desde la Mac.
- **Montaje.** `.:/app` vincula el directorio local con el contenedor para que el servidor de desarrollo lea los cambios del código. SQLite también queda en el directorio local si la aplicación llega a crear su archivo.
- **Caché.** La primera imagen se construyó sin Black. Al agregarlo a `requirements.txt`, BuildKit marcó `WORKDIR /app` como `CACHED`. Volvió a ejecutar `COPY requirements.txt .`, la instalación con pip y `COPY . .`. El contenido de `requirements.txt` cambió y la caché de los pasos que dependían de esa copia dejó de ser válida. En la reconstrucción inmediata sin cambios, los cuatro pasos aparecieron como `CACHED`. Instalar las dependencias antes de copiar el código permite reutilizar la instalación al editar solo una plantilla o un archivo Python.

## Referencias

- [Docker Docs · Invalidación de la caché](https://docs.docker.com/build/cache/invalidation/)
- [Docker Docs · Publicación de puertos](https://docs.docker.com/engine/network/port-publishing/)
- [Django 5.2 · runserver](https://docs.djangoproject.com/en/5.2/ref/django-admin/#runserver)
