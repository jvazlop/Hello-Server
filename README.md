# Hello Server

Ejemplo mínimo de ejecución en servidor para UD1. Una única aplicación Spring Boot genera HTML y JSON y expone una comprobación de salud. No es todavía una API REST completa.

## Requisitos

- Java 25.
- Git.
- Acceso inicial a Maven Central para descargar dependencias.

## Verificación

```bash
./mvnw --version
./mvnw test
```

La suite comprueba:

- `GET /` devuelve HTML generado en servidor;
- `GET /api/hello` devuelve JSON;
- `GET /health` devuelve `{"status":"UP"}`.
- `GET /api/info` devuelve `application=hello-server` y
  `purpose=observe-server-execution` en JSON.

Línea base validada: OpenJDK 25.0.3, Spring Boot 4.0.5, Maven Wrapper 3.9.11 y 3 pruebas verdes.

## Extensión TDD completada

Entorno verificado el 3 de diciembre de 2026: OpenJDK Microsoft 25.0.4.1,
Spring Boot 4.0.5 y Maven Wrapper 3.9.11.

Comandos en PowerShell (en Linux/macOS, sustituir `.\mvnw.cmd` por `./mvnw`
y `curl.exe` por `curl`):

```powershell
.\mvnw.cmd --version
.\mvnw.cmd "-Dtest=HelloControllerTest#reportsApplicationInfo" test
.\mvnw.cmd test
.\mvnw.cmd spring-boot:run
# En otra terminal:
curl.exe --include http://localhost:8080/api/info
```

La prueba nueva se ejecutó **antes** de implementar el endpoint: compiló
y falló con `Status expected:<200> but was:<404>` (RED). Después de añadir
únicamente el método de `HelloController`, la suite devolvió
`Tests run: 4, Failures: 0, Errors: 0, Skipped: 0` y `BUILD SUCCESS` (GREEN).
Ahora el comando de la prueba aislada también pasa.

Evidencia textual breve:

- [RED](docs/evidencias/red.txt)
- [GREEN](docs/evidencias/green.txt)
- [Respuesta HTTP](docs/evidencias/http.txt)

### Recorrido de la petición

Tomcat embebido recibe `GET /api/info` y entrega la petición al
`DispatcherServlet` de Spring MVC. Este localiza el método anotado con
`@GetMapping("/api/info")` de `HelloController` y lo invoca.
El método construye un `Map<String, String>`. Como la clase está anotada con
`@RestController`, Spring trata el valor como cuerpo de respuesta, no como
nombre de una vista. El conversor JSON configurado serializa el mapa y
Tomcat envía una respuesta HTTP `200` con `Content-Type: application/json`.

El mapa no cruza la red como un objeto Java: solo existe en memoria del
servidor. Por la red viajan cabeceras y bytes que representan texto JSON,
que cualquier cliente puede interpretar sin conocer clases Java.

En comparación, `/` devuelve texto HTML con `Content-Type: text/html`;
el navegador lo representa como una página. JSON representa datos.
Con `http --headers` se conserva el estado y las cabeceras de respuesta,
pero se omite el cuerpo; con `http --body` se conserva solo el cuerpo,
sin el estado ni las cabeceras.

Los commits RED y GREEN se conservan por separado en el historial Git.
`target/` y los archivos del IDE quedan excluidos mediante `.gitignore`.

## Ejecución

```bash
./mvnw spring-boot:run
```

En otra terminal:

```bash
http --print=HBhb GET http://localhost:8080/
http --print=HBhb GET http://localhost:8080/api/hello
http --print=HBhb GET http://localhost:8080/health
```

HTTPie muestra por separado la petición (`H`, `B`), la respuesta (`h`, `b`)
y sus cabeceras y cuerpos. Empieza por leer el intercambio completo de
`/api/hello`:

```bash
http --verbose GET http://localhost:8080/api/hello
```

Localiza en la salida:

- `GET /api/hello`: método y destino de la petición;
- `Host` y `Accept`: información enviada por el cliente;
- `HTTP/1.1 200 OK`: estado de la respuesta;
- `Content-Type: application/json`: formato del cuerpo;
- `{"message":"Hola desde el servidor"}`: representación devuelta.

Después compara:

```bash
http --headers GET http://localhost:8080/
http --body GET http://localhost:8080/
http --headers GET http://localhost:8080/api/hello
http --body GET http://localhost:8080/api/hello
```

Explica qué cambia entre HTML y JSON y qué información desaparece al pedir
solo cabeceras o solo cuerpo. Como alternativa equivalente puede usarse
`curl -i`, pero la evidencia de esta guía se plantea con HTTPie.

## Qué observar

| Endpoint | Código servidor | Representación |
|---|---|---|
| `/` | Construye una cadena HTML | `text/html` |
| `/api/hello` | Construye un mapa Java | JSON mediante serialización |
| `/health` | Informa del estado mínimo del ejemplo | JSON |
| `/api/info` | Construye un mapa con la aplicación y su propósito | JSON |

`@RestController` hace que el valor devuelto forme parte de la respuesta. En `/`, `produces` declara HTML; en los mapas, Spring selecciona JSON mediante el convertidor configurado.

## La misma petición desde el navegador

Abre `http://localhost:8080/`, pulsa `F12` y selecciona **Red**. Recarga la
página y abre la petición del documento. Comprueba en **Encabezados** el método,
la URL, el estado y `Content-Type`; en **Respuesta**, compara el HTML recibido
con lo que el navegador representa. A continuación visita
`http://localhost:8080/api/hello` y observa que el cuerpo cambia a JSON.

El navegador es otro cliente HTTP: no ejecuta `HelloController`; envía la
petición y luego interpreta la respuesta. Cambiar el HTML desde las
herramientas de desarrollo solo modifica la copia local de la representación,
no el código Java del servidor.

## Fuera de alcance

- base de datos;
- formularios y validación;
- diseño REST completo;
- OpenAPI;
- autenticación y autorización;
- Actuator y observabilidad de producción.

Esos contenidos aparecen en unidades posteriores. Añadirlos aquí ocultaría el objetivo: observar el recorrido desde HTTP hasta código servidor y de vuelta a una representación.
