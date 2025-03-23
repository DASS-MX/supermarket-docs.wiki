# 🧱 Estructura de Módulos

Esta sección describe la arquitectura funcional del sistema TrazApp Supermercados, detallando los módulos principales que conforman la solución.

## Módulos Principales

- **Autenticación y Perfil de Usuario**
  - Inicio de sesión 
  - Recuperación de contraseña
  - Cambio de perfil
  - Notificaciones personales.

- **Mercado Virtual**
  - Visualización de lotes, filtros, exportación y detalle de producto.

- **Administrador del Sistema**
  - Gestión de usuarios, especies visibles, monitoreo general, reportes.

- **Supermercado**
  - Gestión de tiendas, centros de distribución, proveedores, reportes.

- **Tienda**
  - Aceptación de pedidos, notificaciones por correo, reportes individuales.

- **Centro de Distribución**
  - Recepción/envío de pedidos, seguimiento logístico, notificaciones.

- **Proveedor**
  - Gestión de pedidos, acceso a mercado virtual, notificaciones y reportes.

- **Comerciante (App móvil)**
  - Registro de desembarques, publicación de productos, sincronización con backend.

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