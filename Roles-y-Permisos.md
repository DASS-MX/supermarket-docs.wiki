# 🔐 Roles y Permisos

Esta sección define los diferentes **tipos de usuario** en el sistema TrazApp Supermercados, sus responsabilidades y los **permisos de acceso** que cada uno tiene sobre los módulos del sistema.

---

## 👥 Roles del Sistema

| **Rol**                         | **Descripción**                                                                 |
|----------------------------------|---------------------------------------------------------------------------------|
| **Administrador del sistema**    | Acceso total a todos los catálogos, usuarios y configuraciones. Gestiona permisos, especies visibles y monitorea el sistema. |
| **Responsable de supermercado**  | Administra supermercados, tiendas, centros de distribución y proveedores. Puede consultar el mercado virtual y generar reportes. |
| **Responsable de tienda**        | Gestiona pedidos recibidos, acepta/rechaza órdenes y genera reportes.           |
| **Responsable de centro de distribución** | Coordina recepción de pedidos de proveedores y envío a tiendas.                |
| **Proveedor**                    | Visualiza y gestiona pedidos, accede al mercado virtual y recibe notificaciones. |
| **Comerciante**                  | Publica productos mediante la app móvil. Registra desembarques que alimentan el mercado virtual. |
| **Usuario visitante**            | Accede públicamente al mercado virtual en modo de solo lectura. *(no autenticado)* |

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

## 🧾 Política de Registro de Usuarios

| **Tipo de usuario**             | ¿Puede registrarse directamente? | ¿Quién lo registra?                            |
|----------------------------------|:-------------------------------:|------------------------------------------------|
| **Responsable de supermercado**  | ✅ Sí                           | El usuario se registra desde el formulario público |
| **Proveedor**                    | ✅ Sí                           | El usuario se registra desde el formulario público |
| **Responsable de tienda**        | ❌ No                           | Lo registra el Responsable de supermercado      |
| **Centro de distribución**       | ❌ No                           | Lo registra el Responsable de supermercado      |
| **Administrador del sistema**    | ❌ No                           | Se crea de forma interna (único acceso total)   |
| **Comerciante (App móvil)**      | ❌ No                           | Ya está registrado en TrazApp                   |
| **Visitante**                    | ❌ No aplica                   | No requiere registro (acceso público)           |

---

## 🔄 Consideraciones Técnicas

- El formulario de **registro público** estará disponible para los roles: **Supermercado** y **Proveedor**.
- Los roles de **Tienda** y **Centro de distribución** deben ser creados por un supermercado desde su panel de administración.
- Cada usuario registrado será redirigido a su vista según el rol asignado.
- Todos los accesos están protegidos mediante autenticación y control de permisos por backend.

---

> Última actualización: 23 de marzo de 2025
