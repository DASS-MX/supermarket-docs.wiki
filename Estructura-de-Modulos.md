# 🧱 Estructura de Módulos

Esta sección describe la arquitectura funcional del sistema TrazApp Supermercados, detallando los módulos principales que conforman la solución.

## Módulos Principales

- **Autenticación y Perfil de Usuario**
  - Inicio de sesión 
  - Recuperación de contraseña
  - Cambio de perfil
  - Notificaciones personales.

- **Mercado Virtual**
  - Visualización de lotes
  - Filtros
  - Exportación y detalle de producto.

- **Administrador del Sistema**
  - Gestión de usuarios
  - Gestión de catálogos
  - Monitoreo general
  - Reportes

- **Supermercado**
  - Gestión de tiendas
  - Gestión de centros de distribución
  - Gestión de proveedores
  - Reportes

- **Tienda**
  - Aceptación de pedidos
  - Notificaciones por correo
  - Reportes

- **Centro de Distribución**
  - Recepción/envío de pedidos
  - Seguimiento logístico
  - Reportes
  - Notificaciones por correo

- **Proveedor**
  - Gestión de pedidos
  - Acceso a mercado virtual
  - Notificaciones por correo
  - Reportes.

- **Comerciante (App móvil)**
  - Registro de desembarques
  - Publicación de productos en mercado virtual (envío a del producto a Mercados)
  - Sincronización con backend.

## Diagrama Jerárquico

```text
📦 TrazApp Supermercados
├── Autenticación y Perfil
├── Mercado Virtual
├── Administrador
├── Supermercado
├── Tienda
├── Centro de Distribución
├── Proveedor
└── Comerciante (App móvil)