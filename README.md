# Arrenda — API de Gestión de Contratos de Arriendo

API REST para la gestión de contratos de arrendamiento. Construida con **FastAPI + MySQL**, autenticación JWT y dos roles de usuario (`ARRENDADOR` y `ARRENDATARIO`). Permite administrar cuentas, contratos y exportar recibos en PDF/PNG.

El cliente web vive en un repositorio aparte: [jhoncarlosam-dev/arrenda-web](https://github.com/jhoncarlosam-dev/arrenda-web).

---

## Estructura del repositorio

Este repo contiene **solo el backend**. El código de la API está en la raíz (no hay un monorepo `arrenda-backend` / `arrenda-frontend`).

```
arrenda/
├── app/                  # Aplicación FastAPI
├── migrations/           # Migraciones Alembic
├── tests/                # Suite de pruebas (Pytest)
├── docker-compose.yml    # API + MySQL
├── Dockerfile
├── init_db.py            # Aplica migraciones
├── alembic.ini
└── requirements.txt
```

---

## Stack Tecnológico

| Capa | Tecnología |
|---|---|
| Framework | FastAPI 0.100+ |
| Servidor | Uvicorn |
| ORM | SQLAlchemy 2.0+ |
| Base de datos | MySQL 8.0 |
| Migraciones | Alembic |
| Autenticación | JWT (python-jose) |
| Hashing | Passlib / bcrypt |
| Validación | Pydantic 2.0+ |
| Rate limiting | SlowAPI (60 req/min por IP) |
| Exportación PDF | ReportLab |
| Exportación PNG | Pillow |
| Testing | Pytest + HTTPX |

---

## Roles y Permisos

| Acción | ARRENDADOR | ARRENDATARIO |
|---|---|---|
| Registrar e iniciar sesión | ✅ | ✅ |
| Ver y editar perfil | ✅ | ✅ |
| Cambiar contraseña | ✅ | ✅ |
| Verificar correo | ✅ | ✅ |
| **Crear contrato** | ✅ | ❌ |
| **Editar contrato propio** | ✅ | ❌ |
| **Eliminar contrato propio** | ✅ | ❌ |
| Ver contratos | ✅ | ✅ |
| **Exportar recibo PDF/PNG** | ❌ | ✅ |

---

## Inicio Rápido

### Prerrequisitos

- Python 3.11+
- MySQL Server 8.0 (local o en contenedor Docker)
- (Opcional) Docker y Docker Compose

---

### Variables de entorno

No hay `.env.example` versionado: tanto `.env` como `.env.example` están en `.gitignore`. Crea un archivo `.env` en la **raíz del repo** con al menos estas variables.

**Obligatorias** (sin valor por defecto; la app no arranca si faltan):

```env
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=<tu_contraseña>
DB_NAME=arrenda_db

SECRET_KEY=<clave-secreta-larga-y-aleatoria>
```

**Opcionales** (tienen default en `app/core/config.py`):

```env
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30

ENV=development
VERSION=1.0.0
API_V1_STR=/api/v1

# JSON: pydantic-settings espera una lista. Por defecto:
# ["http://localhost:3000", "http://localhost:5173"]
CORS_ORIGINS=["http://localhost:5173","http://localhost:3000"]
```

| Variable | Descripción |
|---|---|
| `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` | Conexión MySQL |
| `SECRET_KEY` | Firma de tokens JWT (acceso, reset de contraseña y verificación de email) |
| `ALGORITHM` | Algoritmo JWT. Default: `HS256` |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Vida del token de acceso. Default: `30` |
| `ENV` | `development` (default) habilita Swagger/ReDoc/OpenAPI. `production` los desactiva |
| `CORS_ORIGINS` | Orígenes permitidos por CORS. Default: Vite (`:5173`) y CRA (`:3000`) |
| `VERSION`, `API_V1_STR` | Metadatos de la API |

Crea manualmente la base de datos `arrenda_db` en MySQL si no usas Docker Compose (Compose la crea con `MYSQL_DATABASE`).

---

### Desarrollo local (Python)

```bash
python -m venv venv

# Windows
.\venv\Scripts\activate
# Linux / Mac
source venv/bin/activate

pip install -r requirements.txt
```

Crea el `.env` (sección anterior), luego:

```bash
python init_db.py
# equivalente: alembic upgrade head

uvicorn app.main:app --reload
# API disponible en http://localhost:8000
```

---

### Docker (API + MySQL)

Compose espera un `.env` en la raíz: el servicio `db` interpola `DB_PASSWORD` y `DB_NAME`, y el servicio `api` carga el archivo con `env_file`. Dentro del contenedor de la API, `DB_HOST` se fuerza a `db`.

```bash
docker-compose up --build
```

- API: `http://localhost:8000`
- MySQL: `localhost:3306`

La API espera a que MySQL esté saludable antes de arrancar. Las migraciones **no** se ejecutan solas; en el primer arranque:

```bash
docker-compose exec api python init_db.py
```

---

## Frontend

Este repositorio no incluye la aplicación web. El frontend (React 18 + Vite) está en:

**https://github.com/jhoncarlosam-dev/arrenda-web**

En desarrollo local, ese cliente suele apuntar a `http://localhost:8000/api/v1` (`VITE_API_BASE_URL`) y envía el JWT en cada petición autenticada. Si el front corre en un origen distinto a `http://localhost:5173` o `http://localhost:3000`, actualiza `CORS_ORIGINS`.

---

## Estructura del Backend

```
.
├── app/
│   ├── api/                    # Rutas HTTP
│   │   ├── auth.py             # Login
│   │   ├── users.py            # Gestión de usuarios y cuenta
│   │   ├── contracts.py        # CRUD de contratos
│   │   ├── export.py           # Exportación PDF/PNG
│   │   └── error_handlers.py   # Manejo global de errores
│   ├── core/
│   │   ├── config.py           # Configuración y variables de entorno
│   │   ├── limiter.py          # Rate limiting
│   │   └── pagination.py       # Utilidades de paginación
│   ├── db/
│   │   ├── base.py             # Base declarativa SQLAlchemy
│   │   └── session.py          # Gestión de sesiones DB
│   ├── export/
│   │   ├── pdf_service.py      # Generación de PDFs
│   │   └── png_service.py      # Generación de PNGs
│   ├── middleware/
│   │   └── logging.py          # Logging de requests
│   ├── models/
│   │   ├── user.py             # Modelo User
│   │   └── contract.py         # Modelo Contract (soft delete)
│   ├── schemas/
│   │   ├── user.py             # Schemas de usuario
│   │   ├── contract.py         # Schemas de contrato
│   │   └── token.py            # Schemas JWT
│   ├── security/
│   │   ├── jwt.py              # Creación y verificación de tokens
│   │   ├── password.py         # Hashing de contraseñas
│   │   ├── tokens.py           # Tokens con propósito (reset, verificación)
│   │   └── dependencies.py     # Dependencias de autenticación y roles
│   ├── services/
│   │   ├── user_service.py     # Lógica de negocio de usuarios
│   │   └── contract_service.py # Lógica de negocio de contratos
│   └── main.py                 # Inicialización de la app FastAPI
├── migrations/                 # Migraciones Alembic
├── tests/                      # Suite de pruebas
├── alembic.ini
├── docker-compose.yml
├── Dockerfile
├── init_db.py
└── requirements.txt
```

---

## Endpoints de la API

Todos los endpoints tienen el prefijo `/api/v1`.

### Autenticación

| Método | Ruta | Descripción | Acceso |
|---|---|---|---|
| `POST` | `/auth/login` | Login con email y contraseña, retorna JWT | Público |

### Usuarios

| Método | Ruta | Descripción | Acceso |
|---|---|---|---|
| `POST` | `/users/` | Registrar nuevo usuario | Público |
| `GET` | `/users/me` | Obtener perfil propio | Autenticado |
| `PATCH` | `/users/me` | Actualizar nombre o email | Autenticado |
| `POST` | `/users/me/password` | Cambiar contraseña | Autenticado |
| `GET` | `/users/{user_id}` | Obtener usuario por ID | Autenticado |
| `POST` | `/users/me/verify-email/request` | Solicitar verificación de email | Autenticado |
| `POST` | `/users/verify-email/confirm` | Confirmar email con token | Público |
| `POST` | `/users/password-reset/request` | Solicitar restablecimiento de contraseña | Público |
| `POST` | `/users/password-reset/confirm` | Confirmar nueva contraseña con token | Público |

> El envío de correo es un stub: los tokens de reset y de verificación se escriben en los logs (`app/services/user_service.py`), no se mandan por SMTP.

### Contratos

| Método | Ruta | Descripción | Acceso |
|---|---|---|---|
| `POST` | `/contracts/` | Crear contrato | ARRENDADOR |
| `GET` | `/contracts/me` | Listar contratos propios (paginado) | Autenticado |
| `GET` | `/contracts/{id}` | Obtener contrato por ID | Partes del contrato |
| `PUT` | `/contracts/{id}` | Actualizar contrato | ARRENDADOR (propietario) |
| `DELETE` | `/contracts/{id}` | Eliminar contrato (soft delete) | ARRENDADOR (propietario) |

### Exportación de Recibos

| Método | Ruta | Descripción | Acceso |
|---|---|---|---|
| `GET` | `/receipts/{id}/export/pdf` | Exportar recibo como PDF | ARRENDATARIO |
| `GET` | `/receipts/{id}/export/png` | Exportar recibo como PNG | ARRENDATARIO |

**Paginación:** `?skip=0&limit=20` (máximo 100 por página)

**Errores:** JSON con forma `{ "success": false, "message": "...", "data": ... }`.

---

## Modelos de Base de Datos

### User

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | PK | Identificador único |
| `nombre` | String | Nombre completo |
| `email` | String (unique) | Correo electrónico |
| `password` | String | Contraseña hasheada (bcrypt) |
| `role` | Enum | `ARRENDADOR` o `ARRENDATARIO` |
| `is_verified` | Boolean | Estado de verificación de email |
| `created_at` | DateTime | Fecha de creación (UTC) |

### Contract

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | PK | Identificador único |
| `arrendador_id` | FK → users | ID del arrendador |
| `arrendatario_id` | FK → users | ID del arrendatario |
| `direccion` | String | Dirección del inmueble |
| `tipo` | String | Tipo: residencial / comercial / mixto |
| `valor` | Numeric(10,2) | Valor mensual del arriendo |
| `servicios` | Text (nullable) | Servicios incluidos |
| `clausulas_opcionales` | JSON (nullable) | Cláusulas adicionales |
| `created_at` | DateTime | Fecha de creación (UTC) |
| `deleted_at` | DateTime (nullable) | Soft delete |

---

## Autenticación JWT

- **Algoritmo:** HS256
- **Expiración del token:** 30 minutos (configurable)
- **Header:** `Authorization: Bearer <token>`
- **Payload:** `{ user_id, role, exp }`

Tokens de propósito especial (reset de contraseña: 1h, verificación de email: 24h) usan un campo `purpose` adicional.

---

## Documentación Interactiva

Con el backend corriendo y `ENV` distinto de `production`:

- Swagger UI: [http://localhost:8000/docs](http://localhost:8000/docs)
- ReDoc: [http://localhost:8000/redoc](http://localhost:8000/redoc)
- OpenAPI JSON: [http://localhost:8000/api/v1/openapi.json](http://localhost:8000/api/v1/openapi.json)

---

## Pruebas

```bash
pytest
```

Los tests usan SQLite (`test.db`) con un override de sesión definido en `tests/conftest.py`. No necesitas MySQL para la suite.
