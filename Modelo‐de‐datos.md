# Modelo de datos

La API trabaja con una única tabla: `articulo`.

## Tabla `articulo`

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | Integer (clave primaria) | Identificador único del artículo |
| `nombre` | String | Nombre del artículo, por ejemplo "Bolígrafo azul" |
| `precio` | Float | Precio unitario en euros, sin IVA |
| `stock` | Integer | Unidades disponibles. Cero significa agotado |
| `categoria` | String | Tipo de producto: "papelería", "oficina"... |

## Datos de ejemplo

| id | nombre | precio | stock | categoria |
|----|--------|--------|-------|-----------|
| 1 | Bolígrafo azul | 0.45 | 500 | papelería |
| 2 | Cuaderno A4 cuadriculado | 2.10 | 120 | papelería |
| 3 | Grapadora metálica | 8.95 | 0 | oficina |
| 4 | Paquete 500 folios A4 | 4.80 | 60 | oficina |
| 5 | Rotulador fluorescente | 0.95 | 0 | papelería |