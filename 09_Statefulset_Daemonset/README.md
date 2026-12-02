# DaemonSet y StatefulSet en Amazon EKS

¿Qué ocurre si añades un nodo al clúster? ¿Y si borras un pod que guarda una página web? En esta práctica desplegarás un agente por nodo y dos servidores Nginx. Después borrarás un pod de cada ejemplo para observar qué recupera Kubernetes.

| Fichero | Qué despliega | Qué observarás |
| --- | --- | --- |
| [daemonset.yaml](./daemonset.yaml) | Un agente BusyBox en cada nodo Linux elegible. | Con tres nodos elegibles verás tres agentes. Si añades un cuarto, aparecerá otro agente. |
| [statefulset.yaml](./statefulset.yaml) | Dos pods Nginx, un servicio interno y un directorio por réplica dentro del mismo Amazon EFS. | Los pods se llaman `web-efs-0` y `web-efs-1`. Si borras `web-efs-0`, su sustituto recupera ese nombre y su propia página. |

## 1. Preparar el clúster

Usa un clúster EKS estándar con un grupo de nodos EC2 Linux, acceso a las imágenes de Docker Hub y `kubectl` configurado. Basta con un nodo. Con dos podrás comparar la columna `NODE` en el primer ejercicio. Ejecuta los comandos desde la carpeta de los YAML en una terminal Bash.

Para el primer ejercicio basta con los nodos. El segundo requiere un sistema de archivos Amazon EFS y el complemento Amazon EFS CSI. En el apartado 3 encontrarás los requisitos y el único valor que debes personalizar en el YAML.

```bash
kubectl config current-context
kubectl get nodes -L kubernetes.io/os
kubectl create namespace lab-eks-sets --dry-run=client -o yaml | kubectl apply -f -
```

Comprueba que estás en el clúster de prácticas y que hay al menos un nodo Linux en estado `Ready`.

## 2. DaemonSet · un agente por nodo

El contenedor escribe cada diez segundos un mensaje con la hora y el nombre de su nodo. Es una versión mínima del patrón que utilizan los agentes de logs o métricas para trabajar en todos los nodos.

```bash
kubectl apply -f daemonset.yaml
kubectl -n lab-eks-sets rollout status daemonset/agente-nodo --timeout=2m
kubectl -n lab-eks-sets get daemonset agente-nodo
kubectl -n lab-eks-sets get pods -l app=agente-nodo -o wide
kubectl -n lab-eks-sets logs -l app=agente-nodo --prefix --tail=1
```

Compara `DESIRED` y `READY` con los nodos de la columna `NODE`. Con dos nodos Linux elegibles deberías ver dos pods, cada uno en un nodo distinto. La última orden muestra una línea por agente con el nombre del nodo en el que se ejecuta.

| Campo de `daemonset.yaml` | Para qué sirve |
| --- | --- |
| `selector.matchLabels` y `template.metadata.labels` | El controlador selecciona los pods con `app: agente-nodo`. La plantilla pone esa etiqueta en cada pod que crea. |
| `template.spec.nodeSelector` | La etiqueta `kubernetes.io/os: linux` selecciona los nodos Linux. El número de nodos elegibles determina el número de agentes. |
| `env[].valueFrom.fieldRef` | Kubernetes copia `spec.nodeName` en la variable `NODO`. El proceso la lee al escribir cada mensaje. |

**Prueba.** Elige automáticamente uno de los agentes, anota su nombre y su nodo, y bórralo.

```bash
POD=$(kubectl -n lab-eks-sets get pods -l app=agente-nodo -o jsonpath='{.items[0].metadata.name}')
kubectl -n lab-eks-sets get pod "$POD" -o wide
kubectl -n lab-eks-sets delete pod "$POD"
kubectl -n lab-eks-sets get pods -l app=agente-nodo -o wide --watch
```

Cuando el sustituto llegue a `Running`, pulsa **Ctrl+C**. Compara el nombre y el nodo con los que anotaste. El nuevo pod tiene otro sufijo y vuelve a cubrir el mismo nodo mientras siga disponible y sea elegible.

## 3. StatefulSet · una página por réplica en Amazon EFS

