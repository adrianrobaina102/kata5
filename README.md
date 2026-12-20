# Kata 5 — Balanceo de carga dinámico con NGINX y Consul (iteration-3)

## Objetivo de esta iteración

Tercera repetición de la Kata 5 manteniendo el balanceo dinámico con **NGINX** y descubrimiento de réplicas por **DNS SRV** en **Consul** (`:8600`), aplicando un enfoque de **dos versiones de API compartiendo un mismo servicio base**:

- Un único código de servicio (`books-service`) parametrizado por versión (`v1` o `v2`) al arrancar.
- Dos registros independientes en Consul (`books_service_v1` y `books_service_v2`) y dos `upstream` en NGINX (`/api/v1/books/` y `/api/v2/books/`).
- Un único cliente (`books-client`) que consulta ambas versiones simultáneamente e identifica la réplica (`X-Node`) por cada versión.

---

## Dependencias y versiones

- **JDK:** OpenJDK 27 (`maven.compiler.source` / `target` 27)
- **Gestión de dependencias:** Apache Maven (`maven-shade-plugin` 3.5.0 en servicio, `maven-jar-plugin` 3.4.2 en cliente)
- **Framework web:** `io.javalin:javalin:7.2.4`
- **Serialización JSON:** `com.google.code.gson:gson:2.14.0`
- **Logging:** `org.slf4j:slf4j-simple:2.0.20`
- **Testing:** `org.junit.jupiter:junit-jupiter:5.11.4` (`scope: test`)
- **Contenedores (Docker / Docker Compose):**
  - `hashicorp/consul:2.1.0`
  - `nginx:stable` (versión >= 1.27.3, requerida para `resolve` en `upstream`)

---

## Estructura de la entrega y clases principales

```text
kata5/ (rama iteration-3)
├── load-balancer/
│   ├── compose.yaml          # Contenedores de Consul y NGINX (puerto 8080)
│   ├── webservice.conf       # Upstreams dinámicos (books_1 y books_2)
│   ├── check                 # URLs de consulta de salud en Consul
│   └── rutas.txt             # Rutas y comandos de prueba de esta iteración
├── books-service/
│   └── src/
│       ├── main/java/kata5/  # Main.java, WebService.java, Books.java, Genre.java
│       └── test/java/kata5/  # WebServiceTest.java (4 tests unitarios)
└── books-client/
    └── src/main/java/kata5/  # Main.java (cliente único para v1 y v2)
```

- **`kata5.Books` y `kata5.Genre`:** modelo inmutable del catálogo en memoria y enumerado de géneros (`FANTASY`, `SCI_FI`, `DYSTOPIAN`, `MEME`, `PROGRAMMING`).
- **`kata5.Main` (`books-service`):** recibe `id`, `host`, `port`, `consulUrl` y `version` (`v1` o `v2`), construye el catálogo en memoria e inicia `WebService`.
- **`kata5.WebService`:** levanta Javalin con `/` y `/health`, expone búsqueda por género en `v1` (`?genre=`) o por título en `v2` (`?title=`), añade la cabecera `X-Node` y se registra en Consul como `books_service_v1` o `books_service_v2` vía `PUT /v1/agent/service/register`.
- **`kata5.Main` (`books-client`):** lanza peticiones `GET` periódicas a `/api/v1/books/` y `/api/v2/books/` e imprime `[v1]` / `[v2]` junto al nodo `X-Node` que respondió.

---

## Topología de red y puertos

```text
books-client (:8080) ---> NGINX (Docker :8080 -> :80) ---(DNS :8600)---> Consul (Docker :8500 / :8600)
                                   |                                            ^
                                   +---> Réplicas v1 (:8081, :8082) ------------+
                                   +---> Réplicas v2 (:8083, :8084) ------------+ (Registro + /health cada 5s)
```

| Componente | Puerto | Descripción |
| :--- | :--- | :--- |
| NGINX (`nginx:stable`) | `127.0.0.1:8080` -> `80` | Punto de entrada público HTTP |
| Consul (`hashicorp/consul:2.1.0`) | `8500` | API HTTP y UI web de Consul |
| Consul DNS | `8600` | Servidor DNS SRV consultado por NGINX (`valid=5s`) |
| `books-service` (`v1`) | `8081`, `8082` | Réplicas `b1`, `b2` |
| `books-service` (`v2`) | `8083`, `8084` | Réplicas `b3`, `b4` |

