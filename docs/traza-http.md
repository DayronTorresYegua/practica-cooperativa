# Traza HTTP de `GET /api/info`

El cliente fue `curl` y el servidor fue Hello Server, ejecutado con Spring Boot
en `127.0.0.1:8081`. La captura corresponde a una petición HTTP/1.1.

## Petición del cliente

```http
GET /api/info HTTP/1.1
Host: 127.0.0.1:8081
User-Agent: curl/8.5.0
Accept: application/json

```

- `GET` solicita la información que ofrece la ruta `/api/info`.
- `Host` indica el destino. `User-Agent` identifica al cliente y `Accept`
  indica que espera una representación JSON.
- La línea en blanco termina las cabeceras. Esta petición se envió sin cuerpo.

## Respuesta del servidor

```http
HTTP/1.1 200
Content-Type: application/json
Content-Length: 67
Date: Sun, 13 Dec 2026 21:40:39 GMT

{"application":"hello-server","purpose":"observe-server-execution"}
```

- El estado `200` indica que el servidor atendió la petición.
- `Content-Type` identifica el formato del cuerpo. `Content-Length` indica
  sus 67 bytes y `Date` registra la fecha de la respuesta en GMT.
- Tras la línea en blanco, el cuerpo JSON contiene el nombre de la aplicación
  y su propósito.

## Reproducir la petición

Arranca el servidor desde la raíz del proyecto y deja abierta esa terminal.

```bash
./mvnw spring-boot:run -Dspring-boot.run.arguments="--server.address=127.0.0.1 --server.port=8081"
```

En otra terminal, ejecuta el comando con el que se capturó el intercambio.
`--verbose` muestra las cabeceras enviadas con `>` y las recibidas con `<`.

```bash
curl --disable --noproxy '*' --verbose +  -H 'Accept: application/json' +  http://127.0.0.1:8081/api/info
```

En Postman, crea una petición `GET` a
`http://127.0.0.1:8081/api/info`, añade la cabecera
`Accept: application/json` y envíala con **Send**. Comprueba el estado
`200`, la cabecera `Content-Type` y los dos campos del cuerpo. La cabecera
`Date` se actualiza en cada respuesta.
