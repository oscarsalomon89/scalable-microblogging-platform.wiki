# Mini Twitter - Microblogging Challenge

## 🧭 Overview

Este proyecto es una versión simplificada de una plataforma de microblogging tipo Twitter. Los usuarios pueden:
- Publicar mensajes cortos (tweets).
- Seguir a otros usuarios.
- Ver un timeline con los tweets de quienes siguen.

### 🔧 Stack Tecnológico

- **Lenguaje:** Go (Golang).
- **Arquitectura:** Arquitectura Hexagonal (Ports & Adapters), complementada con Package-Oriented Design (POD)
- **Persistencia:** PostgreSQL + Cache con Redis para timeline.
- Inyección de Dependencias: Uber FX.
- **Infraestructura:** Docker y Docker Compose
- **Testing:** Unit tests (testify, Mockery)

---
## 🧱 Arquitectura

El proyecto está implementado siguiendo los principios de **Arquitectura Hexagonal (Ports & Adapters)**, complementados con **Package-Oriented Design (POD)**. Esta combinación permite una separación clara de responsabilidades, alta mantenibilidad y escalabilidad.

### ✳️ Arquitectura Hexagonal

Utilizamos la arquitectura hexagonal para separar el dominio y los casos de uso del resto del sistema. Esto nos permite:

- Reemplazar fácilmente tecnologías (DB, cache, protocolos).
- Testear los casos de uso sin depender de infraestructura.
- Definir interfaces (puertos) que pueden ser implementadas por múltiples adaptadores (ej: REST, Redis, PostgreSQL).

La estructura general queda distribuida así:

- `internal/application`: contiene los **casos de uso** del negocio, orquestando la lógica central.
- `internal/adapters`: contiene los **adaptadores** de entrada (como controladores HTTP) y de salida (como bases de datos, cache, etc).
- `internal/platform`: contiene **implementaciones de bajo nivel** específicas del proyecto, como configuración, servidores, conexiones, etc.

---

### 📦 Package-Oriented Design

En lugar de organizar el código por tipo de archivo (handlers, services, repositories), seguimos un enfoque orientado a features o módulos. Cada módulo (por ejemplo, `tweet`, `user`) agrupa todos los componentes necesarios:

```
├── cmd/api/                # Main application entrypoint
├── internal/
│   ├── adapters/
│   │   ├── http/           # HTTP handlers
│   │   ├── postgres/       # PostgreSQL repositories
│   │   └── redis/          # Redis repositories
│   ├── application/        # Business logic
│   |   ├── tweet/
│   |   └── user/
│   └── platform/           # Internal infrastructure details
├── pkg/                    # Shared utilities
├── migrations/             # SQL migration files
├── Dockerfile              # App Dockerfile
├── docker-compose.yml      # Docker Compose setup
├── .env.example            # Example environment variables
```

Este enfoque facilita el entendimiento, mantenimiento y escalabilidad del sistema, permitiendo trabajar por feature sin romper otras áreas.

---

### ⚙️ Sobre `internal/platform/`

El paquete `internal/platform/` agrupa componentes **específicos del proyecto**, tales como:

- `config`: carga de variables y configuración de la app.
- `environment`: definición del entorno (dev/test/prod).
- `httpserver`: inicialización del servidor HTTP.
- `pg`, `redis`: configuración de las conexiones a servicios externos.

> Esta carpeta sigue las recomendaciones de Go para proyectos organizados por dominio, ayudando a mantener el código desacoplado y reutilizable, sin contaminar el dominio o los casos de uso con detalles técnicos.

## 🔁 Casos de Uso

El sistema no implementa autenticación ni manejo de sesiones. Todas las operaciones se asumen como realizadas por un usuario **válido**, identificado mediante el header `X-User-ID`.

---

### 👤 Crear Usuario
**Endpoint:** `POST /users`

- **Header requerido:** Ninguno
- **Body:** 
```json
{
  "username": "johndoe"
}
````

* **Respuesta:** `201 Created`, `400 Bad Request`, `409 CONFLICT`
```json
{
    "message": "User created successfully",
    "user_id": "d7ca278f-dfce-490b-9153-e8b1504638e2"
}
````
---

### ➕ Seguir Usuario

**Endpoint:** `POST /users/follow`

* **Header requerido:** `X-User-ID: <follower_id>`
* **Body:**

```json
{
  "followee_id": "uuid-del-usuario-a-seguir"
}
```

