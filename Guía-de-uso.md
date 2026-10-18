# Guía de uso

Esta guía explica cómo consumir la API desde distintos clientes.

## Desde el navegador

Abre cualquiera de estas URLs en el navegador:

- [http://localhost:8080/api/articulos](http://localhost:8080/api/articulos) → catálogo completo
- [http://localhost:8080/api/articulos/1/basico](http://localhost:8080/api/articulos/1/basico) → datos básicos del artículo 1
- [http://localhost:8080/api/articulos/3/basico](http://localhost:8080/api/articulos/3/basico) → artículo agotado
- [http://localhost:8080/api/articulos/99/basico](http://localhost:8080/api/articulos/99/basico) → 404

## Desde la terminal con curl

```bash
# Catálogo completo
curl http://localhost:8080/api/articulos

# Datos básicos de un artículo
curl http://localhost:8080/api/articulos/1/basico

# Artículo agotado
curl http://localhost:8080/api/articulos/3/basico

# Artículo inexistente (404)
curl -i http://localhost:8080/api/articulos/99/basico
```

La opción `-i` de `curl` muestra las cabeceras, incluido el código de estado.

## Desde Postman

1. Abre Postman.
2. Crea una nueva petición **GET**.
3. Introduce la URL: `http://localhost:8080/api/articulos`.
4. Pulsa **Send**.
5. Verás el JSON de respuesta y el código de estado.

## Errores frecuentes

| Error | Causa | Solución |
| :--- | :--- | :--- |
| `Connection refused` | La API no está arrancada | Ejecuta `./mvnw spring-boot:run` |
| `404 Not Found` | El artículo no existe | Prueba con un ID que exista (1-5) |
| `500 Internal Server Error` | Error en el servidor | Revisa los logs de la aplicación |