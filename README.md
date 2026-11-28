# myMicroservice

Solución de microservicios para registrar y consultar miembros (adultos y niños). Usa **.NET 9**, **Python**, **Azure Service Bus**, **Azure Blob Storage** y **SQL Server**. Cada servicio tiene su propio `Dockerfile`.

## Arquitectura

```
                 ┌──────────────┐  HTTP (pendiente)  ┌──────────────┐
 POST Add/Member │  AddMember   │ ─────────────────► │  BlobUpload  │ ──► Azure Blob Storage
 ──────────────► │  (API)       │                    │  (API)       │
                 └──────┬───────┘                    └──────────────┘
                        │ Service Bus (cola "pickAge")
                        ▼
                 ┌──────────────┐
                 │   PickAge    │  calcula la edad a partir de Birthyear
                 │  (Python)    │
                 └──┬────────┬──┘
        edad >= 18  │        │  edad < 18
       topic adults ▼        ▼ topic children
          ┌──────────┐      ┌─────────────┐
          │ AddAdult │      │ AddChildren │   (workers, suscripción "S1")
          └────┬─────┘      └──────┬──────┘
               ▼                   ▼
            tabla Adults       tabla Children   (SQL Server)
               ▲                   ▲
   GetAdults / GetAdultById   GetChildren / GetChildById   (APIs de consulta)
```

## Servicios

| Proyecto | Tipo | Descripción |
|---|---|---|
| [AddMember](AddMember/) | API web | `POST Add/Member` (archivo, `name`, `lastname`, `birthyear`). Envía el mensaje a la cola de Service Bus. |
| [BlobUpload](BlobUpload/) | API web | `POST Add/Blob` (archivo, `name`, `lastname`). Sube la imagen como `{name}{lastname}.jpg`. |
| [PickAge](PickAge/) | Python | Lee la cola y reenvía cada mensaje al topic de adultos o de niños según la edad. |
| [AddAdult](AddAdult/) | Worker | Escucha el topic de adultos e inserta el registro en la tabla `Adults`. |
| [AddChildren](AddChildren/) | Worker | Escucha el topic de niños e inserta el registro en la tabla `Children`. |
| [GetAdults](GetAdults/) | API web | `GET /Adults` |
| [GetAdultById](GetAdultById/) | API web | `GET /Adults/{id}` |
| [GetChildren](GetChildren/) | API web | `GET /Children` |
| [GetChildById](GetChildById/) | API web | `GET /Adults/{id}` (consulta la tabla `Children`) |

El mensaje que circula por Service Bus es texto plano con este formato:

```
Name: Juan, Lastname: Perez, Birthyear: 1990
```

## Modelo de datos

Las tablas `Adults` y `Children` tienen las mismas columnas:

| Columna | Tipo |
|---|---|
| `Id` | int (PK, identidad) |
| `Name` | string |
| `Lastname` | string |
| `BirthYear` | int |
| `ImageUrl` | string (`{name}{lastname}.jpg`) |

## Requisitos

- .NET SDK 10.0
- Python 3.8+
- Docker (opcional)
- Recursos de Azure: un namespace de Service Bus con la cola `pickAge`, un topic de adultos y otro de niños (cada uno con la suscripción `S1`), una cuenta de Storage con un contenedor y una base de datos SQL Server.

## Configuración

Cada servicio lee su configuración de `appsettings.json` (o variables de entorno con el formato `Seccion__Clave`).

**AddMember**
```json
"ServiceBus": {
  "AzureServiceBusConnectionString": "<cadena de conexión>",
  "QueueName": "pickAge"
}
```

**BlobUpload**
```json
"Blob": {
  "ConnectionString": "<cadena de conexión de Storage>",
  "ContainerName": "<contenedor>"
}
```

**AddAdult / AddChildren**
```json
"ServiceBus": {
  "NamespaceEndPoint": "<cadena de conexión de Service Bus>",
  "TopicName": "<topic>"
},
"ConnectionStrings": {
  "DefaultConnection": "<cadena de conexión SQL>"
}
```

**GetAdults / GetAdultById / GetChildren / GetChildById**
```json
"ConnectionStrings": {
  "DefaultConnection": "<cadena de conexión SQL>"
}
```

**PickAge** (archivo `.env`)
```
SERVICE_BUS_CONN_STR=
SERVICE_BUS_QUEUE_NAME=
SERVICE_BUS_ADULTS_TOPIC_NAME=
SERVICE_BUS_CHILDREN_TOPIC_NAME=
```

## Ejecución

### Local

```bash
# Servicios .NET
dotnet build myMicroservice.sln
dotnet run --project AddMember

# PickAge
cd PickAge
pip install -r requirements.txt python-dotenv
python AgeSelector.py
```

Las APIs web exponen Swagger en `/swagger`.

### Docker

```bash
docker build -t addmember ./AddMember
docker run -p 8080:8080 addmember
```

## Scripts

- [deployServices.sh](deployServices.sh): crea los nueve proyectos con `dotnet new web` y genera su `Dockerfile`.
- [deployPackages.sh](deployPackages.sh): agrega los paquetes NuGet de cada proyecto y vuelve a crear `AddAdult` y `AddChildren` como aplicaciones de consola.

Los dos scripts sirven para montar la estructura inicial. No hace falta ejecutarlos para compilar el repositorio.

## Pendientes conocidos

- `AddMember` todavía no llama a `BlobUpload` (está como comentario en `Program.cs`).
- `GetChildById` publica la ruta `/Adults/{id}` y el nombre `GetAdultById`. Debería ser `/Children/{id}`.
- `AddChildren/appsettings.json` tiene `TopicName: adultstopic`. Hay que cambiarlo al topic de niños.
- `AddChildren/Data/AccessData.cs` hace el `INSERT` en la tabla `Adults` en lugar de `Children`.
- El `Dockerfile` de `PickAge` ejecuta `flask run`, pero `AgeSelector.py` no es una app Flask. Debería ser `CMD ["python3", "AgeSelector.py"]`.
- A `PickAge/requirements.txt` le falta `python-dotenv`.
- `AccessData.AddAdult` y `AccessData.AddChild` arman el `INSERT` concatenando texto. Conviene usar parámetros (`SqlParameter`).
- `AddAdult` y `AddChildren` usan `System.Data.SqlClient`, que está obsoleto. Hay que migrar a `Microsoft.Data.SqlClient`.
- `AddMember` usa `Microsoft.Azure.ServiceBus`, que está obsoleto y arrastra dependencias con vulnerabilidades conocidas (`Newtonsoft.Json` 10.0.3, `System.IdentityModel.Tokens.Jwt` 5.4.0). Hay que migrar a `Azure.Messaging.ServiceBus`, como en `AddAdult`.
