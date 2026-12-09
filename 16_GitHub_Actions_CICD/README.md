# CI/CD de un frontend con GitHub Actions, Docker Hub y Amazon EKS

Este proyecto despliega una web estática de un taller de coches. Si cambias un texto en `index.html` y haces un `push` a `main`, GitHub Actions construye una imagen de Nginx con la web, la publica en Docker Hub y aplica dos manifiestos en Amazon EKS. En el primer despliegue, Kubernetes crea el Pod que sirve la web y el Service que solicita un balanceador en AWS.

La **integración continua (CI)** de este ejemplo consiste en construir y publicar la imagen. La **entrega y el despliegue continuos (CD)** se concretan en aplicar al clúster la configuración del frontend. El workflow termina cuando `kubectl apply` completa ambos comandos. La disponibilidad de la web se comprueba después.

## Cuándo se ejecuta y cómo controlarlo

Github link: 
'''
https://github.com/santos-pardos/Eks-FrontEnd-cicd
'''

El archivo [docker-image.yml](.github/workflows/docker-image.yml) define el workflow **Docker Image CICD V3**. Tiene un único trabajo con el identificador `build`, que en GitHub aparece como **Deployment**.

| Acción | Qué ocurre |
| --- | --- |
| Haces un `push` a `main` | Se ejecuta el proceso completo. También se activa al fusionar una pull request en `main`. |
| Abres, reabres o actualizas una pull request cuyo destino es `main` | Se intenta ejecutar el mismo proceso, incluida la publicación en Docker Hub y el despliegue en EKS. En una PR desde el propio repositorio con acceso a los secretos, esto puede suceder **antes de la fusión**. Las PR procedentes de forks normalmente carecen de esos secretos. |
| Quieres seguir o cancelar una ejecución | Abre **Actions → Docker Image CICD V3**, selecciona la ejecución y entra en **Deployment** para ver el registro de cada paso. Mientras siga en curso, puedes usar **Cancel workflow**. |
| Quieres pausar o reactivar la automatización | En la página del workflow, abre el menú **… → Disable workflow**. Para reactivarlo, pulsa **Enable workflow**. La pausa evita futuras ejecuciones. Las que ya están en curso se cancelan por separado y los recursos desplegados en AWS siguen activos. |

Para iniciar una ejecución nueva con el YAML actual, haz un `push` o usa una pull request como se indica arriba. Para disponer del botón **Run workflow**, habría que añadir el evento `workflow_dispatch` al bloque `on`.

