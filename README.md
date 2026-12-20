# Kata 5 — Balanceo de carga dinámico con NGINX y Consul (iteration-2)

## Objetivo de esta iteración

Segunda repetición de la Kata 5 manteniendo el balanceo dinámico con **NGINX** y descubrimiento de réplicas por **DNS SRV** en **Consul** (`:8600`), aplicando variaciones pequeñas respecto a la primera iteración:

- Cambio de dominio a dos servicios de conversión de unidades (`temperature-service` y `distance-service`).
- Nuevos identificadores de réplica (`t1`, `t2`, `d1`, `d2`).
- Cambio del puerto público de NGINX a **`8090:80`**.
- Validación de parámetros de entrada devolviendo `400 Bad Request` ante valores nulos o no numéricos.

---

## Dependencias y versiones

- **JDK:** OpenJDK 27 (`maven.compiler.source` / `target` 27)
- **Gestión de dependencias:** Apache Maven (`maven-shade-plugin` 3.5.0 en servicios, `maven-jar-plugin` 3.4.2 en clientes)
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
kata5/ (rama iteration-2)
├── load-balancer/
│   ├── compose.yaml          # Contenedores de Consul y NGINX (puerto 8090)
│   ├── webservice.conf       # Upstreams dinámicos (distance_1 y temperature_1)
│   ├── check                 # URLs de consulta de salud en Consul
│   └── rutas.txt             # Rutas y comandos de prueba de esta iteración
├── temperature-service/
│   └── src/
│       ├── main/java/kata5/  # Main.java, WebService.java (Fahrenheit a Kelvin)
│       └── test/java/kata5/  # WebServiceTest.java (4 tests unitarios)
├── temperature-client/
│   └── src/main/java/kata5/  # Main.java (cliente para /api/v1/temperature/)
├── distance-service/
│   └── src/
│       ├── main/java/kata5/  # Main.java, WebService.java (kilómetros a millas)
│       └── test/java/kata5/  # WebServiceTest.java (3 tests unitarios)
└── distance-client/
    └── src/main/java/kata5/  # Main.java (cliente para /api/v1/distance/)
```

- **`kata5.Main` (servicios):** lee los argumentos `id`, `host`, `port` y `consulUrl` e inicia el servicio.
- **`kata5.WebService` (servicios):** levanta Javalin con `/` y `/health`, añade la cabecera `X-Node` con el `id` de la réplica, valida los parámetros de consulta (`400` si faltan o son inválidos) y se registra en Consul vía `PUT /v1/agent/service/register` usando `host.docker.internal` cuando corre en `localhost`.
- **`kata5.Main` (clientes):** envía peticiones `GET` periódicas a `http://localhost:8090` e imprime `X-Node` y el cuerpo devuelto.

---

## Topología de red y puertos

```text
Clientes Java (:8090) ---> NGINX (Docker :8090 -> :80) ---(DNS :8600)---> Consul (Docker :8500 / :8600)
                                    |                                            ^
                                    +---> Réplicas Java (:8081..:8084) ----------+ (Registro + /health cada 5s)
```

| Componente | Puerto | Descripción |
| :--- | :--- | :--- |
| NGINX (`nginx:stable`) | `127.0.0.1:8090` -> `80` | Punto de entrada público HTTP (variación respecto a `:8080`) |
| Consul (`hashicorp/consul:2.1.0`) | `8500` | API HTTP y UI web de Consul |
| Consul DNS | `8600` | Servidor DNS SRV consultado por NGINX (`valid=5s`) |
| `temperature-service` | `8081`, `8082` | Réplicas `t1`, `t2` |
| `distance-service` | `8083`, `8084` | Réplicas `d1`, `d2` |

---

## Correspondencia entre ruta pública, upstream y Consul

