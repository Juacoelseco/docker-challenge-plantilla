# Taller Docker Challenge — Repositorio plantilla
**Estudiante:** Juan Manuel Cardona Patiño
**Código:** 2369559

Este repositorio contiene una aplicación Flask ya implementada y un evaluador para el taller. Tu tarea es crear `Dockerfile` y `docker-compose.yml`.

1. Lee `ENUNCIADO.md`.
2. Crea los dos archivos requeridos en la raíz.
3. No modifiques `app.py`, `requirements.txt` ni el evaluador.
4. Sube el proyecto a tu repositorio individual de GitHub.
5. Revisa la pestaña **Actions** para consultar las pruebas.

Estructura final: añade `Dockerfile` y `docker-compose.yml` a los archivos existentes.

No subas tokens, contraseñas reales ni otros secretos. El workflow es una ayuda de verificación; el docente también revisará el repositorio y tu comprensión.

## Mi solución

Repositorio: https://github.com/Juacoelseco/docker-challenge-plantilla

### Contenedores activos

```
              Name                            Command              State                    Ports                  
-------------------------------------------------------------------------------------------------------------------
docker-challenge-plantilla_db_1    docker-entrypoint.sh postgres   Up      5432/tcp                                
docker-challenge-plantilla_web_1   python app.py                   Up      0.0.0.0:5000->5000/tcp,:::5000->5000/tcp
```

### Configuración de Docker Compose

```yaml
services:
  db:
    environment:
      POSTGRES_DB: challenge
      POSTGRES_PASSWORD: challengepass
      POSTGRES_USER: challenge
    image: postgres:16
    volumes:
    - postgres_data:/var/lib/postgresql/data:rw
  web:
    build:
      context: /root/docker-challenge-plantilla
    depends_on:
      db:
        condition: service_started
    environment:
      DATABASE_URL: postgresql://challenge:challengepass@db:5432/challenge
    ports:
    - published: 5000
      target: 5000
version: '3.9'
volumes:
  postgres_data: {}

```

### Conexión a PostgreSQL

Utilicé db porque es el nombre del servicio de PostgreSQL. Si utilizara localhost, Flask intentaría conectarse a su propio contenedor.

### Persistencia

Utilicé el volumen postgres_data. Después de ejecutar docker-compose down y volver a iniciar los contenedores, comprobé que la tarea seguía guardada.