Piensa en EFS como un sistema de archivos al que pueden acceder varios nodos. En este ejercicio, cada réplica tendrá **su propia carpeta dentro del mismo EFS**. Así podrás guardar una página azul en una réplica y otra verde en la segunda. Kubernetes conserva la relación entre el nombre de cada réplica y su carpeta cuando reemplaza el pod.

### Preparar EFS

1. En la consola de **Amazon EFS**, abre un sistema de archivos regional de la misma VPC que los nodos EKS. En la pestaña **Red**, comprueba que haya un *mount target* disponible en cada zona de disponibilidad donde puedan ejecutarse los pods.
2. En el grupo de seguridad de los *mount targets*, permite la entrada **NFS, TCP 2049**, desde el grupo de seguridad de los nodos. Si has restringido la salida de los nodos, permite también TCP 2049 hacia el grupo de EFS.
3. Comprueba que el EFS CSI Driver está instalado con `kubectl get csidriver efs.csi.aws.com`. Los nodos lo usan para montar EFS con TLS. Esta práctica usa un PV estático, de modo que el controlador no tiene que crear puntos de acceso en AWS. Tu usuario de Kubernetes debe poder crear un PV en el clúster y un PVC en el namespace de la práctica.
4. Abre [statefulset.yaml](./statefulset.yaml) y sustituye `fs-REEMPLAZAR` en **`spec.csi.volumeHandle`** por el ID de tu EFS. Por ejemplo, si el DNS es `fs-0123456789abcdef0.efs.us-east-1.amazonaws.com`, copia solo `fs-0123456789abcdef0`. Guarda el YAML. El cliente que monta EFS debe poder crear las carpetas de la práctica bajo `/lab-eks-sets` y escribir las páginas.

### Qué crea el manifiesto

| Recurso o campo | Para qué sirve |
| --- | --- |
| `PersistentVolume/pv-lab-eks-sets-efs` | Representa el EFS que ya existe. `volumeHandle` identifica el sistema de archivos. `claimRef` reserva este PV para el PVC del laboratorio. |
| `PersistentVolumeClaim/pvc-web-efs` | Solicita el PV por su nombre con `volumeName`. `storageClassName: ""` indica que la solicitud usa un volumen sin clase. `ReadWriteMany` permite montar el volumen para lectura y escritura desde varios nodos. |
| `Service/web-efs-interna` | `clusterIP: None` crea un servicio *headless*. Su selector identifica los Pods, y cada réplica tiene su propio nombre DNS dentro del clúster. |
| `StatefulSet/web-efs` | Crea dos Pods con nombres estables. Ambos montan el mismo PVC. `subPathExpr` usa el nombre del Pod para elegir la carpeta que Nginx sirve en `/usr/share/nginx/html`. |

| Pod | Carpeta dentro de EFS | DNS desde el mismo namespace |
| --- | --- | --- |
| `web-efs-0` | `/lab-eks-sets/web-efs-0` | `web-efs-0.web-efs-interna` |
| `web-efs-1` | `/lab-eks-sets/web-efs-1` | `web-efs-1.web-efs-interna` |

El valor `1Gi` sirve para enlazar el PV y el PVC en Kubernetes. EFS crece con los datos que guardas. Las dos réplicas pueden tener un fichero llamado `index.html` con contenidos diferentes porque cada una escribe en su carpeta.

<details>
<summary>Variante para un laboratorio que ya monta EFS por NFS y carece del driver CSI</summary>

Si tus nodos Linux ya montan ese EFS por NFSv4.1 y su política admite conexiones sin TLS, puedes reutilizar ese montaje. **Antes de crear el PV**, sustituye únicamente los bloques `mountOptions` y `csi` de su `spec` por los que aparecen a continuación. Copia el DNS real de tu EFS en `server`. El PVC y el StatefulSet se utilizan tal como están. Si el laboratorio exige cifrado en tránsito, utiliza el manifiesto con CSI y TLS.

```yaml
  mountOptions:
    - nfsvers=4.1
  nfs:
    server: "fs-REEMPLAZAR.efs.us-east-1.amazonaws.com"
    path: /
```

</details>

### Si ya aplicaste el YAML anterior

En un despliegue nuevo, pasa directamente al apartado siguiente. Si ya existe el StatefulSet `web-efs` con `volumeClaimTemplates`, Kubernetes exige recrearlo para cambiar ese campo. La siguiente orden detiene únicamente las réplicas de ese StatefulSet. Con la política predeterminada del manifiesto anterior, sus PVC se conservan.