| Ruta pública (NGINX) | Upstream en NGINX | Servicio en Consul | Parámetro de consulta |
| :--- | :--- | :--- | :--- |
| `/api/v1/temperature/` | `temperature_1` | `temperature_service_v1` | `?f=<fahrenheit>` |
| `/api/v1/distance/` | `distance_1` | `distance_service_v1` | `?km=<kilómetros>` |

---

## Cómo compilar y ejecutar

### 1. Arrancar Consul y NGINX

Desde `load-balancer/`:

```bash
docker compose up -d --wait
```

### 2. Compilar y ejecutar tests (opcional si se ejecuta desde IntelliJ)

En `temperature-service/` o `distance-service/`:

```bash
mvn test
mvn clean package
```

### 3. Arrancar al menos dos réplicas por servicio

Cada réplica recibe `ID host port consulUrl`:

```bash
# Temperature
java -jar temperature-service/target/temperature-service-1.0-SNAPSHOT.jar t1 localhost 8081 http://localhost:8500
java -jar temperature-service/target/temperature-service-1.0-SNAPSHOT.jar t2 localhost 8082 http://localhost:8500

# Distance
java -jar distance-service/target/distance-service-1.0-SNAPSHOT.jar d1 localhost 8083 http://localhost:8500
java -jar distance-service/target/distance-service-1.0-SNAPSHOT.jar d2 localhost 8084 http://localhost:8500
```

### 4. Ejecutar los clientes

Ejecutar `kata5.Main` en `temperature-client` o `distance-client` para comprobar las respuestas y la cabecera `X-Node` contra el puerto `8090`.

---

## Comprobación de reparto, baja y alta de réplicas

### Verificar estado en Consul

- Interfaz web: `http://localhost:8500`
- API de salud por servicio:

```bash
curl -s http://localhost:8500/v1/health/service/temperature_service_v1
curl -s http://localhost:8500/v1/health/service/distance_service_v1
```

### Verificar reparto con curl

```bash
curl -i "http://localhost:8090/api/v1/temperature/?f=77"
curl -i "http://localhost:8090/api/v1/distance/?km=10"
```

### Verificar baja y alta en vivo

1. Con las dos réplicas activas por servicio, comprobar que `X-Node` alterna entre `t1`/`t2` y `d1`/`d2`.
2. Detener una réplica (por ejemplo `t1`). Tras el chequeo de Consul (`Interval: 5s`) y la expiración de caché DNS (`valid=5s`), las peticiones pasan a `t2` sin afectar a `/api/v1/distance/`.
3. Volver a arrancar `t1` (o una réplica nueva) y verificar que vuelve a recibir tráfico sin recargar NGINX.

---

## Evidencias de verificación

### Pruebas unitarias (JUnit 5)

- `temperature-service` (`kata5.WebServiceTest`): 4 tests ejecutados, 4 superados, 0 fallidos (`32 -> 273`, `77 -> 298`, `212 -> 373`, `-40 -> 233`).
- `distance-service` (`kata5.WebServiceTest`): 3 tests ejecutados, 3 superados, 0 fallidos (`0.0 -> 0.0`, `1.609344 -> 1.0`, `10.0 -> 6.213712`).

### Reparto en vivo con NGINX y Consul (`:8090`)

```text
GET http://localhost:8090/api/v1/temperature/?f=77 -> X-Node: t1 | Body: 298
GET http://localhost:8090/api/v1/temperature/?f=77 -> X-Node: t2 | Body: 298
GET http://localhost:8090/api/v1/distance/?km=10   -> X-Node: d2 | Body: 6.2137119223733395
GET http://localhost:8090/api/v1/distance/?km=10   -> X-Node: d1 | Body: 6.2137119223733395
```

---

## Relación con el resto de iteraciones y vídeo

- **Rama principal (`master`) / `develop`:** contiene la versión final evaluable (`iteration-1`) y el resumen completo de las tres repeticiones.
- **Vídeo explicativo:** https://youtu.be/Z-QsCkbZ85s (duración máxima 7 minutos).
