Login con Google Cloud
```sh
gcloud auth login
```

Ver mi cuenta autenticada
```sh
gcloud auth list
```

Crear una imagen con un GITHUB_TOKEN temporal
```sh
docker build --secret id=github_token,env=GITHUB_TOKEN -t {image_name}:{tag_name} .
```

Tagear una imagen para subirlo a un repo de Artifact Registry
```sh
docker tag {image_name}:{tag_name} {region}-docker.pkg.dev/{project_id}/{repo_id}/{image_name}:{tag_name}
```

Subir imagen
```sh
docker push {image_name}
```

Listar proyectos
```sh
gcloud projects list
```

Obtener el proyecto actual que estamos usando
```sh
gcloud config get-value project
```

Setear proyecto
```sh
gcloud config set project {project_name}
```

Establecer la zona predeterminanda de **compute engine** en Google Cloud para los comandos de gcloud
```sh
gcloud config set compute/zone {zone}
```

Obtener la zona predeterminada de **compute engine** en Google Cloud para los comandos de gcloud
```sh
gcloud config get compute/zone
```

Crear un cluster de GKE (Google Kubernetes Engine)
```sh
gcloud container clusters create {cluster_name} --num-nodes 3
```
```sh
gcloud container clusters create {cluster_name} \
  --num-nodes=1 \
  --disk-type=pd-standard \
  --disk-size=30 \
  --region=us-east1
```