```bash
kubectl -n lab-eks-sets delete statefulset web-efs --cascade=foreground
```

El nuevo montaje utiliza carpetas distintas de las de los puntos de acceso anteriores. Si quieres reutilizar páginas que ya tenías guardadas, conserva los PVC antiguos y copia su contenido a las carpetas nuevas antes de retirarlos.

### Desplegar y comprobar el enlace

```bash
kubectl apply -f statefulset.yaml
kubectl get pv pv-lab-eks-sets-efs
kubectl -n lab-eks-sets get pvc pvc-web-efs
kubectl -n lab-eks-sets rollout status statefulset/web-efs --timeout=5m
kubectl -n lab-eks-sets get pods -l app=web-efs -o wide
```

Busca `Bound` en el PV y el PVC. En la columna `VOLUME` del PVC debe aparecer `pv-lab-eks-sets-efs`. Después comprueba que `web-efs-0` y `web-efs-1` muestran `1/1` en `READY`. Son dos comprobaciones distintas. La primera confirma el enlace en Kubernetes y la segunda que los Pods han podido arrancar con el volumen montado.

### Escribir y leer una página por pod

En la primera ejecución las carpetas suelen estar vacías. Antes de crear su `index.html`, Nginx puede devolver `403 Forbidden` al pedir la raíz. Escribe las páginas y luego solicita las dos desde `web-efs-1` usando el DNS interno.

```bash
kubectl -n lab-eks-sets exec web-efs-0 -- sh -c 'echo "Pagina del equipo azul" > /usr/share/nginx/html/index.html'
kubectl -n lab-eks-sets exec web-efs-1 -- sh -c 'echo "Pagina del equipo verde" > /usr/share/nginx/html/index.html'

kubectl -n lab-eks-sets exec web-efs-1 -- wget -qO- http://web-efs-0.web-efs-interna
kubectl -n lab-eks-sets exec web-efs-1 -- wget -qO- http://web-efs-1.web-efs-interna
```

La primera petición debe devolver `Pagina del equipo azul` y la segunda, `Pagina del equipo verde`.

### Borrar una réplica y comprobar qué conserva

```bash
kubectl -n lab-eks-sets get pod web-efs-0 -o custom-columns=NOMBRE:.metadata.name,UID:.metadata.uid
kubectl -n lab-eks-sets delete pod web-efs-0
kubectl -n lab-eks-sets wait --for=create pod/web-efs-0 --timeout=2m
kubectl -n lab-eks-sets wait --for=condition=Ready pod/web-efs-0 --timeout=5m

kubectl -n lab-eks-sets get pod web-efs-0 -o custom-columns=NOMBRE:.metadata.name,UID:.metadata.uid
kubectl -n lab-eks-sets get pvc pvc-web-efs
kubectl -n lab-eks-sets exec web-efs-1 -- wget -qO- http://web-efs-0.web-efs-interna
```

Compara el UID antes y después. El pod nuevo tiene otro UID, recupera el nombre `web-efs-0`, monta la misma carpeta del PVC y vuelve a servir la página azul. Si acabas de recrearlo y el DNS todavía devuelve la dirección antigua, repite la última petición unos segundos después.

## Si el StatefulSet no arranca

```bash
kubectl -n lab-eks-sets describe pvc pvc-web-efs
kubectl -n lab-eks-sets describe pod web-efs-0
kubectl -n lab-eks-sets get events --sort-by=.metadata.creationTimestamp
```

| Síntoma | Qué revisar |
| --- | --- |
| El driver `efs.csi.aws.com` aparece como `NotFound` | El manifiesto usa el CSI de EFS para montar con TLS. Comprueba si el complemento está disponible en ese clúster. |
| El PVC sigue en `Pending` | Comprueba que el PV existe, que `volumeName` coincide con su nombre y que `claimRef` indica el nombre y namespace exactos del PVC. |
| PVC en `Bound` y Pod con `FailedMount` | Revisa el ID de EFS, los *mount targets*, el DNS de la VPC y el acceso TCP 2049 desde el grupo de los nodos. |
| Error al crear el subdirectorio o `Permission denied` al escribir | Revisa los permisos de EFS bajo `/lab-eks-sets`. El cliente de montaje necesita crear las carpetas y Nginx debe poder leer las páginas. |

