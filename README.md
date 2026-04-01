# StockAlert - Sistema de Gestión de Inventario con Alertas de Vencimiento

Aplicación web para controlar inventarios con fecha de vencimiento y alertas de stock crítico, orientada a pequeños comercios, tiendas de mascotas y almacenes.

---

## Tabla de Contenidos

- [Descripción General](#descripción-general)
- [Arquitectura del Proyecto](#arquitectura-del-proyecto)
- [Estructura de Archivos](#estructura-de-archivos)
- [Tecnologías](#tecnologías)
- [Base de Datos](#base-de-datos)
- [API REST](#api-rest)
- [Funcionalidades](#funcionalidades)
- [Clasificación de Estados](#clasificación-de-estados)
- [Frontend](#frontend)
- [Backend](#backend)
- [Estado Actual del Proyecto](#estado-actual-del-proyecto)
- [Problemas Conocidos](#problemas-conocidos)
- [Ramas de Git](#ramas-de-git)
- [Instalación y Ejecución](#instalación-y-ejecución)
- [Contribuidores](#contribuidores)

---

## Descripción General

**StockAlert** es un MVP funcional que permite registrar productos perecederos, visualizar el inventario completo, identificar productos en estado crítico y generar alertas visuales de vencimiento. El sistema clasifica automáticamente los productos según su fecha de vencimiento y notifica al usuario cuando hay productos vencidos o próximos a vencer.

---

## Arquitectura del Proyecto

El proyecto tiene una arquitectura **cliente-servidor** con dos implementaciones de backend coexistiendo:

```
┌─────────────────────────────────────────────────┐
│                   FRONTEND                       │
│  HTML + CSS + JavaScript (Vanilla)               │
│  ┌─────────────┐  ┌──────────┐  ┌─────────────┐ │
│  │  index.php  │  │index.html│  │ protocolo.php│ │
│  │ (principal) │  │(backup)  │  │ (documentación)│ │
│  └──────┬──────┘  └──────────┘  └─────────────┘ │
│         │                                        │
│         ▼                                        │
│  js/app.js ──── Fetch API ────┐                  │
└───────────────────────────────┼──────────────────┘
                                │
                    ┌───────────┴───────────┐
                    │       BACKEND          │
                    │                        │
                    │  ┌──────────────────┐  │
                    │  │   api.php (PHP)  │  │ ← Activo/Principal
                    │  │   MySQL + PDO    │  │
                    │  └──────────────────┘  │
                    │                        │
                    │  ┌──────────────────┐  │
                    │  │ server.js (Node) │  │ ← No utilizado activamente
                    │  │ Express + Memory │  │
                    │  └──────────────────┘  │
                    └───────────┬────────────┘
                                │
                    ┌───────────┴────────────┐
                    │      DATABASE           │
                    │   MySQL (alerta-inventario)
                    └────────────────────────┘
```

---

## Estructura de Archivos

```
inventario-alertas/
├── backend/
│   ├── api.php                      # API REST principal (PHP + PDO + MySQL)
│   ├── server.js                    # Servidor Express alternativo (no activo)
│   ├── controllers/
│   │   └── productController.js     # Controlador Node.js (memoria en RAM)
│   └── routes/
│       └── productRoutes.js         # Rutas Express
├── database/
│   └── database.sql                 # Schema SQL (desactualizado, ver notas)
├── frontend/
│   ├── index.php                    # Vista principal activa (completa)
│   ├── index.html                   # Vista alternativa simplificada
│   ├── protocolo.php                # Documentación del proyecto
│   ├── css/
│   │   └── style.css                # Estilos completos (535 líneas)
│   └── js/
│       └── app.js                   # Lógica del frontend (198 líneas)
└── .git/
```

---

## Tecnologías

| Capa | Tecnología | Estado |
|------|-----------|--------|
| **Frontend** | HTML5, CSS3, JavaScript (Vanilla ES6+) | Activo |
| **Backend principal** | PHP 7.4+ con PDO | Activo |
| **Backend alternativo** | Node.js + Express | No utilizado |
| **Base de datos** | MySQL / MariaDB (vía XAMPP) | Activo |
| **Servidor local** | Apache (XAMPP) | Requerido |

### CSS
- Variables CSS custom properties con soporte para tema claro/oscuro
- Diseño responsive con CSS Grid y Flexbox
- Animaciones de entrada para filas de tabla
- Glassmorphism en paneles (backdrop-filter)
- Dashboard cards con gráficos de barras

### JavaScript
- Fetch API para comunicación con backend
- async/await para operaciones asíncronas
- Clasificación automática de estados en el cliente
- Sistema de alertas modales

---

## Base de Datos

### Configuración de Conexión (`backend/api.php`)

| Parámetro | Valor |
|-----------|-------|
| Host | `127.0.0.1` |
| Base de datos | `alerta-inventario` |
| Usuario | `root` |
| Contraseña | *(vacía)* |
| Charset | `utf8mb4` |

### Tabla `productos` (creada automáticamente por `api.php`)

| Columna | Tipo | Restricciones |
|---------|------|---------------|
| `id` | INT | AUTO_INCREMENT, PRIMARY KEY |
| `nombre` | VARCHAR(255) | NOT NULL |
| `sku` | VARCHAR(80) | NOT NULL, UNIQUE |
| `cantidad` | INT | NOT NULL |
| `fecha_vencimiento` | DATE | NOT NULL |
| `categoria` | VARCHAR(120) | DEFAULT 'General' |
| `created_at` | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP |

> **Nota:** El archivo `database/database.sql` contiene un schema desactualizado con sintaxis SQLite (`AUTOINCREMENT`) que no coincide con la tabla real creada por `api.php`.

---

## API REST

Endpoint base: `backend/api.php?resource=productos`

| Método | Endpoint | Descripción | Body |
|--------|----------|-------------|------|
| `GET` | `?resource=productos` | Listar todos los productos ordenados por fecha de vencimiento | - |
| `POST` | `?resource=productos` | Crear nuevo producto | `{ nombre, cantidad, vencimiento, categoria?, sku? }` |
| `DELETE` | `?resource=productos&id={id}` | Eliminar producto por ID | - |

### Respuestas

- **200** - Operación exitosa (GET, DELETE)
- **201** - Producto creado (POST)
- **400** - Campos obligatorios faltantes o SKU duplicado
- **404** - Producto no encontrado o recurso inválido
- **405** - Método HTTP no soportado
- **500** - Error de conexión a base de datos

### CORS

La API permite solicitudes de cualquier origen (`Access-Control-Allow-Origin: *`) y soporta preflight `OPTIONS`.

---

## Funcionalidades

### Implementadas

1. **Registro de productos** - Formulario con nombre, cantidad, fecha de vencimiento y stock mínimo crítico
2. **Visualización de inventario** - Tabla con todos los productos y sus estados
3. **Clasificación automática** - Los productos se clasifican según días restantes para vencer
4. **Filtrado por estado** - Tabs para ver Todos, Vigentes, Por vencer, Vencidos
5. **Búsqueda por nombre** - Input de búsqueda en tiempo real
6. **Dashboard de métricas** - Cards con conteos: Total, Vigentes, Por vencer, Vencidos, Críticos
7. **Gráfico de barras** - Visualización proporcional de estados
8. **Alertas modales** - Notificaciones automáticas de productos vencidos o próximos a vencer
9. **Eliminación de productos** - Con confirmación del usuario
10. **Días restantes** - Indicador visual de días para vencimiento en cada fila
11. **Animaciones** - Transiciones suaves en filas al renderizar

### No Implementadas

- Edición de productos existentes
- Autenticación/autorización de usuarios
- Exportación de datos (CSV, PDF)
- Categorización avanzada
- Historial de movimientos
- Notificaciones por email
- Tema oscuro (CSS preparado pero sin toggle funcional)

---

## Clasificación de Estados

El sistema clasifica los productos en 3 categorías según la fecha de vencimiento:

| Estado | Condición | Color |
|--------|-----------|-------|
| **Vigente** | Vence en más de 7 días | Verde |
| **Por vencer** | Vence en 7 días o menos | Amarillo |
| **Vencido** | Fecha de vencimiento pasada | Rojo |

### Estado Crítico

Un producto se considera **crítico** cuando:
- Su estado es `por_vencer` o `vencido` **Y**
- Su cantidad es menor o igual al stock mínimo crítico (default: 5)

---

## Frontend

### `index.php` (vista principal)

- Topbar con branding "StockAlert"
- Formulario de registro de productos (grid de 2 columnas)
- Barra de búsqueda en tiempo real
- Tabs de filtrado por estado
- Dashboard cards con 5 métricas
- Gráfico de barras proporcional
- Tabla de productos con columnas: Nombre, Cantidad, Fecha (+ días), Estado, Acciones
- Alertas modales para notificaciones de vencimiento
- Footer informativo

### `index.html` (vista simplificada)

Versión anterior con funcionalidad reducida:
- Sin barra de búsqueda
- Sin dashboard cards
- Sin gráfico de barras
- Filtro por `<select>` en lugar de tabs
- Sin alertas modales de página

### `js/app.js`

Módulo principal con:
- Comunicación con API PHP vía `fetch`
- Lógica de clasificación de estados (`getStatus`)
- Detección de productos críticos (`isCritical`)
- Renderizado dinámico de tabla y estadísticas
- Sistema de alertas (`showMessage`, `showPageAlert`, `checkExpiryAlerts`)
- Manejo de formulario y eliminación

### `css/style.css`

- 535 líneas de estilos
- Variables CSS para tema claro y oscuro
- Diseño glassmorphism con fondos semi-transparentes
- Layout responsive (breakpoint a 900px)
- Animaciones de entrada para filas
- Pills de estado con colores semánticos
- Estilos para alertas modales con transiciones

---

## Backend

### `api.php` (activo)

- API REST completa con PHP vanilla y PDO
- Auto-creación de tabla si no existe
- Manejo de CORS
- Validación de campos obligatorios
- Generación automática de SKU si no se proporciona
- Respuestas JSON con códigos HTTP apropiados

### `server.js` (no activo)

- Servidor Express en puerto 3000
- Sirve archivos estáticos del frontend
- Rutas `/products` conectadas a controlador en memoria
- **No tiene conexión a base de datos** - los datos se pierden al reiniciar

### `productController.js`

- CRUD en memoria (array de JavaScript)
- Sin persistencia
- IDs generados con `Date.now()`

---

## Estado Actual del Proyecto

### Resumen

El proyecto se encuentra en fase **MVP funcional**. La versión activa utiliza **PHP + MySQL** como stack principal. La implementación en Node.js/Express existe pero fue marcada como no utilizada según los commits recientes.

### Métricas del Código

| Archivo | Líneas | Complejidad |
|---------|--------|-------------|
| `frontend/css/style.css` | 535 | Media |
| `frontend/js/app.js` | 198 | Media |
| `frontend/index.php` | 114 | Baja |
| `backend/api.php` | 107 | Media |
| `frontend/index.html` | 72 | Baja |
| `backend/server.js` | 23 | Baja |
| `backend/controllers/productController.js` | 44 | Baja |
| `backend/routes/productRoutes.js` | 14 | Baja |
| `database/database.sql` | 7 | Baja |
| `frontend/protocolo.php` | 45 | Baja |

### Historial de Commits

| Commit | Mensaje |
|--------|---------|
| `4b19a33` | se eliminan referencias a SQLite |
| `571e574` | se eliminan referencias de node, ya que no se están utilizando |
| `a0a1149` | cambio index |
| `fa5d7ab` | cambiar referencias que quedaron con nombre antiguo |
| `f1806c3` | modal |
| `bb1c324` | Merge branch 'Feature/VSagredo/2026-03-27-barra-de-busqueda' |
| `63690d7` | se agrego barra de busqueda |
| `41503ed` | se añadio la bd y se pobló |
| `96d87a5` | cambio en botones inventario |
| `923c1dc` | bd inventario.sqlite |
| `deb9774` | tercera actualizacion |
| `969c11e` | segunda actualizacion, se añadio el brief |
| `49f58e2` | primera actualizacion |
| `d3efde7` | Primer commit sistema inventario |

**Total: 14 commits** en la rama `main`.

---

## Problemas Conocidos

### Críticos

1. **Schema desactualizado en `database.sql`** - Usa sintaxis SQLite (`AUTOINCREMENT`) y define la tabla `products` en lugar de `productos`. No coincide con el schema real creado por `api.php`.
2. **Credenciales hardcodeadas** - Las credenciales de la base de datos están escritas directamente en `api.php` sin archivo de configuración externo.
3. **Sin archivo `.gitignore`** - Archivos de sistema, logs o configuraciones locales podrían ser commiteados accidentalmente.
4. **Sin `package.json`** - El backend Node.js no tiene archivo de dependencias, imposibilitando `npm install`.

### Advertencias

5. **Código CSS huérfano** - Líneas 98-106 de `style.css` contienen reglas duplicadas/huérfanas sin selector válido (`.topbar .brand` y `.topbar p` duplicados).
6. **Dos versiones del frontend** - `index.php` y `index.html` coexisten con funcionalidades diferentes, lo que puede causar confusión.
7. **Backend Node.js abandonado** - Los archivos `server.js`, `productController.js` y `productRoutes.js` permanecen en el repositorio pero no se usan.
8. **Sin validación en el cliente para `stockCritico`** - El valor se lee del DOM pero no se envía al backend.
9. **CORS excesivamente permisivo** - `Access-Control-Allow-Origin: *` en producción es un riesgo de seguridad.
10. **Sin sanitización de `stockCritico`** en el frontend - Se usa directamente del input sin validación adicional.

### Mejoras sugeridas

11. Agregar archivo `.env` para credenciales de base de datos
12. Unificar `index.php` como única entrada y eliminar `index.html`
13. Actualizar `database.sql` con el schema correcto de MySQL
14. Agregar funcionalidad de edición de productos (PUT/PATCH)
15. Implementar autenticación básica
16. Agregar paginación para inventarios grandes
17. Activar el toggle de tema oscuro (CSS ya preparado)

---

## Ramas de Git

### Rama principal

- **`main`** - Rama activa, up-to-date con `origin/main`

### Ramas remotas (origin)

| Rama | Autor | Descripción |
|------|-------|-------------|
| `origin/main` | - | Rama principal remota |
| `origin/primera-acrualizacion` | - | Primera actualización (typo en nombre) |
| `origin/Feature/Calvarez/2026-03-27-cambio_nombre` | Calvarez | Cambio de nombre del proyecto |
| `origin/Feature/Calvarez/2026-03-27-refactorizacion-elementos-sin-uso` | Calvarez | Limpieza de elementos sin uso |
| `origin/Feature/VSagredo/2026-03-27-alerta` | VSagredo | Sistema de alertas |
| `origin/Feature/VSagredo/2026-03-27-backend` | VSagredo | Implementación del backend |
| `origin/Feature/VSagredo/2026-03-27-barra-de-busqueda` | VSagredo | Barra de búsqueda (mergeada a main) |
| `origin/Feature/VSagredo/2026-03-27-segunda-actualizacion` | VSagredo | Segunda actualización |

---

## Instalación y Ejecución

### Requisitos

- XAMPP (Apache + MySQL) o equivalente
- PHP 7.4+ con extensión PDO MySQL
- Navegador web moderno

### Pasos

1. **Clonar el repositorio** en el directorio `htdocs` de XAMPP:
   ```bash
   cd /opt/lampp/htdocs
   git clone <repo-url> inventario-alertas
   ```

2. **Iniciar servicios** de Apache y MySQL desde el panel de XAMPP.

3. **La base de datos se crea automáticamente** al realizar la primera petición a la API. La tabla `productos` se genera con `CREATE TABLE IF NOT EXISTS`.

4. **Acceder a la aplicación**:
   ```
   http://localhost/inventario-alertas/frontend/index.php
   ```

5. **Verificar la API**:
   ```
   http://localhost/inventario-alertas/backend/api.php?resource=productos
   ```

---

## Contribuidores

| Contribuidor | Ramas asociadas |
|-------------|-----------------|
| **Calvarez** | `cambio_nombre`, `refactorizacion-elementos-sin-uso` |
| **VSagredo** | `alerta`, `backend`, `barra-de-busqueda`, `segunda-actualizacion` |

---

## Licencia

Sin licencia definida.

---

*Última actualización del documento: Abril 2026*