[Abrir el workflow en GitHub Actions](https://github.com/santos-pardos/Eks-FrontEnd-cicd/actions/workflows/docker-image.yml)

## Qué necesitas antes del primer despliegue

- Un clúster EKS con capacidad para ejecutar contenedores `linux/amd64`. El workflow usa `EKS_CLUSTER_NAME=demo-cluster` y `AWS_REGION=us-east-1`. Si tu clúster tiene otro nombre o región, cambia esos valores en el bloque `env`.
- Una identidad de AWS que pueda consultar el clúster y tenga permisos en Kubernetes para crear o actualizar Deployments y Services. El runner de GitHub debe poder alcanzar el endpoint de la API de EKS.
- Acceso de escritura al repositorio de Docker Hub `santospardos/docker-frontend-car`. Si usas tu cuenta para la práctica, cambia el nombre de la imagen **en el workflow y en el Deployment**. Los nodos de EKS también necesitan poder descargarla.
- Un clúster configurado para aprovisionar un balanceador de AWS para un Service de tipo `LoadBalancer`.

Guarda las credenciales en **Settings → Secrets and variables → Actions → New repository secret**.

| Secreto de GitHub | Valor que utiliza el workflow |
| --- | --- |
| `DOCKER_USERNAME` | Usuario de Docker Hub con acceso al repositorio de imágenes. |
| `DOCKER_PASSWORD` | Token de Docker Hub con permiso de escritura. El nombre del secreto en el YAML es `DOCKER_PASSWORD`. |
| `AWS_ACCESS_KEY_ID` | Identificador de la clave de acceso de AWS. |
| `AWS_SECRET_ACCESS_KEY` | Clave secreta asociada. |
| `AWS_SESSION_TOKEN` | Token de sesión cuando usas credenciales temporales, como en AWS Academy. Si caducan, actualiza los tres valores de AWS con los de la misma sesión. |

## Qué hace GitHub Actions paso a paso

Todos los pasos se ejecutan en orden en una máquina temporal de GitHub con `ubuntu-latest`.

| Paso del workflow | Qué hace en este proyecto |
| --- | --- |
| 1. Set up Docker Buildx | Prepara la herramienta que construirá la imagen. |
| 2. Login to Docker Hub | Inicia sesión con `DOCKER_USERNAME` y `DOCKER_PASSWORD` para poder publicar. |
| 3. Docker Metadata for Image | Genera la referencia `santospardos/docker-frontend-car:00` y los metadatos de la imagen. La etiqueta de salida es fija y el workflow desactiva la generación de `latest`. |
| 4. Build and Push to Docker Hub | Construye la imagen para `linux/amd64` usando el Dockerfile y la publica porque tiene `push: true`. La caché de GitHub Actions permite reutilizar capas entre ejecuciones. |
| 5. Check out code | Descarga el repositorio al directorio de trabajo del runner para que `kubectl` pueda leer los manifiestos. La construcción anterior funciona porque la acción de Docker usa por defecto el repositorio Git como contexto de construcción. |
| 6. Configure AWS credentials | Configura la sesión de AWS del runner con los secretos y la región del workflow. |
| 7. Update kube config | Ejecuta `aws eks update-kubeconfig` para que `kubectl` se conecte a `demo-cluster` en `us-east-1`. |
| 8. Deploy to EKS | Aplica primero el Deployment y después el Service. En la primera ejecución los crea. En las siguientes, Kubernetes compara los manifiestos con los recursos existentes. |

### Cómo se empaqueta la web

El [Dockerfile](Dockerfile) contiene tres instrucciones.

```dockerfile
FROM nginx:latest
COPY . /usr/share/nginx/html
EXPOSE 80
```

`FROM` elige Nginx como servidor web. `COPY` copia el contexto de construcción al directorio desde el que Nginx sirve los archivos, incluidos `index.html`, `css/`, `js/` e `images/`. `EXPOSE 80` documenta el puerto HTTP del contenedor. El acceso desde el exterior se configura mediante el Service de Kubernetes.

Aquí aparecen dos etiquetas con funciones distintas. `nginx:latest` identifica la **imagen base** que se usa al construir. `santospardos/docker-frontend-car:00` identifica la **imagen resultante** que contiene la web y que EKS descargará.

### Qué se crea en Kubernetes

| Manifiesto | Recurso y función |
| --- | --- |
| [frontend-car-deployment.yaml](manifests/frontend-car-deployment.yaml) | El Deployment `frontend-car-deployment` mantiene una réplica. El Pod tiene la etiqueta `app: car` y ejecuta el contenedor `car` con la imagen `:00` en el puerto 80. La estrategia `RollingUpdate` permite un Pod adicional durante una actualización (`maxSurge: 1`) y hasta uno no disponible (`maxUnavailable: 1`). |
| [frontend-car-service.yaml](manifests/frontend-car-service.yaml) | El Service `frontend-car-svc`, de tipo `LoadBalancer`, solicita un balanceador en AWS. Recibe tráfico en el puerto 80 y lo dirige al puerto 80 de los Pods que coinciden con el selector `app: car`. |
| [https.yaml](manifests/https.yaml) | Ejemplo opcional de un segundo Service. Configura HTTP en el 80 y HTTPS en el 443 con terminación TLS en el balanceador y tráfico HTTP hacia el Pod. Requiere sustituir el marcador del ARN por el de un certificado válido. El workflow aplica únicamente los dos manifiestos anteriores. |

Los manifiestos omiten `namespace` y los comandos del workflow omiten `-n`. Con el contexto estándar del runner, los recursos se crean en `default`.

## Práctica de comprobación

1. Cambia en `index.html` un texto visible, por ejemplo el título de la página. Confirma el cambio y haz `push` a `main`.
2. Abre **Actions → Docker Image CICD V3 → Deployment**. Localiza el paso que publica la imagen y el que aplica los dos manifiestos. Si es el primer despliegue, busca `created` junto a los nombres del Deployment y del Service.
3. Desde una terminal con AWS CLI, `kubectl` y acceso a la cuenta del laboratorio, selecciona el clúster y comprueba sus recursos.

```bash
aws eks update-kubeconfig --name demo-cluster --region us-east-1
kubectl -n default rollout status deployment/frontend-car-deployment --timeout=2m
kubectl -n default get pods -l app=car
kubectl -n default get svc frontend-car-svc
```

Espera a que el Pod muestre `READY 1/1` y `STATUS Running`. En el Service, la columna `EXTERNAL-IP` suele mostrar un nombre DNS de AWS. Si aparece `<pending>`, el balanceador puede seguir aprovisionándose. Cuando aparezca la dirección, abre **`http://<dirección-del-balanceador>`** y busca el texto que has cambiado.

### ¿Por qué la web puede seguir mostrando el texto anterior?

En el primer despliegue, Kubernetes crea un Pod y descarga la imagen `:00`. En el siguiente `push`, Docker Hub recibe una imagen nueva bajo **la misma etiqueta**. Para Kubernetes, la plantilla del Pod sigue indicando `santospardos/docker-frontend-car:00`. Si la plantilla es idéntica, `kubectl apply` puede mostrar `unchanged` y el Pod que ya estaba en marcha sigue sirviendo la versión anterior.

`imagePullPolicy: Always` hace que Kubernetes consulte el registro **cada vez que arranca el contenedor**. Para comprobarlo en el laboratorio, una vez publicada la nueva imagen, fuerza la renovación de los Pods y espera a que termine.

```bash
kubectl -n default rollout restart deployment/frontend-car-deployment
kubectl -n default rollout status deployment/frontend-car-deployment --timeout=2m
kubectl -n default get pods -l app=car
```

Recarga la web y comprueba el texto. Para automatizar también esta actualización y poder relacionarla con un commit, una mejora sería publicar una etiqueta única por commit y usar esa misma etiqueta al desplegar. Al cambiar el campo `image` de la plantilla del Pod, Kubernetes inicia el reemplazo automáticamente.

## Si un paso falla

| Síntoma | Dónde mirar |
| --- | --- |
| Falla el login o el push a Docker Hub | Revisa el usuario, el permiso de escritura del token y el nombre del repositorio de imágenes. |
| AWS devuelve `ExpiredToken` | Renueva las tres credenciales temporales en los secretos de GitHub y vuelve a ejecutar el workflow. |
| `update-kubeconfig` funciona, pero `kubectl apply` devuelve `Forbidden` | Comprueba los permisos de la identidad de AWS dentro del clúster y del namespace `default`. |
| El Pod muestra `ImagePullBackOff` | Ejecuta `kubectl -n default describe pod <nombre-del-pod>`. En los eventos verás si falla el nombre de la imagen, la etiqueta o el acceso a Docker Hub. |
| El Service permanece en `<pending>` | Ejecuta `kubectl -n default describe svc frontend-car-svc` y consulta los eventos de aprovisionamiento del balanceador. |