* **Respuesta:** `200 OK`, `400 Bad Request`, `404 Not Found`, `409 CONFLICT`
```json
{
    "message": "User followed successfully"
}
```
---

### ➖ Dejar de Seguir Usuario

**Endpoint:** `DELETE /users/unfollow/{followee_id}`

* **Header requerido:** `X-User-ID: <follower_id>`

* **Respuesta:** `200 OK`, `400 Bad Request`, `404 Not Found`, `409 CONFLICT`
```json
{
    "message": "User unfollowed successfully"
}
```
---

### 📝 Crear Tweet

**Endpoint:** `POST /tweets`

* **Header requerido:** `X-User-ID: <user_id>`
* **Body:**

```json
{
  "content": "Este es un tweet de ejemplo"
}
```

* **Reglas:** máximo 280 caracteres
* **Respuesta:** `201 Created`, `400 Bad Request`
```json
{
    "message": "Tweet created successfully",
    "tweet_id": "065b8761-8424-4820-93a5-f58ac95cf795"
}
```

---

### 📰 Ver Timeline

**Endpoint:** `GET /timeline`

* **Header requerido:** `X-User-ID: <user_id>`
* **Respuesta:**

```json
[
  {
    "id": "uuid",
    "user_id": "uuid",
    "content": "Tweet de alguien a quien sigo",
    "created_at": "2025-07-07T00:26:40.097958-03:00",
    "updated_at": "2025-07-07T07:26:40.097958-03:00"
  }
]
```

* **Código de respuesta:** `200 OK`, `404 Not Found` (si el usuario no existe)

---

> 🔐 Nota: No se implementa autenticación. El `X-User-ID` se utiliza como identificador del usuario que realiza la acción.

---

## ⚙️ Infraestructura

El proyecto está dockerizado y puede ejecutarse tanto de forma local (usando Go directamente) como utilizando contenedores Docker para simular el entorno completo.

Se utilizan los siguientes servicios:

- **PostgreSQL:** Base de datos relacional principal.
- **Redis:** Cache utilizada para mejorar el rendimiento del timeline.
- **Go:** Backend de la API.

---

### 🐳 Servicios

Existen dos archivos de configuración Docker:

- `docker-compose.yml`: Levanta la API junto con PostgreSQL y Redis.
- `docker-compose.dev.yml`: Levanta solo PostgreSQL y Redis para usarlos en conjunto con una API local (ideal para desarrollo).

---

### 🛠️ Comandos Makefile

El `Makefile` incluye varios comandos para facilitar el flujo de trabajo:

