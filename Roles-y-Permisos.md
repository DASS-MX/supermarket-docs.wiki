# 🔐 Roles y Permisos

Esta sección define los diferentes **tipos de usuario** en el sistema TrazApp Supermercados, sus responsabilidades y los **permisos de acceso** que cada uno tiene sobre los módulos del sistema.

---

## 👥 Roles del Sistema

| **Rol**                         | **Descripción**                                                                 |
|----------------------------------|---------------------------------------------------------------------------------|
| **Administrador del sistema**    | Tiene acceso total a la plataforma. Gestiona usuarios, configuraciones generales, especies visibles y monitoreo general. |
| **Responsable de supermercado**  | Administra un supermercado específico. Puede registrar y gestionar tiendas, centros de distribución, proveedores y consultar reportes. |
| **Responsable de tienda**        | Gestiona pedidos asignados a su tienda. Recibe notificaciones, acepta o rechaza pedidos y genera reportes. |
| **Responsable de centro de distribución** | Recibe pedidos desde proveedores y coordina el envío a tiendas. También genera reportes logísticos. |
| **Proveedor**                    | Visualiza y gestiona pedidos desde supermercados. Accede al mercado virtual y recibe notificaciones. |
| **Comerciante**                  | Registra desembarques desde la app móvil. Sus productos se publican automáticamente en el mercado virtual. |
| **Usuario visitante**            | Puede acceder al mercado virtual de forma pública, sin autenticación. Solo lectura.

---

## 🗂️ Permisos por Rol y Módulo

| **Módulo / Funcionalidad**             | Admin | Supermercado | Tienda | Centro Dist. | Proveedor | Comerciante | Visitante |
|----------------------------------------|:-----:|:------------:|:------:|:------------:|:---------:|:-----------:|:---------:|
| Inicio de sesión                       | ✅     | ✅             | ✅     | ✅             | ✅         | ✅           | ❌         |
| Ver mercado virtual                    | ✅     | ✅             | ❌     | ❌             | ✅         | ❌           | ✅         |
| Aplicar filtros en mercado             | ✅     | ✅             | ❌     | ❌             | ✅         | ❌           | ✅         |
| Ver detalle de lote                    | ✅     | ✅             | ❌     | ❌             | ✅         | ❌           | ✅         |
| Exportar lotes                         | ✅     | ✅             | ❌     | ❌             | ✅         | ❌           | ❌         |
| Registrar desembarques                 | ❌     | ❌             | ❌     | ❌             | ❌         | ✅           | ❌         |
| Publicar lote (automático)            | ❌     | ❌             | ❌     | ❌             | ❌         | ✅           | ❌         |
| Ver pedidos recibidos                 | ❌     | ✅             | ✅     | ✅             | ✅         | ❌           | ❌         |
| Aceptar/rechazar pedidos              | ❌     | ❌             | ✅     | ✅             | ❌         | ❌           | ❌         |
| Enviar pedidos a tienda               | ❌     | ❌             | ❌     | ✅             | ❌         | ❌           | ❌         |
| Generar reportes                      | ✅     | ✅             | ✅     | ✅             | ✅         | ❌           | ❌         |
| Gestión de usuarios                   | ✅     | ❌             | ❌     | ❌             | ❌         | ❌           | ❌         |
| Gestión de especies visibles          | ✅     | ❌             | ❌     | ❌             | ❌         | ❌           | ❌         |
| Gestión de tiendas                    | ❌     | ✅             | ❌     | ❌             | ❌         | ❌           | ❌         |
| Gestión de centros de distribución    | ❌     | ✅             | ❌     | ❌             | ❌         | ❌           | ❌         |
| Gestión de proveedores                | ❌     | ✅             | ❌     | ❌             | ❌         | ❌           | ❌         |
| Notificaciones por correo electrónico | ❌     | ❌             | ✅     | ✅             | ✅         | ❌           | ❌         |
| Actualizar perfil y contraseña        | ✅     | ✅             | ✅     | ✅             | ✅         | ✅           | ❌         |

---

## 🔄 Consideraciones Técnicas

- Los roles deben estar gestionados desde backend mediante un sistema de control de acceso basado en permisos.
- Cada endpoint debe validar el token JWT e identificar el rol del usuario.
- El frontend debe renderizar dinámicamente las opciones del menú y los accesos según el rol.
- Los roles deben ser asignados y editables solo por el **Administrador del sistema**.

---

> Última actualización: 23 de marzo de 2025
