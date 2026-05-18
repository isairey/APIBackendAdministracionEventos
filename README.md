<div align="center">

<img width="220" src="https://cdn-icons-png.flaticon.com/512/2920/2920222.png" />

# 🎪 Event Properties Rental System Backend

### API backend para la administración de eventos y renta de mobiliario 🚀

<p align="center">
  <b>Event Properties Rental System Backend</b> es una plataforma backend desarrollada para gestionar eventos, reservas, usuarios y propiedades de renta mediante una arquitectura moderna y escalable.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/EventRental-BackendSystem-blueviolet?style=for-the-badge">
  <img src="https://img.shields.io/badge/Node.js-API-339933?style=for-the-badge&logo=node.js&logoColor=white">
  <img src="https://img.shields.io/badge/Express-Server-black?style=for-the-badge&logo=express&logoColor=white">
  <img src="https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql&logoColor=white">
</p>

<p align="center">
  <a href="#-acerca-del-proyecto">Acerca</a> •
  <a href="#-módulos-del-sistema">Módulos</a> •
  <a href="#-tecnologías-utilizadas">Tecnologías</a> •
  <a href="#-instalación">Instalación</a> •
  <a href="#-api-rest">API</a>
</p>

</div>

---

# 🌌 Acerca del proyecto

**Event Properties Rental System Backend** es un sistema backend diseñado para administrar plataformas de renta de mobiliario y servicios para eventos sociales.

La API permite:

- 🎪 Gestionar eventos
- 🪑 Administrar mobiliario
- 📦 Controlar inventario
- 👥 Gestionar usuarios
- 📅 Procesar reservaciones
- 💳 Administrar pagos
- 🔐 Controlar autenticación
- 🌐 Integrar frontend y servicios externos

---

# ✨ Características

## 📦 Gestión de inventario

- 🪑 Registro de productos
- 📋 Gestión de categorías
- 📦 Control de stock
- 💰 Administración de precios
- 🖼️ Gestión de imágenes

---

## 👥 Gestión de usuarios

- 🔐 Login y autenticación
- 👤 Registro de clientes
- 🛡️ Roles y permisos
- 📄 Gestión de perfiles
- ⚡ Seguridad JWT

---

## 📅 Sistema de reservaciones

- 📆 Reservas en tiempo real
- 🎪 Gestión de eventos
- 📍 Registro de ubicaciones
- 💳 Administración de pagos
- 📊 Historial de órdenes

---

## ⚙️ API REST

- 🚀 Endpoints escalables
- 🔄 CRUD completo
- 📡 Arquitectura RESTful
- 🔐 Middleware de seguridad
- 📦 Respuestas JSON

---

# 👨‍💼 Módulos del sistema

## 👤 User Module

Sistema de administración de usuarios y autenticación.

### Funcionalidades

- Registro de usuarios
- Inicio de sesión
- Gestión de sesiones
- Roles administrativos
- Recuperación de acceso

---

## 🎪 Event Module

Módulo encargado de la gestión de eventos.

### Funcionalidades

- Crear eventos
- Editar reservaciones
- Consultar disponibilidad
- Administración de órdenes
- Historial de eventos

---

## 🪑 Rental Properties Module

Módulo principal de mobiliario y propiedades para renta.

### Funcionalidades

- Gestión de productos
- Inventario dinámico
- Control de disponibilidad
- Gestión de precios
- Administración de categorías

---

# 🛠️ Tecnologías utilizadas

## ⚙️ Backend

<p>
  <img src="https://skillicons.dev/icons?i=nodejs,express" />
</p>

- Node.js
- Express.js
- REST API
- Middleware
- JWT Authentication

---

## 🗄️ Base de datos

<p>
  <img src="https://skillicons.dev/icons?i=mysql" />
</p>

- MySQL
- SQL Queries
- Relaciones SQL
- Persistencia de datos

---

## 🔐 Seguridad

<p>
  <img src="https://skillicons.dev/icons?i=postman" />
</p>

- JWT
- API Security
- Protected Routes
- Token Validation

---

## 🧰 Herramientas

