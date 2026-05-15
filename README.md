# 🚀 Flocci AWS Local Environment — Enterprise Architecture Guide

Bienvenido al espacio de trabajo centralizado para la emulación y desarrollo local de servicios de **Amazon Web Services (AWS)** utilizando **Flocci**. Este repositorio está diseñado como un ecosistema aislado y reproducible, optimizado para arquitecturas de microservicios distribuidos, desarrollo de funciones Serverless y almacenamiento estructurado/no-estructurado local.

Esta guía técnica proporciona la documentación exhaustiva, comandos operativos y patrones de integración de código para dominar los módulos clave de AWS soportados por la infraestructura local.

---

## 🗺️ Tabla de Contenidos

1. [Arquitectura del Entorno e Infraestructura](#-arquitectura-del-entorno-e-infraestructura)
2. [Configuración del Alias de Terminal (`flocci`)](#-configuración-del-alias-de-terminal-flocci)
3. [Módulo 1: S3 (Simple Storage Service)](#-módulo-1-s3-simple-storage-service)
4. [Módulo 2: SQS (Simple Queue Service)](#-módulo-2-sqs-simple-queue-service)
5. [Módulo 3: SNS (Simple Notification Service)](#-módulo-3-sns-simple-notification-service)
6. [Módulo 4: DynamoDB + Streams](#-módulo-4-dynamodb--streams)
7. [Módulo 5: Lambda & Serverless Compute](#-módulo-5-lambda--serverless-compute)
8. [Módulo 6: IAM & STS (Identity and Access Management)](#-módulo-6-iam--sts-identity-and-access-management)
9. [Buenas Prácticas de Inyección de Dependencias (TypeScript & SDK v3)](#-buenas-prácticas-de-inyección-de-dependencias-typescript--sdk-v3)

---

## 🏗️ Arquitectura del Entorno e Infraestructura

El núcleo del entorno corre bajo un esquema multi-servicio orquestado por Docker. Toda la API de AWS se expone de manera unificada a través del puerto compuesto `4566`.

### `docker-compose.yml` Oficial de Producción Local

```yaml
services:
  floci:
    image: floci/floci:latest
    container_name: floci_aws_local
    ports:
      - "4566:4566"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ./data:/app/data
    environment:
      - FLOCI_STORAGE_MODE=hybrid
      - FLOCI_SERVICES_NETWORK=myapp_default
    networks:
      - myapp_default

networks:
  myapp_default:
    name: myapp_default
```

---

## ⌨️ Configuración del Alias de Terminal (`flocci`)

Para abstraer la complejidad de pasar el parámetro `--endpoint-url` en cada comando del AWS CLI, se implementa el alias unificado `flocci`.

### Persistencia por Sistema Operativo

#### 🪟 Windows (PowerShell)

Abre PowerShell y ejecuta:

```powershell
if (!(Test-Path $PROFILE)) { New-Item -Type File -Path $PROFILE -Force }
Add-Content -Path $PROFILE -Value 'function flocci { aws --endpoint-url http://localhost:4566 @args }'
. $PROFILE

```

#### 🐧 Linux / 🍏 macOS (Bash/Zsh)

Abre tu terminal y añade la línea al archivo de configuración (`~/.bashrc` o `~/.zshrc`):

```bash
alias flocci="aws --endpoint-url http://localhost:4566"

```

Aplica los cambios inmediatamente con `source ~/.zshrc` o `source ~/.bashrc`.

---

## 📦 Módulo 1: S3 (Simple Storage Service)

### 🔹 Propósito en Microservicios

S3 actúa como el almacén de datos inmutables y no estructurados (Blobs). En arquitecturas distribuidas, los microservicios nunca guardan archivos en el disco local del contenedor; en su lugar, suben imágenes, PDFs, reportes o respaldos a buckets S3 y distribuyen URLs firmadas (Presigned URLs) para accesos eficientes.

### 🛠️ Comandos Operativos del CLI

- **Crear un Bucket:**

```bash
flocci s3 mb s3://mi-bucket-local

```

- **Listar Buckets Existentes:**

```bash
flocci s3 ls

```

- **Subir un Archivo Local a un Bucket:**

```bash
flocci s3 cp documento.pdf s3://mi-bucket-local/prefix/documento.pdf

```

- **Listar Contenido de un Bucket de forma Recursiva:**

```bash
flocci s3 ls s3://mi-bucket-local --recursive

```

- **Eliminar un Objeto:**

```bash
flocci s3 rm s3://mi-bucket-local/prefix/documento.pdf

```

### 💻 Integración de Código (TypeScript SDK v3)

```typescript
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";

const s3Client = new S3Client({
  region: "us-east-1",
  endpoint: process.env.AWS_ENDPOINT_URL || "http://localhost:4566",
  forcePathStyle: true, // Requerido para entornos de emulación local
  credentials: {
    accessKeyId: "test",
    secretAccessKey: "test",
  },
});

export const uploadFile = async (bucket: string, key: string, body: Buffer) => {
  const command = new PutObjectCommand({
    Bucket: bucket,
    Key: key,
    Body: body,
  });
  return await s3Client.send(command);
};
```

---

## 📥 Módulo 2: SQS (Simple Queue Service)

### 🔹 Propósito en Microservicios

SQS es el pilar del **desacoplamiento asíncrono**. Permite la comunicación punto a punto entre microservicios sin que estos dependan de la disponibilidad inmediata del otro. Si el Microservicio A procesa una orden, envía un mensaje a SQS y continúa libre; el Microservicio B (Worker) consume la cola a su propio ritmo, garantizando resiliencia y alta disponibilidad frente a picos de tráfico.

### 🛠️ Comandos Operativos del CLI

- **Crear una Cola Estándar:**

```bash
flocci sqs create-queue --queue-name procesar-pagos

```

- **Crear una Cola FIFO (First-In, First-Out):**

```bash
flocci sqs create-queue --queue-name ordenes-criticas.fifo --attributes FifoQueue=true,ContentBasedDeduplication=true

```

- **Listar todas las Colas Activas:**

```bash
flocci sqs list-queues

```

- **Enviar un Mensaje a la Cola:**

```bash
flocci sqs send-message --queue-url http://localhost:4566/000000000000/procesar-pagos --message-body '{"orderId": 4589, "amount": 150.00}'

```

- **Recibir/Consumir Mensajes de la Cola:**

```bash
flocci sqs receive-message --queue-url http://localhost:4566/000000000000/procesar-pagos

```

- **Purgar (Vaciar) una Cola:**

```bash
flocci sqs purge-queue --queue-url http://localhost:4566/000000000000/procesar-pagos

```

### 💻 Integración de Código (TypeScript SDK v3)

```typescript
import { SQSClient, SendMessageCommand } from "@aws-sdk/client-sqs";

const sqsClient = new SQSClient({
  region: "us-east-1",
  endpoint: process.env.AWS_ENDPOINT_URL || "http://localhost:4566",
  credentials: { accessKeyId: "test", secretAccessKey: "test" },
});

export const sendToQueue = async (queueUrl: string, payload: object) => {
  const command = new SendMessageCommand({
    QueueUrl: queueUrl,
    MessageBody: JSON.stringify(payload),
  });
  return await sqsClient.send(command);
};
```

---

## 🔔 Módulo 3: SNS (Simple Notification Service)

### 🔹 Propósito en Microservicios

SNS implementa el patrón de arquitectura **Pub/Sub (Publisher/Subscriber)**. Se utiliza para la comunicación "uno a muchos". Cuando ocurre un evento central (ej. `OrdenCreada`), el servicio publica un único mensaje en un "Tópico" de SNS. Multiples servicios (un consumidor de SQS para envíos de emails, otro SQS para inventarios, y un webhook externo) pueden suscribirse a ese tópico, reaccionando en paralelo sin conocer la existencia de los demás.

### 🛠️ Comandos Operativos del CLI

- **Crear un Tópico:**

```bash
flocci sns create-topic --name eventos-usuario

```

- **Listar Tópicos:**

```bash
flocci sns list-topics

```

- **Suscribir una Cola SQS a un Tópico SNS (Abanico o Fan-out):**

```bash
flocci sns subscribe --topic-arn arn:aws:sns:us-east-1:000000000000:eventos-usuario --protocol sqs --notification-endpoint arn:aws:sqs:us-east-1:000000000000:procesar-pagos

```

- **Publicar un Mensaje en el Tópico:**

```bash
flocci sns publish --topic-arn arn:aws:sns:us-east-1:000000000000:eventos-usuario --message '{"userId": 99, "status": "ACTIVATED"}'

```

---

## 🗄️ Módulo 4: DynamoDB + Streams

### 🔹 Propósito en Microservicios

DynamoDB es una base de datos NoSQL de clave-valor totalmente administrada que ofrece rendimiento de milisegundos de un solo dígito a cualquier escala. **DynamoDB Streams** captura una secuencia ordenada en el tiempo de las modificaciones a nivel de elementos en cualquier tabla. Esto permite disparar procesos reactivos automáticos (patrón Event-Sourcing o arquitectura CQRS), delegando flujos secundarios al instante en que cambia un registro.

### 🛠️ Comandos Operativos del CLI

- **Crear una Tabla NoSQL (Clave primaria simple):**

```bash
flocci dynamodb create-table \
  --table-name Usuarios \
  --attribute-definitions AttributeName=id,AttributeType=S \
  --key-schema AttributeName=id,KeyType=HASH \
  --provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5

```

- **Listar Tablas:**

```bash
flocci dynamodb list-tables

```

- **Insertar un Registro (Item):**

```bash
flocci dynamodb put-item \
  --table-name Usuarios \
  --item '{"id": {"S": "usr_1001"}, "nombre": {"S": "Daniel"}, "rol": {"S": "FullStack"}}'

```

- **Consultar un Registro por Clave:**

```bash
flocci dynamodb get-item \
  --table-name Usuarios \
  --key '{"id": {"S": "usr_1001"}}'

```

---

## ⚡ Módulo 5: Lambda & Serverless Compute

### 🔹 Propósito en Microservicios

AWS Lambda permite ejecutar código bajo demanda sin necesidad de aprovisionar ni administrar servidores físicos ni contenedores permanentes. Responde de forma instantánea a desencadenadores (Triggers) como la llegada de un objeto a S3, una nueva petición HTTP vía API Gateway, o un mensaje pendiente en una cola SQS.

### 🛠️ Comandos Operativos del CLI

- **Crear una Función Lambda (Empaquetada en un archivo .zip):**

```bash
flocci lambda create-function \
  --function-name mi-funcion-alerta \
  --runtime nodejs18.x \
  --zip-file fileb://index.zip \
  --handler index.handler \
  --role arn:aws:iam::000000000000:role/lambda-role

```

- **Listar Funciones Desplegadas:**

```bash
flocci lambda list-functions

```

- **Invocar la Función de forma Sincrónica:**

```bash
flocci lambda invoke --function-name mi-funcion-alerta --payload '{"test": "data"}' output.txt

```

---

## 🔑 Módulo 6: IAM & STS (Identity and Access Management)

### 🔹 Propósito en Microservicios

IAM gestiona de manera centralizada el control de accesos, políticas y roles de seguridad para los recursos de la nube. En ambientes productivos locales dentro de Flocci, la capa de IAM viene activa y corriendo por defecto en modo permisivo automático. Cualquier llamada firmada con las credenciales de prueba (`test` / `test`) simula una autorización exitosa mediante STS (Security Token Service), permitiendo testing ágil y rápido de flujos de asunción de roles corporativos.

### 🛠️ Comandos Operativos del CLI

- **Simular la Obtención de Identidad Actual (STS Caller Identity):**

```bash
flocci sts get-caller-identity

```

- **Listar Usuarios Simulados de IAM:**

```bash
flocci iam list-users

```

- **Crear un Rol de Ejecución para Servicios:**

```bash
flocci iam create-role --role-name lambda-execution-role --assume-role-policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"lambda.amazonaws.com"},"Action":"sts:AssumeRole"}]}'

```

---

## ⚙️ Buenas Prácticas de Inyección de Dependencias (TypeScript & SDK v3)

Cuando desarrolles microservicios corporativos que corren en contenedores Docker de forma local, es fundamental inyectar dinámicamente las credenciales y configuraciones correctas usando variables de entorno globales.

Evita harcodear valores absolutos. Centraliza la inicialización de tus clientes AWS con el siguiente patrón modular:

```typescript
// src/config/aws.config.ts
import { SQSClient } from "@aws-sdk/client-sqs";

const isLocal =
  process.env.NODE_ENV === "development" || process.env.AWS_LOCAL === "true";

export const sqsClient = new SQSClient({
  region: process.env.AWS_REGION || "us-east-1",
  ...(isLocal && {
    endpoint: process.env.AWS_ENDPOINT_URL || "http://localhost:4566",
    credentials: {
      accessKeyId: "test",
      secretAccessKey: "test",
    },
  }),
});
```

Este enfoque garantiza que tu microservicio consumirá la infraestructura local de **Flocci** durante tus pruebas de integración, y con solo cambiar las variables de entorno de inyección en la tubería de CI/CD, apuntará a la infraestructura de la nube real de Amazon Web Services en producción sin alterar una sola línea de código fuente.
