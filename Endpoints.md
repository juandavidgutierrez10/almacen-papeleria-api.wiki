# Endpoints

## GET /api/articulos

Devuelve un array JSON con todos los artículos y todos sus campos.

**Petición:**

```http
GET http://localhost:8080/api/articulos
```

**Respuesta (200 OK):**

```json
[
  {
    "id": 1,
    "nombre": "Bolígrafo azul",
    "precio": 0.45,
    "stock": 500,
    "categoria": "papelería"
  },
  {
    "id": 2,
    "nombre": "Cuaderno A4 cuadriculado",
    "precio": 2.10,
    "stock": 120,
    "categoria": "papelería"
  },
  {
    "id": 3,
    "nombre": "Grapadora metálica",
    "precio": 8.95,
    "stock": 0,
    "categoria": "oficina"
  }
]
```

---

## GET /api/articulos/{id}/basico

Devuelve los datos básicos de un artículo. Si el stock es 0, añade el campo `"mensaje": "Agotado"`. Si el artículo no existe, devuelve un error `404 Not Found`.

**Petición:**

```http
GET http://localhost:8080/api/articulos/1/basico
```

**Respuesta (200 OK, artículo con stock):**

```json
{
  "id": 1,
  "nombre": "Bolígrafo azul",
  "stock": 500
}
```

**Respuesta (200 OK, artículo agotado):**

```json
{
  "id": 3,
  "nombre": "Grapadora metálica",
  "stock": 0,
  "mensaje": "Agotado"
}
```

**Respuesta (404 Not Found):**

```http
GET http://localhost:8080/api/articulos/99/basico
```

```text
404 Not Found
```

---

## Códigos de estado

| Código | Significado |
|--------|-------------|
| 200 | OK: la petición se ha procesado correctamente. |
| 404 | Not Found: el artículo solicitado no existe. |