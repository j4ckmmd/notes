Multiregion: El servicio va a tener redundancia en varias regiones
Region: Son ubicaciones físicas orientada a continentes.
Zone: Están dentro de las regiones, son los datacentes más específicas.
- europe-west2-a
- europe-west2-b
- europe-west2-c

Las letras al final es la zona que se encuentra más actualizada.

## Compute

- Compute Engine: Máquinas virtuales configurables.
- Kubernetes Engine: Ejecuta y administra contenedores con Kubernetes.
- App Engine: Despliega aplicaciones sin administrar servidores.
- Cloud Functions: Ejecuta funciones en respuesta a eventos.

## Storage

- Bigtable: Base de datos NoSQL para grandes volúmenes de datos.
- Cloud Storage: Almacena archivos, imágenes, videos y documentos.
- Cloud SQL: Bases de datos SQL administradas.
- Cloud Spanner: Base de datos SQL distribuida y escalable.
- Cloud Datastore: Base de datos NoSQL orientada a documentos.

## Big Data

- BigQuery: Analiza grandes cantidades de datos mediante SQL.
- Pub/Sub: Envía eventos y mensajes entre servicios.
- Dataflow: Procesa y transforma datos.
- Dataproc: Ejecuta Spark y Hadoop para procesar datos.
- Datalab: Entorno de notebooks para análisis de datos.

## Machine Learning

- Natural Language API: Analiza y comprende texto.
- Vision API: Analiza imágenes y detecta objetos o texto.
- Vertex AI: Desarrolla, entrena y despliega modelos de IA/ML.

## Cloud Shell

Cloud Sheel es gratis y ya tiene instalado gcloud

Obtener ayuda con respecto a compute engine
```sh
gcloud compute --help
```
Lista las instancias de maquinas virtuales
```sh
gcloud compute instances list
```

## Políticas

- Google acount or Cloud Identity user: (test@gmail.com) or (test@example.com)
- Service account: Cuenta en la nube para servicios de Google Cloud (test@project_id.iam.gserviceaccount.com)
- Google group: test@googlegroups.com
- Cloud Identity or G Suite domain: example.com

Objetos de cloud IAM
- Organizaciones
- Folders
- Proyectos
- Roles
- Miembros
- Recursos
- Productos

## Gerariquía de Google Cloud
<img width="1091" height="660" alt="image" src="https://github.com/user-attachments/assets/aa81c261-92fd-4ff0-90ef-75f0785be899" />

Miembros:

Usuarios:
- Cuentas de Google
- Dominios de Workspace
- Grupos de Google
- Cloud Identity

GCP no crea ni administra usuarios o grupos

Cuentas de servicio
- Creadas y administradas en GCP

Recomendaciones de Cloud IAM
- Principioi de mínimo privilegio
- Utiliza grupos
- Asigna roles en lugar de permisos granulares
- Audita continuamente los cambios
- Controla quién puede cambiar las políticas y grupos

Servicios de cómputo de la nube
- Compute Engine: Servicio orientado a máquinas virtuales. Infraestructura como servicio (Iaas) infrastructure as a service

- Kubernetes Engine: Plataforma de código abierto para orquestar contenedores que automatiza el despliegue, el escalado y la administración de aplicaciones de grupos de servidores.

- Cloud Run: Es una plataforma sin servidor (serverless) totalmente gestionada por GCP que permite ejecutar contenedores, código fuente y funciones basadas en eventos sin necesidad de administrar servidores ni clústers. 

- App Engine: Es una plataforma sin servidores Paas (Platform as a service) plataforma como servicio es un modelos de computación en la nube en el que el proveedor te da un modelo listo para crear, probar, desplegar y administrar aplicaciones sin que tengas que configurar servidores sistemas operativos ni redes por tu cuenta.

- Cloud Run Functions: Un servicio de de cómputo serverless (Sin servidores) para ejecutar pequeños fragmentos de código en respuesta a eventos o peticiones HTTP sin administrar servidores e infraestructura.

## Compute Engine - Infraestructura como servicio (IaaS)
Tipos predefinidos o personalizados de máquinas:
- CPU virtuales (núcleos) y memoria (RAM)
- Discos persistentes: HDD, SSD Y SSD local
- Herramientas de redes
- Linux p Windows

#### Características:
- Metadatos de instancias
- Secuencias de comandos de inicio

- Redimensionamiento de máquinas
  - Motor de recomendaciones para el tamaño de máquina óptimo
  - Estadísticas de Stackdriver
  - Nueva recomendación 24 horas después de crear o cambiar el tamaño de la VM

- Balanceo de cargas global:
  - Varias regiones para ofrecer disponibilidad

- Interrumpible
  - Hasta un 80% de descuento
  - Sin ANS

- Políticas de dispinibilidad:
  - Migración activa
  - Reinicio automático

- Facturación por segundo
  - Descuentos por uso constante

<img width="1702" height="900" alt="image" src="https://github.com/user-attachments/assets/1cb2170f-f9c3-46c9-9d39-9493d16ddcc1" />

<img width="1446" height="729" alt="image" src="https://github.com/user-attachments/assets/b605ee69-130a-42f2-a924-641399bd77e9" />

En las zonas: La zona que tenga la letra superior en orden alfabético son las más nuevas
