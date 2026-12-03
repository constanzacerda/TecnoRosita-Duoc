# 🛒 TecnoRosita — Plataforma E-Commerce Full-Stack (DSY1104)

**Aplicación web de comercio electrónico especializada en periféricos y hardware gamer**  
Proyecto académico para **Desarrollo Fullstack II (Duoc UC)**  
Desarrollado por **Constanza Camila Cerda Bravo** y **Juan Carlos Alvarado Ortega**

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![React Bootstrap](https://img.shields.io/badge/React_Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![Axios](https://img.shields.io/badge/Axios-5A29E4?style=for-the-badge&logo=axios&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-Auth-111827?style=for-the-badge&logo=jsonwebtokens&logoColor=e8b74d)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3.3.5-22c55e?style=for-the-badge&logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL_8.0-tecnorosita__v2-0ea5e9?style=for-the-badge&logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Nginx_SPA-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-15%2F15_Aprobadas-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)

---

> [!IMPORTANT]
> El sistema integra un **Frontend SPA en React + Vite** servido con **Nginx** (`http://localhost:1406`) y conectado mediante **Axios + JWT** a una **API REST en Spring Boot 3.3.5** (`http://localhost:1405/api/v1`) con persistencia relacional en **MySQL 8.0 (`tecnorosita_v2`)**.

---

## 🔐 Credenciales de Prueba (`tecnorosita_v2`)

| Perfil | Usuario | Correo | Contraseña | Permisos y Alcance |
| :--- | :--- | :--- | :--- | :--- |
| ![Administrador](https://img.shields.io/badge/ADMINISTRADOR-e8b74d?style=flat-square) | Juan Carlos | `admin@tecnorosita.cl` | `admin123` | Acceso total a `/admin` y `/admin/productos`, CRUD de productos, métricas y usuarios. |
| ![Vendedor](https://img.shields.io/badge/VENDEDOR-0ea5e9?style=flat-square) | Constanza Cerda | `vendedor@tecnorosita.cl` | `vende123` | Acceso a `/admin/productos` en **modo lectura** (inventario y órdenes). Bloqueado en `/admin`. |
| ![Cliente](https://img.shields.io/badge/CLIENTE-8b5cf6?style=flat-square) | Cliente Frecuente | `cliente@correo.cl` | `cliente123` | Registro desde `/registro`. Compra en catálogo, carrito y boleta electrónica. Bloqueado en vistas admin. |

---

## ⚡ Inicio Rápido

### 🐳 Opción 1: Despliegue Completo con Docker Compose *(Recomendado)*
Con ambos repositorios clonados dentro de la misma carpeta padre (`TecnoRosita-Backend` y `TecnoRosita-Duoc`), ejecuta desde el backend:

```bash
cd Backend
docker compose up --build -d
docker compose ps
```

* **Tienda Web (Frontend Nginx):** `http://localhost:1406`
* **API REST (Backend Spring Boot):** `http://localhost:1405/api/v1`
* **Swagger UI:** `http://localhost:1405/swagger-ui/index.html`
* **MySQL (`tecnorosita_v2`):** `localhost:1404` *(interno `db:3306`)*

### 💻 Opción 2: Ejecución en Modo Desarrollo Local (`Vite`)
Con el backend corriendo en `http://localhost:1405/api/v1` (Docker):

```bash
cd frontend
npm install
npm test
npm run dev
```

La SPA quedará disponible en **`http://localhost:5173`** apuntando por defecto a **`http://localhost:1405/api/v1`** (configurable mediante `VITE_API_URL` en `src/services/api.js`).

> [!TIP]
> **Reinicio rápido de sesión local en el navegador:** `F12` → **Application** → **Local Storage** → **Clear**.

---

## 🏗️ 1. Arquitectura y Stack Tecnológico

| Capa | Tecnologías Utilizadas | Detalle / Punto de Conexión |
| :--- | :--- | :--- |
| **Frontend (SPA)** | React, Vite, React Router DOM, React Bootstrap, Axios, `jwt-decode` | Docker Nginx en `http://localhost:1406` *(Dev: `http://localhost:5173`)* |
| **Backend (API REST)** | Java 17, Spring Boot 3.3.5, Spring Security (`JWT` + `BCrypt`), Spring Data JPA | API REST en `http://localhost:1405/api/v1` *(IDE: `8080`)* |
| **Base de Datos** | MySQL 8.0 | Esquema `tecnorosita_v2` en puerto `1404` *(red interna `db:3306`)* |
| **Infraestructura** | Docker Compose, Node 22 Alpine, Nginx Alpine (`nginx.conf`) | Red aislada `tecnorosita-net` con soporte de recarga SPA (`F5`) |
| **Pruebas Unitarias** | Vitest + React Testing Library (`jsdom`) | `4` archivos de prueba — **`15/15` tests aprobados** |

### 📁 Estructura del Proyecto (`frontend/`)

```text
frontend/
├── Dockerfile                      # Multi-stage Node 22 Alpine + Nginx Alpine (ARG VITE_API_URL)
├── .dockerignore                   # Exclusión de node_modules y archivos locales
├── nginx.conf                      # Soporte SPA (try_files $uri$uri/ /index.html) sin 404 en F5
├── package.json
├── vite.config.js
└── src/
    ├── __tests__/                  # Pruebas unitarias automatizadas (Vitest)
    │   ├── Checkout.test.jsx       # 4 tests
    │   ├── ProductCard.test.jsx    # 5 tests
    │   └── ventasService.test.js   # 3 tests
    ├── components/                 # Componentes reutilizables y seguridad de rutas
    │   ├── AdminProductRow.jsx     # Renderizado condicional por rol ({!esVendedor && ...})
    │   ├── AlertaStock.jsx
    │   ├── Footer.jsx
    │   ├── MenuNavegacion.jsx      # Barra dinámica por rol y contador reactivo del carrito
    │   ├── ProductCard.jsx
    │   ├── ProtectedRoute.jsx      # Protección de rutas privadas por rol
    │   └── ResumenOrden.jsx
    ├── context/
    │   └── AuthContext.jsx         # Persistencia JWT en localStorage + decodificación jwt-decode
    ├── data/
    │   ├── productos.js
    │   ├── ventasService.js
    │   └── ventasService.test.js   # 3 tests
    ├── services/                   # Interceptores JWT y consumo real de la API REST
    │   ├── api.js                  # baseURL: VITE_API_URL || 'http://localhost:1405/api/v1'
    │   ├── authService.js
    │   ├── productoService.js
    │   └── ventasService.js
    └── views/                      # Vistas principales de la aplicación
        ├── AdminDashboardView.jsx  # /admin (Exclusivo ADMINISTRADOR)
        ├── AdminView.jsx           # /admin/productos (ADMINISTRADOR y VENDEDOR)
        ├── BlogView.jsx
        ├── CartView.jsx
        ├── CategoriasView.jsx
        ├── CheckoutView.jsx        # Flujo de compra en 3 pasos + Boleta electrónica
        ├── ContactoView.jsx
        ├── HomeView.jsx
        ├── LoginView.jsx
        ├── ProductDetailView.jsx
        └── RegistroView.jsx
```

---

## 🚀 2. Guía de Instalación (Clonado en Otro Computador)

### 📋 Requisitos Previos
* **Modo Docker (recomendado):** Docker Desktop y Git.
* **Modo Desarrollo Local:** Node.js (`v18` o superior), Java JDK 17+ y Maven.

### Paso 1: Clonar ambos repositorios en la misma carpeta
```bash
git clone [https://github.com/juancajk/TecnoRosita-Duoc.git](https://github.com/juancajk/TecnoRosita-Duoc.git)
git clone [https://github.com/constanzacerda/TecnoRosita-Backend.git](https://github.com/constanzacerda/TecnoRosita-Backend.git)
```

### Paso 2: Levantar el ecosistema completo con Docker Compose
```bash
cd TecnoRosita-Backend
docker compose up --build -d
```

> [!WARNING]
> Si trabajas en modo local (`npm run dev`), ejecuta siempre los comandos de `npm` dentro de la carpeta **`frontend/`**. En Windows PowerShell, si el sistema bloquea scripts `.ps1`, utiliza **`npm.cmd test`** y **`npm.cmd run dev`**.

---

## 🧪 3. Ejecución de Pruebas Unitarias (Vitest)

Desde la carpeta `frontend/`:

```bash
npm test
```

### 📊 Cobertura Actual de Pruebas Automatizadas (`4` archivos · `15/15` aprobadas)

| Archivo de Prueba | Cantidad | Cobertura Validada |
| :--- | :---: | :--- |
| `src/__tests__/ProductCard.test.jsx` | ![5 tests](https://img.shields.io/badge/5_tests-22c55e?style=flat-square) | Renderizado de título, categoría, precio CLP, stock disponible y bloqueo de botón cuando el stock es `0`. |
| `src/__tests__/Checkout.test.jsx` | ![4 tests](https://img.shields.io/badge/4_tests-22c55e?style=flat-square) | Renderizado de formulario, inputs controlados, validación de campos obligatorios y cálculo de totales. |
| `src/__tests__/ventasService.test.js` | ![3 tests](https://img.shields.io/badge/3_tests-22c55e?style=flat-square) | Persistencia/limpieza de carrito, generación de órdenes `ORD-` y validación de correos únicos. |
| `src/data/ventasService.test.js` | ![3 tests](https://img.shields.io/badge/3_tests-22c55e?style=flat-square) | Lógica de carrito, cálculo de órdenes y control de duplicados en datos de ventas. |

---

## ✨ 4. Funcionalidades Implementadas (Cobertura de Rúbrica)

### 🛡️ Control de Acceso y Renderizado Condicional por Rol

> **Autenticación JWT:** Inicio de sesión y registro con almacenamiento de token en `localStorage`, decodificación de claims (`sub`, `rol`) en `AuthContext` e interceptores **Axios** que inyectan `Authorization: Bearer <token>` y gestionan respuestas `401` y `403`.

| Ruta | Roles Permitidos | Comportamiento y Funcionalidades |
| :--- | :--- | :--- |
| **`/admin`** *(Dashboard Admin)* | ![Administrador](https://img.shields.io/badge/ADMINISTRADOR-e8b74d?style=flat-square) | Exclusivo para `ADMINISTRADOR`. Métricas en tiempo real (11 categorías, stock total, órdenes/boletas y cuentas), CRUD completo en MySQL y listado de usuarios. |
| **`/admin/productos`** *(Gestión de Tienda)* | ![Administrador](https://img.shields.io/badge/ADMINISTRADOR-e8b74d?style=flat-square) ![Vendedor](https://img.shields.io/badge/VENDEDOR-0ea5e9?style=flat-square) | `ADMINISTRADOR` (CRUD total) y `VENDEDOR` (**Modo Lectura**: consulta de inventario y órdenes sin columna *Acciones* ni botones de edición/eliminación). |
| **Acceso no autorizado** | ![Cliente](https://img.shields.io/badge/CLIENTE-8b5cf6?style=flat-square) `Sin sesión` | `ProtectedRoute` bloquea y redirige a usuarios sin permisos al intentar acceder por URL a vistas administrativas. |

### 🔍 Sistema Avanzado de Filtros de Inventario

| Tipo de Filtro | Funcionamiento |
| :--- | :--- |
| **ID / Nombre del producto** | Búsqueda reactiva en tiempo real por ID o coincidencia parcial de nombre. |
| **Categoría** | Filtrado dinámico sobre las 11 categorías cargadas desde MySQL. |
| **Estado de stock** | ![Todos](https://img.shields.io/badge/Todos-64748b?style=flat-square) ![Con Stock](https://img.shields.io/badge/Con_stock_%3E_0-22c55e?style=flat-square) ![Stock Bajo](https://img.shields.io/badge/Stock_bajo_%E2%89%A4_5-f59e0b?style=flat-square) ![Sin Stock](https://img.shields.io/badge/Sin_stock_%3D_0-ef4444?style=flat-square) |
| **Rango de precio (CLP)** | Filtrado combinable por **Precio mínimo** y **Precio máximo**. |

### 🧾 Flujo de Compra, Boleta Electrónica y Descuento de Stock

| Paso | Etapa del Checkout (`/checkout`) | Descripción |
| :---: | :--- | :--- |
| **1** | **Información de Envío** | Validación de nombre, correo, teléfono, dirección y comuna. |
| **2** | **Método de Pago** | Selección de plataforma de pago y confirmación de dirección. |
| **3** | **Boleta Electrónica** | Invoca `POST /api/v1/boletas` (`@Transactional`), emite la boleta con folio y descuenta el stock real en MySQL. |

---

## 🔗 Repositorio Backend Relacionado
* **Backend Spring Boot + Docker Compose:** [`constanzacerda/TecnoRosita-Backend`](https://github.com/constanzacerda/TecnoRosita-Backend)
