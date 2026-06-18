# Card Ops Producer

Proyecto de productor de eventos para operaciones de tarjetas que utiliza Apache Kafka para la comunicación entre servicios.

## Contenedores Necesarios

El proyecto utiliza Docker Compose para orquestar los siguientes contenedores:

### 1. **Kafka** (apache/kafka:4.2.0)
- **Puerto**: 9092 (EXTERNAL), 9094 (INTERNAL)
- **Descripción**: Broker de mensajería para la comunicación entre productores y consumidores
- **Configuración**: 
  - Modo de controlador + broker en un solo contenedor
  - Retención de logs: 5 días / 124MB
  - Auto-creación de tópicos habilitada
  - Replicación factor: 1 (desarrollo)

### 2. **Schema Registry** (confluentinc/cp-schema-registry:8.1.0)
- **Puerto**: 8081
- **Descripción**: Registro de esquemas para validar mensajes Avro en Kafka
- **Dependencia**: Requiere Kafka activo

### 3. **MongoDB** (mongo:latest)
- **Puerto**: 27017
- **Descripción**: Base de datos NoSQL para persistencia de datos
- **Volumen**: `mongo-data:/data/db`
- **Acceso**: Sin autenticación (noauth)

### 4. **Redis** (redis:8-alpine)
- **Puerto**: 6379
- **Descripción**: Cache en memoria para datos de sesión y caché distribuida
- **Volumen**: `redis_data:/data`
- **Configuración**: AOF (Append-Only File) habilitado

### 5. **Kafka UI** (provectuslabs/kafka-ui:v0.7.2)
- **Puerto**: 8081 (interfaz web)
- **Descripción**: Interfaz gráfica para monitorear clusters de Kafka
- **Acceso**: http://localhost:8081

## Construcción de la Imagen

### Paso 1: Construir la imagen latest del productor

```bash
# Navega al directorio del proyecto
cd /home/developer01/bootcamp/card-ops-producer

# Construye la imagen
docker build -t rad424/card-ops-producer:latest .
```

O si prefieres usar la configuración de Docker Compose:

```bash
docker-compose build card-ops-producer
```

### Paso 2: Verificar la imagen construida

```bash
docker images | grep card-ops-producer
```

Deberías ver algo como:
```
rad424/card-ops-producer    latest    <IMAGE_ID>    <DATE>    <SIZE>
```

## Levantando los Contenedores

### Opción 1: Levantar todos los contenedores

```bash
# Desde el directorio raíz del proyecto
docker-compose up -d
```

**Banderas útiles:**
- `-d`: Ejecutar en segundo plano (detached mode)
- `--build`: Reconstruir las imágenes antes de levantar
- `-v`: Mostrar logs de salida

### Opción 2: Levantar contenedores específicos

```bash
# Solo los servicios de infraestructura
docker-compose up -d kafka mongodb redis schema-registry

# Con el productor
docker-compose up -d kafka mongodb redis schema-registry card-ops-producer
```

### Opción 3: Ver logs en tiempo real

```bash
# Todos los contenedores
docker-compose logs -f

# Contenedor específico
docker-compose logs -f card-ops-producer

# Últimas 100 líneas
docker-compose logs --tail=100 kafka
```

## Parada y Limpieza

### Detener contenedores sin eliminarlos

```bash
docker-compose stop
```

### Detener y eliminar contenedores

```bash
docker-compose down
```

### Eliminar volúmenes de datos (¡CUIDADO!)

```bash
docker-compose down -v
```

## Verificación de Contenedores

### Ver contenedores activos

```bash
docker-compose ps
```

**Salida esperada:**
```
NAME              COMMAND                  SERVICE             STATUS
card-ops-producer   "java -jar ..."         card-ops-producer   Up
dispatch-consumer   "java -jar ..."         dispatch-consumer   Up
kafka_broker        "/ kafka.sh ..."        kafka               Up
kafka_ui            "sh -c 'java ..."       kafka-ui            Up
mongodb             "mongod --noauth"       mongodb             Up
redis               "redis-server ..."      redis               Up
schema-registry     "/ etc/confl..."        schema-registry     Up
```

### Verificar conectividad entre servicios

```bash
# Conectar a Kafka desde fuera del contenedor
kafka-console-producer --broker-list localhost:9092 --topic test

# Conectar a MongoDB
mongosh mongodb://localhost:27017

# Conectar a Redis
redis-cli -h localhost
```

## Endpoints Disponibles

| Servicio | URL | Puerto |
|----------|-----|--------|
| Productor | http://localhost:8080 | 8080 |
| Consumidor | http://localhost:8082 | 8082 |
| Kafka UI | http://localhost:8081 | 8081 |
| MongoDB | localhost:27017 | 27017 |
| Redis | localhost:6379 | 6379 |
| Schema Registry | http://localhost:8081/subjects | 8081 |

## Variables de Entorno (Docker)

### Card Ops Producer
```
SPRING_PROFILES_ACTIVE=docker
KAFKA_BOOTSTRAP_SERVERS=kafka:9092
SCHEMA_REGISTRY_URL=http://schema-registry:8081
REDIS_HOST=redis
```

### Dispatch Consumer
```
SPRING_PROFILES_ACTIVE=docker
KAFKA_BOOTSTRAP_SERVERS=kafka:9092
SCHEMA_REGISTRY_URL=http://schema-registry:8081
REDIS_HOST=redis
MONGODB_URI=mongodb://root:root@mongodb:27017
```

## Solución de Problemas

### Puerto ya está en uso
```bash
# Encontrar proceso usando puerto
lsof -i :9092  # Para Kafka
lsof -i :27017 # Para MongoDB
lsof -i :6379  # Para Redis

# Matar proceso
kill -9 <PID>
```

### Contenedor no inicia
```bash
# Ver logs detallados
docker-compose logs <service-name>

# Reconstruir desde cero
docker-compose down -v
docker-compose build --no-cache
docker-compose up -d
```

### Problema de conectividad entre contenedores
```bash
# Verificar red
docker network ls
docker network inspect red-bootcamp

# Reiniciar red
docker-compose down
docker-compose up -d
```

## Desarrollo Local

Para desarrollar localmente sin Docker:

1. Instala las herramientas requeridas:
   - Java 17+
   - Maven
   - Docker (solo para los servicios de infraestructura)

2. Levanta solo la infraestructura:
```bash
docker-compose up -d kafka mongodb redis schema-registry kafka-ui
```

3. Ejecuta la aplicación localmente:
```bash
mvn spring-boot:run
```

## Estructura de Volúmenes

| Volumen | Montaje | Descripción |
|---------|---------|-------------|
| `mongo-data` | /data/db | Datos persistentes de MongoDB |
| `kafka_data` | /bitnami/kafka | Datos persistentes de Kafka |
| `redis_data` | /data | Datos persistentes de Redis |

## Redes

El proyecto utiliza una red de bridge personalizada llamada `red-bootcamp` para la comunicación entre contenedores.

Para conectarse desde tu máquina host:
- Usa `localhost` o `127.0.0.1` para acceder desde afuera
- Los servicios dentro de la red usan nombres de contenedor (ej: `kafka`, `mongodb`)

## Próximos Pasos

1. Construye la imagen: `docker build -t rad424/card-ops-producer:latest .`
2. Levanta los contenedores: `docker-compose up -d`
3. Verifica los servicios: `docker-compose ps`
4. Accede a Kafka UI: http://localhost:8081