#### ▶️ Ejecutar la API localmente (sin Docker)
```bash
make run
````

* Ejecuta la API local desde `./cmd/api/`.
* Carga las variables desde el archivo `.env`.

#### ✅ Ejecutar los tests

```bash
make test
```

* Ejecuta todos los tests de la aplicación.

---

### 🐳 Usar Docker Compose

#### Levantar todo el entorno con la API incluida

```bash
make compose-up
```

* Levanta la API, PostgreSQL y Redis usando `docker-compose.yml`.
* Las migraciones de base de datos se aplican automáticamente al iniciar el contenedor de la API.

#### Detener todos los servicios

```bash
make compose-down
```

---

#### Solo servicios auxiliares para desarrollo local

```bash
make compose-dev-up
```

* Levanta **solo** PostgreSQL y Redis, definidos en `docker-compose.dev.yml`.
* La API puede correrse localmente con `make run`.

#### Detener servicios de desarrollo

```bash
make compose-dev-down
```

#### Ver logs de los servicios

```bash
make compose-logs
```

* Muestra los logs en tiempo real de los servicios Docker.

---

### 📁 Variables de Entorno

Para configurar el entorno local:

1. Usá el archivo `.env.example` como plantilla.
2. Copialo y renombralo a `.env`:

```bash
cp .env.example .env
```

Las variables en `.env` se cargan automáticamente al ejecutar `make run`.

---

### 🔁 Migraciones de Base de Datos

Las migraciones se encuentran en la carpeta `migrations/` y se **ejecutan automáticamente al iniciar el contenedor de la API**.

No es necesario ejecutar comandos manuales para aplicarlas.

---

> ⚠️ Asegurate de tener Docker y Docker Compose instalados en tu entorno para usar estos comandos correctamente.

---

## 🧪 Testing

Actualmente se implementaron **tests unitarios** enfocados en los **casos de uso** principales del sistema. Estos tests aseguran que la lógica de negocio funcione correctamente de forma aislada, sin depender de infraestructura externa.

### ✔️ Tests Implementados

- Casos de uso:
  - Crear usuario
  - Seguir / dejar de seguir
  - Publicar tweet
  - Obtener timeline
- Se utilizaron mocks para los puertos de infraestructura (repositorios, cache).

---

### 🚧 TODO: End-to-End (E2E) Testing

> Por simplicidad y foco en los aspectos centrales del desafío, no se implementaron tests E2E en esta versión.

Está planificado agregar una suite de tests E2E para validar los flujos completos de la API, incluyendo:
- Interacción real con Redis y PostgreSQL.
- Validación de respuestas HTTP.
- Cobertura de escenarios reales de cliente.

---

> 🎯 La decisión de no incluir E2E en esta etapa responde únicamente a una priorización del tiempo y del alcance del desafío. La arquitectura del proyecto permite incorporar fácilmente este tipo de pruebas en el futuro.

---

## 🤔 Assumptions

* No hay sistema de login, se asume que los usuarios son válidos.
* El `userID` puede enviarse por header o body.
* Se optimiza para lecturas rápidas.
* La solución está pensada para escalar (cache, separación de capas, etc).
Para mas detalle, podés encontrar los supuestos considerados en el diseño y desarrollo del sistema en el siguiente archivo:

📄 [docs/assumptions.md](https://github.com/oscarsalomon89/scalable-microblogging-platform/blob/master/docs/assumptions.md)

---

## 📈 Escalabilidad

* Cache para timelines vacíos o muy consultados.
* Separación clara de responsabilidades para facilitar distribución horizontal.
* DB se puede reemplazar fácilmente gracias a las interfaces (puerto/adaptador).

---

## Futuras mejoras

### Uso de un sistema de colas para invalidación de timeline

Actualmente, cuando un usuario publica un nuevo tweet, se invalidan asincrónicamente los timelines de todos sus seguidores mediante la creación de múltiples *goroutines*:

```go
for _, followerID := range followers {
	fID := followerID
	go func() {
		_ = uc.cache.InvalidateTimeline(ctx, fID)
	}()
}
````

Si bien esta solución es funcional y sencilla, como alternativa más robusta y escalable, se propone utilizar una cola de mensajes para distribuir las tareas de invalidación. Esto permitiría desacoplar el proceso, controlar mejor el ritmo de ejecución y agregar mecanismos de reintento o monitoreo en caso de fallos, mejorando así la resiliencia y mantenibilidad del sistema..

#### Mejora sugerida

Migrar este mecanismo a un enfoque basado en colas de mensajes, como **AWS SQS**, **Google Pub/Sub** o **RabbitMQ**, permitiría:

* ✅ **Mayor desacoplamiento** entre la lógica de negocio y la invalidez del caché.
* ✅ **Tolerancia a fallos**, ya que los mensajes pueden reintentarse en caso de error.
* ✅ **Escalabilidad**, al permitir que los consumidores procesen las invalidaciones de manera controlada y distribuida.
* ✅ **Observabilidad**, con mejor trazabilidad y métricas en los procesos de invalidación.

#### Ejemplo de arquitectura futura

1. Al publicar un tweet, en lugar de lanzar *goroutines*, se envía un mensaje a una cola con los IDs de los seguidores que deben tener su timeline invalidado.
2. Uno o varios *workers* (servicios consumidores) procesan los mensajes de la cola y realizan la invalidación del caché.
3. Cada intento fallido puede ser reintentado o enviado a una **Dead Letter Queue (DLQ)** para revisión manual.

Esta arquitectura permitiría hacer el sistema más **robusto, mantenible y escalable**, preparado para una carga de usuarios significativamente mayor.

---
## Conclusión

Esta solución está diseñada para ser escalable y eficiente en operaciones de lectura y escritura, utilizando **PostgreSQL** como base de datos relacional y **Redis** para mejorar el rendimiento mediante caching estratégico. La arquitectura sigue principios de diseño limpio, con una separación clara de capas (adapters, casos de uso) e **inyección de dependencias**, lo que facilita el mantenimiento, las pruebas y la evolución del sistema.

Además, se contemplan futuras mejoras orientadas a la escalabilidad, como el uso de sistemas de colas para desacoplar procesos intensivos, demostrando una visión a largo plazo en la construcción de sistemas robustos y preparados para crecer.

---

> Última actualización: 2025-07-07