<p>
  <img src="https://skillicons.dev/icons?i=git,github,vscode,npm" />
</p>

- Git
- GitHub
- VS Code
- NPM
- Postman

---

# 📂 Estructura del proyecto

```bash
event-properties-rental-system-backend/
│
├── controllers/             # Controladores de la API
├── models/                  # Modelos de base de datos
├── routes/                  # Rutas REST
├── middleware/              # Middlewares y autenticación
├── config/                  # Configuración del servidor
├── database/                # Scripts SQL
├── uploads/                 # Archivos e imágenes
├── utils/                   # Funciones auxiliares
├── server.js                # Entrada principal
├── package.json
├── .env
└── README.md
```

---

# ⚡ Instalación

## 📋 Requisitos

- Node.js
- NPM
- MySQL
- Postman
- VS Code

---

# 🚀 Configuración del proyecto

## 1️⃣ Clonar repositorio

```bash
git clone https://github.com/isairey/event-properties-rental-system-backend.git
```

---

## 2️⃣ Entrar al proyecto

```bash
cd event-properties-rental-system-backend
```

---

## 3️⃣ Instalar dependencias

```bash
npm install
```

---

## 4️⃣ Configurar variables de entorno

Crear archivo:

```bash
.env
```

Agregar:

```env
PORT=5000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=
DB_NAME=event_rental_system
JWT_SECRET=your_secret_key
```

---

## 5️⃣ Ejecutar servidor

```bash
npm start
```

o en desarrollo:

```bash
npm run dev
```

---

# 📡 API REST

## 🔐 Autenticación

- Login JWT
- Registro de usuarios
- Middleware protegido
- Roles administrativos

---

## 🎪 Eventos

- Crear eventos
- Editar reservaciones
- Eliminar eventos
- Consultar historial

---

## 🪑 Productos y renta

- CRUD de productos
- Gestión de inventario
- Control de disponibilidad
- Administración de precios

---

# 📊 Funcionalidades principales

## 📦 Gestión de inventario

- Control de stock
- Registro de productos
- Administración de categorías
- Gestión multimedia

---

## 👥 Administración de usuarios

- Roles y permisos
- Seguridad JWT
- Gestión de sesiones
- Protección de rutas

---

## 📅 Gestión de eventos

- Reservaciones
- Calendario de eventos
- Control administrativo
- Seguimiento de órdenes

---

# 🧠 Objetivos del proyecto

## 🎯 Aprendizaje y desarrollo

- Arquitectura backend
- APIs RESTful
- Bases de datos SQL
- Seguridad JWT
- Node.js y Express
- Integración frontend/backend
- Gestión de eventos

---

# 🚧 Roadmap

## 🔮 Próximas mejoras

- ☁️ Deploy en cloud
- 📱 API móvil
- 💳 Pasarela de pagos
- 📊 Dashboard avanzado
- 🔔 Notificaciones en tiempo real
- 🤖 Recomendaciones inteligentes
- 🌐 Microservicios

---

# 🤝 Contribuciones

Las contribuciones son bienvenidas ❤️

## Cómo contribuir

1. Fork del proyecto

```bash
git checkout -b feature/nueva-funcionalidad
```

2. Commit

```bash
git commit -m "✨ Nueva funcionalidad"
```

3. Push

```bash
git push origin feature/nueva-funcionalidad
```

4. Pull Request 🚀

---

# 👨‍💻 Desarrollador

<div align="center">

## Isai Reyes — Full Stack Developer

Desarrollador apasionado por sistemas de renta, plataformas administrativas y arquitecturas backend modernas 🚀

</div>

---

# 🌟 Apoya el proyecto

⭐ Dale una estrella  
🍴 Haz fork  
📢 Comparte el proyecto

---

# 📜 Licencia

Proyecto open source bajo licencia MIT orientado al aprendizaje y desarrollo de plataformas backend para gestión de eventos y renta de mobiliario.

---

<div align="center">

### 🎪 Event Properties Rental System Backend — infraestructura moderna para plataformas de renta y eventos 🚀

</div>
