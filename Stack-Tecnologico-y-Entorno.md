# ⚙️ Stack Tecnológico y Entorno

Esta sección describe las tecnologías utilizadas en el desarrollo del proyecto TrazApp Supermercados, así como la configuración recomendada del entorno de trabajo.

---

## 🧩 Arquitectura General

El sistema está compuesto por una arquitectura modular desacoplada basada en servicios web, con comunicación mediante APIs REST. Está dividido en:

- Frontend (interfaz de usuario web)
- Backend (API y lógica de negocio)
- App móvil (comerciante)
- Base de datos (MySQL)
- Integración con TrazApp (API externa)
- Servicios auxiliares (correo, notificaciones)

---

## 🌐 Frontend

- **Framework:** React
- **Librerías UI:** TailwindCSS + shadcn/ui
- **Manejo de estado:** Context API o Zustand (por definir)
- **Consumo de APIs:** Fetch o Axios
- **Routing:** React Router
- **Autenticación:** Token (JWT) desde backend
- **Estilo visual:** Minimalista, moderno, responsivo

---

## 🖥️ Backend

- **Framework:** Flask (Python)
- **Tipo de API:** RESTful
- **ORM:** SQLAlchemy o consultas SQL nativas (según necesidad)
- **Autenticación:** JWT
- **Control de acceso:** Gestión por roles y permisos
- **Servicios integrados:**
  - Envío de correos electrónicos (SMTP o servicio externo)
  - Validaciones de entrada/salida
  - Logs de auditoría

---

## 🛢️ Base de Datos

- **Motor:** MySQL
- **Modelo:** Relacional
- **Migraciones:** Alembic (opcional)
- **Seguridad:** Accesos restringidos por entorno, cifrado de credenciales y backups automatizados

---

## 📱 App Móvil - Comerciante

- **Plataforma:** Android
- **Lenguaje base:** React Native (existente)
- **Actualización:** Integración con backend para registro de desembarques y sincronización con mercado virtual
- **Autenticación:** Con la misma cuenta asociada a TrazApp

---

## 🐳 Contenedores y Orquestación

- **Docker:** Usado para contenedores de frontend, backend y base de datos
- **Docker Compose:** Para levantar servicios de desarrollo local de forma rápida
- **Servicios incluidos:**
  - `frontend`
  - `backend`
  - `db` (MySQL)
  - `adminer` o `phpMyAdmin` (opcional, para administración de BD)
- **.env:** Variables configuradas para entorno de desarrollo local

---

## 🧪 Entorno de Desarrollo

- **Editor sugerido:** Cursor AI o VS Code
- **Control de versiones:** Git + GitHub (repos separados)
- **Gestión de tareas:** GitHub Projects
- **Gestión de historias:** Issues con formato estandarizado
- **Entorno Python:** `venv` o `poetry`
- **Previsualización local:** Navegador + Docker

---

## 📦 Repositorios del Proyecto

| Repositorio | Propósito | URL |
|-------------|-----------|-----|
| `supermarket-fe` | Código fuente del frontend (React) | [github.com/DASS-MX/supermarket-fe](https://github.com/DASS-MX/supermarket-fe) |
| `supermarket-be` | Código fuente del backend (Flask API) | [github.com/DASS-MX/supermarket-be](https://github.com/DASS-MX/supermarket-be) |
| `supermarket-docs` | Documentación funcional y técnica del sistema | [github.com/DASS-MX/supermarket-docs](https://github.com/DASS-MX/supermarket-docs) |

---

## 🔐 Seguridad

- Todos los accesos autenticados requieren tokens JWT
- Protección de endpoints según rol
- Manejo seguro de contraseñas y datos sensibles
- Políticas de control de acceso definidas por módulo

---

> Última actualización: 23 de marzo de 2025
