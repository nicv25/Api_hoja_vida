# Api Hoja de Vida

API REST en Flask y MySQL para gestionar hojas de vida, con autenticación JWT y dos roles: aprendiz y reclutador. El aprendiz crea y edita su propia hoja de vida; el reclutador solo la consulta.

Es el backend de [Hoja_de_vida_React](https://github.com/nicv25/Hoja_de_vida_React). Proyecto de formación del SENA (ADSO), en desarrollo.

## Tecnologías

- Python y Flask
- MySQL (mysql-connector-python)
- Flask-JWT-Extended (autenticación con tokens)
- Flask-CORS

## Funcionalidades

- Registro e inicio de sesión con token JWT (expira a las 2 horas).
- Contraseñas guardadas con hash y validación de contraseña segura.
- Permisos por rol y por dueño: un aprendiz solo accede a su propia hoja de vida.
- CRUD de hojas de vida, estudios, experiencias, habilidades y cursos.
- Consulta completa de una hoja de vida en una sola petición.
- Búsqueda de hojas de vida por correo y listado general para reclutadores.

## Base de datos

Base `hoja_vida_db` en MySQL, con las tablas: usuarios, hojas_vida, formaciones_academicas, experiencias, habilidades y cursos.

## Cómo ejecutarlo

1. Instalar dependencias: `pip install -r requirements.txt`
2. Crear la base de datos `hoja_vida_db` en MySQL con las tablas anteriores.
3. Ajustar la conexión en `database.py` y definir la variable de entorno `JWT_SECRET_KEY`.
4. Iniciar el servidor: `python app.py` (queda en http://127.0.0.1:5000).
5. Opcional: crear un reclutador desde la terminal con `python crear_admin.py`.

## Rutas principales

- POST /api/registro-usuario y POST /api/login
- POST /api/registrohv y GET /api/mi-hoja-vida
- GET /api/hojas-vida/listado (solo reclutador)
- GET /api/hojas-vida/{id}/consulta_completa
- Estudios, experiencias, habilidades y cursos: rutas bajo /api/hojas-vida/{id}/ y /api/experiencias/{id}/