---

## Correspondencia entre ruta pública, upstream y Consul

| Ruta pública (NGINX) | Upstream en NGINX | Servicio en Consul | Parámetro de consulta |
| :--- | :--- | :--- | :--- |
| `/api/v1/books/` | `books_1` | `books_service_v1` | `?genre=<género>` |
| `/api/v2/books/` | `books_2` | `books_service_v2` | `?title=<título>` |

---

## Cómo compilar y ejecutar

### 1. Arrancar Consul y NGINX

Desde `load-balancer/`:

```bash
docker compose up -d --wait
```

### 2. Compilar y ejecutar tests (opcional si se ejecuta desde IntelliJ)

En `books-service/`:

```bash
mvn test
mvn clean package
```

### 3. Arrancar al menos dos réplicas por versión

Cada réplica recibe `ID host port consulUrl version`:

```bash
# Versión v1 (búsqueda por género)
java -jar books-service/target/books-service-1.0-SNAPSHOT.jar b1 localhost 8081 http://localhost:8500 v1
java -jar books-service/target/books-service-1.0-SNAPSHOT.jar b2 localhost 8082 http://localhost:8500 v1

# Versión v2 (búsqueda por título)
java -jar books-service/target/books-service-1.0-SNAPSHOT.jar b3 localhost 8083 http://localhost:8500 v2
java -jar books-service/target/books-service-1.0-SNAPSHOT.jar b4 localhost 8084 http://localhost:8500 v2
```

### 4. Ejecutar el cliente

Ejecutar `kata5.Main` en `books-client` para comprobar las respuestas simultáneas de `v1` y `v2` con su cabecera `X-Node`.

---

## Comprobación de reparto, baja y alta de réplicas

### Verificar estado en Consul

- Interfaz web: `http://localhost:8500`
- API de salud por versión:

```bash
curl -s http://localhost:8500/v1/health/service/books_service_v1
curl -s http://localhost:8500/v1/health/service/books_service_v2
```

### Verificar reparto con curl

```bash
curl -i "http://localhost:8080/api/v1/books/?genre=SCI_FI"
curl -i "http://localhost:8080/api/v2/books/?title=Dune"
```

### Verificar baja y alta en vivo

1. Con `b1`/`b2` (`v1`) y `b3`/`b4` (`v2`) activos, comprobar que `X-Node` alterna dentro de cada grupo.
2. Detener `b1`. Tras el chequeo de Consul (`Interval: 5s`) y la caché DNS de NGINX (`valid=5s`), `/api/v1/books/` pasa a ser atendido únicamente por `b2`, mientras `/api/v2/books/` sigue repartiendo entre `b3` y `b4`.
3. Volver a arrancar `b1` (o añadir una réplica nueva) y comprobar que vuelve a recibir peticiones sin recargar NGINX.

---

## Evidencias de verificación

### Pruebas unitarias (JUnit 5)

- `books-service` (`kata5.WebServiceTest`): 4 tests ejecutados, 4 superados, 0 fallidos (filtrado por género, género vacío, búsqueda por título sin distinguir mayúsculas, título inexistente).

### Reparto en vivo con NGINX y Consul (`:8080`)

```text
GET http://localhost:8080/api/v1/books/?genre=SCI_FI -> X-Node: b1 | Body: [{"id":"2","title":"Dune",...},{"id":"8","title":"The Hitchhiker's Guide to the Galaxy",...}]
GET http://localhost:8080/api/v1/books/?genre=SCI_FI -> X-Node: b2 | Body: [{"id":"2","title":"Dune",...},{"id":"8","title":"The Hitchhiker's Guide to the Galaxy",...}]
GET http://localhost:8080/api/v2/books/?title=Dune   -> X-Node: b3 | Body: {"id":"2","title":"Dune","author":"Frank Herbert","year":"1965","genre":"SCI_FI"}
GET http://localhost:8080/api/v2/books/?title=Dune   -> X-Node: b4 | Body: {"id":"2","title":"Dune","author":"Frank Herbert","year":"1965","genre":"SCI_FI"}
```

---

## Relación con el resto de iteraciones y vídeo

- **Rama principal (`master`) / `develop`:** contiene la versión final evaluable (`iteration-1`) y el resumen completo de las tres repeticiones.
- **Vídeo explicativo:** https://youtu.be/Z-QsCkbZ85s (duración máxima 7 minutos).
