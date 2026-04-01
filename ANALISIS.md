# Análisis Rápido del Proyecto: inventario-alertas

## Resumen General

**StockAlert** — Sistema web de gestión de inventario con alertas de vencimiento, orientado a pequeños comercios y tiendas de mascotas. MVP funcional.

## Estructura del Proyecto

```
inventario-alertas/
├── backend/
│   ├── server.js              # Servidor Express (puerto 3000)
│   ├── api.php                # API REST en PHP + PDO/MySQL
│   ├── controllers/
│   │   └── productController.js  # Controlador en memoria (sin DB)
│   └── routes/
│       └── productRoutes.js   # Rutas Express
├── frontend/
│   ├── index.html             # Versión estática (simplificada)
│   ├── index.php              # Versión principal (con tabs, dashboard, gráfico)
│   ├── protocolo.php          # Documento de protocolo del proyecto
│   ├── css/style.css          # Estilos (tema oscuro, glassmorphism)
│   └── js/app.js              # Lógica frontend completa
└── database/
    └── database.sql           # Schema (incompleto/inconsistente)
```

## Stack Tecnológico

| Capa | Tecnología |
|------|-----------|
| Backend primario | PHP + PDO + MySQL (XAMPP) |
| Backend secundario | Node.js + Express (en memoria, sin DB) |
| Frontend | HTML + CSS + JS vanilla |
| Base de datos | MySQL (auto-crea tabla en api.php) |

## Funcionalidades Implementadas

- **CRUD de productos**: Crear, leer, eliminar (sin update)
- **Clasificación automática por vencimiento**: Vigente / Por vencer (≤7 días) / Vencido
- **Alertas visuales**: Popup modal para productos vencidos o por vencer
- **Dashboard**: Cards con contadores + gráfico de barras
- **Filtrado**: Tabs por estado + búsqueda por nombre
- **Stock crítico**: Detección de productos con bajo stock + próximos a vencer
- **Tema oscuro**: Variables CSS con soporte dark mode (definido pero no activado en UI)

## API Endpoints (PHP)

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `backend/api.php?resource=productos` | Listar productos ordenados por vencimiento |
| POST | `backend/api.php?resource=productos` | Crear producto |
| DELETE | `backend/api.php?resource=productos&id={id}` | Eliminar producto |

## Problemas Detectados

### Críticos
1. **Duplicidad de backends**: Existen dos backends (PHP y Node.js) que hacen lo mismo. El de Node usa memoria (sin persistencia), el de PHP usa MySQL.
2. **database.sql inconsistente**: Usa sintaxis SQLite (`AUTOINCREMENT`, `TEXT`) pero el proyecto usa MySQL. Además la tabla se llama `products` pero en `api.php` se usa `productos`.
3. **Sin campo `sku` en el formulario**: La API lo genera con `uniqid()` pero el frontend no lo envía ni lo muestra.
4. **Sin campo `categoria` en el formulario**: La API lo soporta pero el frontend nunca lo envía.

### Mayores
5. **CSS duplicado**: Líneas 92-106 del CSS tienen reglas duplicadas huérfanas (`.topbar .brand` y `.topbar p` aparecen dos veces, la segunda sin selector).
6. **`index.html` desactualizado**: Usa cards en grid y `<select>` para filtros, mientras `index.php` usa tabla con tabs. Son dos UIs diferentes.
7. **Sin validación de fecha mínima**: Se puede ingresar una fecha de vencimiento pasada.
8. **Sin endpoint de UPDATE**: No se puede editar un producto existente.

### Menores
9. **Tema dark no activable**: Las variables CSS existen pero no hay botón/toggle en la UI para cambiar.
10. **`stockCritico` no se envía al backend**: Se usa solo en el frontend para clasificación visual.
11. **Sin paginación**: Todos los productos se cargan de una vez.
12. **Sin autenticación**: Cualquiera puede acceder y modificar datos.

## Ramas Git

- `main` — rama principal
- `Feature/Calvarez/2026-03-27-cambio_nombre`
- `Feature/Calvarez/2026-03-27-refactorizacion-elementos-sin-uso`
- `Feature/VSagredo/2026-03-27-barra-de-busqueda`
- `Feature/VSagredo/2026-03-27-backend`
- `Feature/VSagredo/2026-03-27-segunda-actualizacion`
- `Feature/VSagredo/2026-03-27-alerta`
- `primera-acrualizacion`

## Veredicto

Proyecto MVP funcional con buena UI (glassmorphism, animaciones, dashboard) pero con problemas de arquitectura por la duplicidad de backends y un schema de DB inconsistente. El frontend (`index.php`) está bien estructurado con filtrado, alertas y visualización completa. Requiere limpieza y unificación antes de producción.
