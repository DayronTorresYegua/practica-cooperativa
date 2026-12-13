# TDD de `GET /api/info`

La prueba `HelloControllerTest#servesApplicationInfo` comprueba el estado
`200 OK`, el tipo de contenido JSON y los campos `application` y `purpose`.

## Rojo

Se ejecutó la prueba antes de añadir la ruta.

```bash
./mvnw -Dtest=HelloControllerTest#servesApplicationInfo test
```

```text
Status expected:<200> but was:<404>
Tests run: 1, Failures: 1, Errors: 0, Skipped: 0
BUILD FAILURE
```

La prueba llegó a ejecutar la petición y recibió `404` porque la ruta aún
no estaba registrada.

## Verde

Se añadió el método `info()` al controlador. Devuelve `hello-server` en
`application` y `observe-server-execution` en `purpose`.

```bash
./mvnw test
```

```text
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

## Revisión

Se declaró `application/json` en la anotación de la ruta para que el formato
de respuesta quedara explícito. El estado y los campos del caso probado se
mantuvieron al volver a ejecutar la suite desde una compilación limpia.

```bash
./mvnw clean test
```

```text
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```
