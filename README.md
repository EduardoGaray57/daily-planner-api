# 🔧 Daily Planner API
 
API REST para la aplicación Daily Planner Web. Gestiona autenticación de usuarios y tareas diarias con soporte para estadísticas de productividad.
 
[![Python](https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white)](https://python.org/)
[![Django](https://img.shields.io/badge/Django-REST_Framework-092E20?logo=django&logoColor=white)](https://www.django-rest-framework.org/)
[![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-336791?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Railway](https://img.shields.io/badge/Deploy-Railway-0B0D0E?logo=railway&logoColor=white)](https://railway.app/)
 
## 🔗 Frontend
 
Este backend fue construido para consumirse desde la aplicación web Daily Planner.
 
👉 **[daily-planner-web](https://github.com/EduardoGaray57/daily-planner-web)** — repositorio del frontend
 
---
 
## 🛠️ Stack tecnológico
 
| Capa | Tecnología |
|---|---|
| Backend | Python + Django |
| API | Django REST Framework |
| Auth | JWT (SimpleJWT) |
| Base de datos | PostgreSQL |
| Deploy | Railway |
 
---
 
## 📡 Endpoints principales
 
### Autenticación
| Método | Endpoint | Descripción |
|---|---|---|
| POST | `/api/auth/register/` | Registro de usuario |
| POST | `/api/auth/login/` | Inicio de sesión (retorna JWT) |
| POST | `/api/auth/refresh/` | Renovar token de acceso |
 
### Tareas (requieren autenticación)
| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/api/planner/tasks/` | Listar tareas del usuario |
| POST | `/api/planner/tasks/` | Crear nueva tarea |
| PUT | `/api/planner/tasks/{id}/` | Actualizar tarea |
| DELETE | `/api/planner/tasks/{id}/` | Eliminar tarea |
 
---
 
## ⚙️ Correr localmente
 
```bash
# 1. Clonar el repositorio
git clone https://github.com/EduardoGaray57/daily-planner-api.git
cd daily-planner-api
 
# 2. Crear y activar entorno virtual
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # Linux/Mac
 
# 3. Instalar dependencias
pip install -r requirements.txt
 
# 4. Configurar variables de entorno
# Crear archivo .env con:
# SECRET_KEY=tu_clave_secreta
# DATABASE_URL=postgresql://usuario:password@localhost:5432/daily_planner
# DEBUG=True
 
# 5. Aplicar migraciones
python manage.py migrate
 
# 6. Iniciar servidor
python manage.py runserver
```
 
> La API queda disponible en `http://localhost:8000`
 
---
 
## 📁 Estructura del proyecto
 
```
daily-planner-api/
├── config/         # Configuración de Django (settings, urls, wsgi)
├── planner/        # App de tareas (models, views, serializers)
├── users/          # App de autenticación y usuarios
├── manage.py
├── requirements.txt
├── Procfile        # Configuración para Railway
└── .gitignore
```
 
---
 
## 🔐 Variables de entorno requeridas
 
```
SECRET_KEY=
DATABASE_URL=
DEBUG=
ALLOWED_HOSTS=
CORS_ALLOWED_ORIGINS=
```
 
---

## 🔗 Proyectos relacionados

- [daily-planner-api](https://github.com/EduardoGaray57/daily-planner-api) — Backend Django REST de esta aplicación
- [inventory-api](https://github.com/EduardoGaray57/inventory-api) — API REST de gestión de inventario con Swagger

---
 
## 👨‍💻 Autor
 
**Eduardo Garay**
- 📍 Quilicura, Santiago, Chile
- 🔗 [LinkedIn](https://www.linkedin.com/in/eduardo-garay-9b067b16b)
- 🐙 [GitHub](https://github.com/EduardoGaray57)
