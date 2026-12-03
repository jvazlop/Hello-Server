# Hello Server

En esta práctica añado una nueva ruta, `/api/info`, a un proyecto de Spring Boot.
Primero escribo la prueba y compruebo que falla (RED). Después añado el código
necesario para que pase (GREEN).

## Versiones utilizadas

- Java 25.0.4.1.
- Maven 3.9.11, incluido mediante Maven Wrapper.
- Spring Boot 4.0.5.

Hace falta tener Java y Git instalados y conexión a internet para descargar
las dependencias la primera vez.

## Comprobar el proyecto

Compruebo las versiones y ejecuto las pruebas:

```
.\mvnw.cmd --version
.\mvnw.cmd test
```

Al empezar, las tres pruebas originales pasaban.

## RED: escribo la prueba

Añado una prueba para comprobar que `/api/info` responde con un código 200
y un JSON con estos datos:

```json
{
  "application": "hello-server",
  "purpose": "observe-server-execution"
}
```

Ejecuto solo la prueba nueva:

```
.\mvnw.cmd "-Dtest=HelloControllerTest#reportsApplicationInfo" test
```

Como todavía no había añadido la ruta, la prueba falló con un 404:

```text
Status expected:<200> but was:<404>
Tests run: 1, Failures: 1, Errors: 0, Skipped: 0
BUILD FAILURE
```

El fallo era el esperado: la ruta no existía, pero el código compilaba.

## GREEN: añado la ruta

Añado el método en `HelloController` para devolver los dos datos pedidos,
sin añadir dependencias ni clases nuevas.

Vuelvo a ejecutar todas las pruebas:

```
.\mvnw.cmd test
```

Ahora pasan las cuatro:

```text
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

## Arrancar y probar

Arranco la aplicación:

```
.\mvnw.cmd spring-boot:run
```

En otra terminal, consulto la nueva ruta:

```
curl.exe --include http://localhost:8080/api/info
```

La respuesta que obtuve fue:

```text
HTTP/1.1 200
Content-Type: application/json
Content-Length: 67
Date: Thu, 03 Dec 2026 16:35:35 GMT

{"application":"hello-server","purpose":"observe-server-execution"}
```

También puedo abrir estas direcciones en el navegador:

| Dirección | Qué devuelve |
|---|---|
| `http://localhost:8080/` | Una página HTML con un saludo |
| `http://localhost:8080/api/hello` | Un saludo en JSON |
| `http://localhost:8080/health` | El estado `UP` |
| `http://localhost:8080/api/info` | El nombre y el propósito de la aplicación |

## Cómo llega la respuesta

Tomcat, el servidor que incluye la aplicación, recibe la petición.
Spring busca el método de `HelloController` que corresponde a `/api/info`
y lo ejecuta.

Ese método crea un mapa Java con el nombre y el propósito de la aplicación.
El conversor JSON de Spring transforma ese mapa en texto JSON y el servidor
lo envía al cliente junto con el código 200.

El mapa Java se queda en la memoria del servidor. Por la red se envía su
contenido en JSON, no el objeto Java.

HTML sirve para mostrar una página y JSON para compartir datos.
Las cabeceras indican información como el tipo de contenido; el cuerpo
contiene el HTML o el JSON. Al mostrar solo las cabeceras no veo el cuerpo,
y al mostrar solo el cuerpo no veo el código de respuesta ni las cabeceras.

## Evidencias y entrega

- [Salida RED](docs/evidencias/red.txt).
- [Salida GREEN](docs/evidencias/green.txt).
- [Respuesta HTTP](docs/evidencias/http.txt).

