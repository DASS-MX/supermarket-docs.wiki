# 📅 Plan de Implementación (8 semanas)

Este plan contempla un enfoque ágil, con entregas funcionales semanales.

---

## 🧭 Fases del Proyecto

| Fase                     | Actividades principales                                                                     | Responsable     |
|--------------------------|----------------------------------------------------------------------------------------------|-----------------|
| **1. Setup técnico**            | Configuración de stack, base de datos, contenedores, control de versiones                     | Equipo técnico  |
| **2. Desarrollo modular**      | Implementación progresiva de funcionalidades por rol y módulo                                | Equipo técnico  |
| **3. Validación funcional**   | Pruebas funcionales por Victor, pruebas de aceptación por WWF                                | Victor / WWF    |
| **4. Ajustes y cierre**        | Corrección de errores, pruebas finales, documentación y despliegue productivo                 | Victor / WWF    |



## 📆 Calendario por Sprint (1 semana cada uno)

| Sprint | Objetivo principal                                       | Entregables clave                                                                               |
|--------|-----------------------------------------------------------|------------------------------------------------------------------------------------------------|
| 1      | Setup técnico e infraestructura inicial                   | Repositorios operativos, entorno Docker (React + Flask + MySQL), ruta de prueba en frontend y backend |
| 2      | Autenticación y acceso básico                             | Login, recuperación de contraseña, gestión de roles, estructura de menús según tipo de usuario |
| 3      | App móvil y registro de desembarques por comerciante      | Formulario de desembarque, autenticación, envío al backend, publicación para mercado virtual  |
| 4      | Mercado Virtual - vista pública y conexión con TrazApp    | Filtros, listado de lotes, detalle de lote, exportación, consumo de API TrazApp               |
| 5      | Vista del Administrador del sistema                       | Acceso completo a catálogos: usuarios, supermercados, tiendas, centros, proveedores, especies |
| 6      | Vistas del Responsable de supermercado                    | Gestión de tiendas, centros, proveedores y acceso al mercado virtual                          |
| 7      | Vistas para tienda, centro de distribución y proveedor    | Visualización de pedidos, aceptación/envío, reportes, notificaciones                          |
| 8      | Reportes, pruebas finales y despliegue                    | Generación de reportes por rol, validación por WWF, documentación final y publicación         |

---

## 📋 Detalle por tipo de usuario (semana objetivo)

| Tipo de usuario               | Funcionalidades clave                                | Sprint objetivo |
|-------------------------------|------------------------------------------------------|-----------------|
| **Comerciante (App móvil)**   | Registro de desembarques, publicación automática     | 3               |
| **Visitante**                 | Consulta pública del mercado virtual                 | 4               |
| **Administrador del sistema** | Vista global de todos los catálogos, usuarios, especies | 5               |
| **Responsable de supermercado** | Gestión de entidades propias y acceso a mercado     | 6               |
| **Responsable de tienda**     | Visualización y aceptación de pedidos, reportes      | 7               |
| **Centro de distribución**    | Recepción y envío de pedidos, reportes logísticos     | 7               |
| **Proveedor**                 | Visualización y gestión de pedidos, mercado virtual   | 7               |

---

## ✅ Criterios de Avance

- Cada módulo debe estar funcional, probado y conectado al backend.
- Las funcionalidades estarán validadas por Victor antes de pasar a pruebas de aceptación.
- José Álvarez (WWF) dará el visto bueno por cada entrega funcional semanal.

---

## 📦 Entregables Finales

- Plataforma funcional en entorno web
- App móvil actualizada con flujo de comerciante
- Documentación técnica (APIs, base de datos, estructura de módulos)
- Reportes - Entregables
- Validación final por WWF

---

> Última actualización: 23 de marzo de 2025
