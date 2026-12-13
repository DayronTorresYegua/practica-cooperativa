# Error HTTP al consultar una ruta inexistente

Con el servidor en marcha, siguiendo los [pasos de arranque](traza-http.md#reproducir-la-petición),
se pidió `GET /api/no-existe` con `Accept: application/json`.

```bash
curl --disable --noproxy '*' --include -H 'Accept: application/json' http://127.0.0.1:8081/api/no-existe
```

La respuesta capturada fue la siguiente.

```http
HTTP/1.1 404
Content-Type: application/json
Transfer-Encoding: chunked
Date: Sun, 13 Dec 2026 22:06:49 GMT

{"timestamp":"2026-12-13T22:06:49.377Z","status":404,"error":"Not Found","path":"/api/no-existe"}
```

El estado `404` indica que el servidor recibió la petición y no encontró un
recurso en esa ruta. El cliente puede usar el estado HTTP para detectar el
error y el campo `path` para comprobar qué ruta se pidió. Las marcas de tiempo
corresponden a la ejecución de la captura.

## Medida de seguridad observada

El servidor devuelve un mensaje genérico, `Not Found`, con el estado, la ruta
solicitada y la hora. El cuerpo omite la traza de pila, los nombres de clases
y las rutas internas del sistema de archivos. Así, el cliente obtiene la
información necesaria para corregir la URL con una exposición limitada de
detalles internos de la aplicación.