## 4. Limpiar la práctica

Primero retira los Pods. Después elimina el Service, el PVC y el PV específicos del ejercicio. La política `Retain` conserva los ficheros en EFS. Si aplicas de nuevo el manifiesto con el mismo ID, las réplicas podrán recuperar sus páginas.

```bash
kubectl -n lab-eks-sets delete statefulset web-efs --cascade=foreground
kubectl -n lab-eks-sets delete service web-efs-interna
kubectl -n lab-eks-sets delete pvc pvc-web-efs
kubectl delete pv pv-lab-eks-sets-efs
```

Si hiciste también el ejercicio del agente, elimínalo con `kubectl delete -f daemonset.yaml`.

## Documentación oficial

- [Kubernetes · DaemonSet](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/)
- [Kubernetes · StatefulSet](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
- [Amazon EKS · Configurar Amazon EFS CSI](https://docs.aws.amazon.com/eks/latest/userguide/efs-csi.html)
- [Amazon EFS · Grupos de seguridad y puerto NFS](https://docs.aws.amazon.com/efs/latest/ug/network-access.html)
- [Kubernetes · Enlace estático de un PV con un PVC](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#reserving-a-persistentvolume)
- [Kubernetes · Directorios por Pod con subPathExpr](https://kubernetes.io/docs/concepts/storage/volumes/#using-subpath-with-expanded-environment-variables)

## Commands
```
kubectl -n lab-eks-sets exec web-efs-0 -- printenv POD_NAME
kubectl -n lab-eks-sets exec web-efs-1 -- printenv POD_NAME
```

## Hostname
```
kubectl -n lab-eks-sets exec web-efs-0 -- hostname -f
```
| Parte del nombre | De dónde sale en tu ejemplo |
|---|---|
| `web-efs-0` | El StatefulSet se llama `web-efs` y su primera réplica lleva el número `0`. |
| `web-efs-interna` | Es el nombre del Service *headless* que indicaste en `spec.serviceName`. |
| `lab-eks-sets` | Es el namespace donde desplegaste el Pod y el Service. |
| `svc.cluster.local` | Es el sufijo DNS de los servicios en un clúster con el dominio predeterminado. |

## URLs
```
kubectl -n lab-eks-sets exec web-efs-1 -- wget -qO- http://web-efs-0.web-efs-interna
```
| Parte | Qué hace |
|---|---|
| `-n lab-eks-sets` | Indica el *namespace* donde `kubectl` debe buscar el Pod. |
| `exec web-efs-1` | Ejecuta el comando dentro del contenedor de `web-efs-1`. Este Pod hace de **cliente**. |
| `--` | Separa las opciones de `kubectl` del comando que se ejecutará dentro del contenedor. |
| `wget -qO-` | Descarga la página. `-q` silencia los mensajes de progreso y `-O -` envía el contenido a la terminal. La `O` es una **o mayúscula**. |
| `http://web-efs-0.web-efs-interna` | Es el destino. `web-efs-0` identifica la réplica concreta y `web-efs-interna` es el servicio *headless* que le da ese nombre DNS dentro del clúster. |

## Usos Statefullset

| Ejemplo | ¿Para qué sirve el StatefulSet? |
|---|---|
| **Nginx con EFS, como en tu práctica** | `web-efs-0` sirve la página azul y `web-efs-1` sirve la verde. Si borras el Pod azul, su sustituto recupera el nombre `web-efs-0`, monta la misma carpeta y vuelve a servir la página azul. |
| **PostgreSQL con un primario y una réplica** | Cada instancia tiene un nombre estable y su propio volumen de datos. Si Kubernetes reemplaza un Pod, la instancia puede volver a abrir sus ficheros. La replicación entre ambas la configura PostgreSQL o su operador. |
| **Apache Kafka** | Cada *broker* guarda mensajes en disco. Si Kubernetes reemplaza `kafka-1`, el nuevo Pod puede volver a montar el volumen de ese broker y recuperar los mensajes que tenía almacenados. |
| **Servidores de Minecraft** | Imagina dos servidores para clase. `minecraft-0` guarda el mundo del grupo A y `minecraft-1` el del grupo B. Si se recrea uno de los Pods, el grupo puede continuar en su propio mundo. |
