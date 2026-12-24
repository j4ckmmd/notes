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
