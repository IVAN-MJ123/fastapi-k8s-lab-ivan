# 🐳 Laboratorio: Despliegue de Microservicios en Kubernetes con Minikube



**Autor:** Iván  

**Fecha:** 15 de Febrero de 2026  

**Entorno:** Linux Mint 22.3 (4GB RAM) + Minikube v1.38.0 + Docker  

**Repositorio:** [https://github.com/IVAN-MJ123/fastapi-k8s-lab-ivan.git](https://github.com/IVAN-MJ123/fastapi-k8s-lab-ivan.git)



---



## 📌 Tabla de Contenidos

- [🎯 Objetivo del Laboratorio](#-objetivo-del-laboratorio)

- [🏗️ Arquitectura del Sistema](#️-arquitectura-del-sistema)

- [⚙️ Requisitos Previos](#️-requisitos-previos)

- [🚀 Despliegue Paso a Paso](#-despliegue-paso-a-paso)

- [🐛 Problemas Encontrados y Soluciones](#-problemas-encontrados-y-soluciones)

- [🛡️ Pruebas de Resiliencia](#️-pruebas-de-resiliencia)

- [✅ Resultados y Verificación](#-resultados-y-verificación)

- [📚 Conclusión y Aprendizajes](#-conclusión-y-aprendizajes)



---



## 🎯 Objetivo del Laboratorio

Desplegar una arquitectura de microservicios compuesta por:

- **FastAPI** (API stateless)

- **Redis** (caché para contador de visitas)

- **PostgreSQL** (base de datos persistente)

- **Nginx** (balanceador de carga)



El despliegue se realiza en un clúster local de Kubernetes usando Minikube, demostrando la **resiliencia del sistema** ante fallos simulados mediante:

- Auto-recuperación de pods eliminados.

- Escalamiento controlado a 0 réplicas.

- Restauración del servicio sin pérdida de datos.



---



## 🏗️ Arquitectura del Sistema



```text

                ┌─────────────────────────────────────┐

                │         CLIENTE EXTERNO             │

                │      (Navegador / curl)             │

                └────────────────┬────────────────────┘

                                 │

                                 ▼

                ┌─────────────────────────────────────┐

                │         NGINX (Service)             │

                │      Balanceador de Carga           │

                │        NodePort: 30614              │

                └────────────────┬────────────────────┘

                                 │

                ┌─────────────────────────────────────┐

                ▼                                     ▼

    ┌───────────────────────┐              ┌───────────────────────┐

    │   FastAPI Réplica 1   │              │   FastAPI Réplica 2   │

    │       (Pod)           │              │       (Pod)           │

    └──────────┬────────────┘              └──────────┬────────────┘

               │                                      │

               └────────────────┬─────────────────────┘

                                │

                ┌───────────────┴────────────────┐

                ▼                                ▼

    ┌───────────────────────┐        ┌───────────────────────┐

    │       REDIS           │        │     POSTGRESQL        │

    │       (Pod)           │        │       (Pod)           │

    │    Contador hits      │        │   Datos persistentes  │

    └───────────────────────┘        └───────────────────────┘

```



### Endpoints de la API



| Endpoint | Método | Descripción |

|----------|--------|-------------|

| `/` | GET | Retorna mensaje y contador de visitas almacenado en Redis |

| `/db` | GET | Verifica la conexión con PostgreSQL |



---



## ⚙️ Requisitos Previos



| Herramienta | Versión | Comprobación |

|-------------|---------|--------------|

| Minikube | v1.38.0 | `minikube version` |

| kubectl | v1.35.1 | `kubectl version --client` |

| Docker | 29.2.0 | `docker --version` |

| Git | - | `git --version` |



---



## 🚀 Despliegue Paso a Paso



### 1. Clonar el repositorio base

```bash

git clone [https://github.com/jaiderreyes/fastapi-k8s-app.git](https://github.com/jaiderreyes/fastapi-k8s-app.git)

cd fastapi-k8s-app

```



### 2. Iniciar Minikube

Debido a las limitaciones de hardware (4GB RAM totales), se asignaron 1800MB a Minikube:

```bash

minikube start --driver=docker --memory=1800 --cpus=2

```

*Nota: Se recibió una advertencia de memoria insuficiente, pero el cluster inició correctamente.*



**Verificación:**

```bash

kubectl get nodes

# NAME       STATUS   ROLES           AGE   VERSION

# minikube   Ready    control-plane   2m    v1.35.0

```



### 3. Conectar Docker con el runtime de Minikube

Este paso es **CRUCIAL** para que la imagen que construyamos esté disponible para Kubernetes.

```bash

eval $(minikube docker-env)

```



### 4. Construir la imagen de FastAPI

```bash

docker build -t fastapi-app:latest .

```

*Explicación: `eval $(minikube docker-env)` redirige el cliente Docker local al demonio Docker que corre dentro de Minikube.*



### 5. Desplegar todos los servicios

```bash

kubectl apply -f k8s/

```

**Salida esperada:**

```text

service/fastapi-app created

deployment.apps/fastapi-app created

configmap/nginx-config created

service/nginx created

deployment.apps/nginx created

persistentvolumeclaim/postgres-pvc created

service/postgres created

deployment.apps/postgres created

service/redis created

deployment.apps/redis created

```



---



## 🐛 Problemas Encontrados y Soluciones



### 🔴 Problema: ImagePullBackOff en pods de FastAPI



**Síntoma inicial:**

```bash

kubectl get pods -w

# fastapi-app-6959749dfc-f58tx   0/1     ImagePullBackOff

```



**🔍 Diagnóstico:**

Al ejecutar `kubectl describe pod`, el evento mostraba:

> Failed to pull image "fastapi-app:latest": pull access denied for fastapi-app, repository does not exist or may require 'docker login'



**📌 Causa Raíz:**

Kubernetes intentaba descargar la imagen `fastapi-app:latest` desde **Docker Hub** (donde no existe) en lugar de usar la imagen local construida en Minikube. Por defecto, `imagePullPolicy` es `Always` para imágenes con tag `latest`.



**✅ Solución Aplicada:**

Configurar la política de descarga a `Never` para forzar el uso de la imagen local.



Opción 1 (Patch directo):

```bash

kubectl patch deployment fastapi-app -p \

  '{"spec":{"template":{"spec":{"containers":[{"name":"fastapi-app","imagePullPolicy":"Never"}]}}}}'

```



Opción 2 (YAML):

```yaml

# En k8s/app.yaml

image: fastapi-app:latest

imagePullPolicy: Never

```



**📊 Resultado Final:**

```bash

kubectl get pods

# Todos los pods en estado Running (1/1)

```



---



## 🛡️ Pruebas de Resiliencia



### Prueba 1: Caída inesperada de NGINX (Auto-recuperación)



**1. Obtener URL de acceso:**

```bash

minikube service nginx --url

# [http://192.168.49.2:30614](http://192.168.49.2:30614)

```



**2. Verificar funcionamiento inicial:**

```bash

curl [http://192.168.49.2:30614/](http://192.168.49.2:30614/)

# {"message":"Hello World","hits":7}

```



**3. Simular fallo eliminando el pod de NGINX:**

```bash

kubectl delete pod -l app=nginx

```



**4. Monitorear auto-recuperación:**

```bash

kubectl get pods -l app=nginx -w

# nginx-5bbdd4445d-flhdj   Terminating

# nginx-5bbdd4445d-6xtv7   0/1     ContainerCreating

# nginx-5bbdd4445d-6xtv7   1/1     Running

```

⏱️ **Tiempo total de recuperación:** ~7 segundos.



**5. Verificar servicio:**

```bash

curl [http://192.168.49.2:30614/](http://192.168.49.2:30614/)

# {"message":"Hello World","hits":8}

```

✅ **Resultado:** El contador aumentó a 8, demostrando que la API, Redis y PostgreSQL siguen operativos.



---



### Prueba 2: Mantenimiento controlado (Escalamiento a 0 réplicas)



**1. Escalar NGINX a 0:**

```bash

kubectl scale deployment nginx --replicas=0

```



**2. Verificar caída:**

```bash

curl [http://192.168.49.2:30614/](http://192.168.49.2:30614/)

# curl: (7) Failed to connect... Connection refused

```



**3. Restaurar el servicio:**

```bash

kubectl scale deployment nginx --replicas=1

```



**4. Verificar restauración:**

```bash

curl [http://192.168.49.2:30614/](http://192.168.49.2:30614/)

# {"message":"Hello World","hits":9}

curl [http://192.168.49.2:30614/db](http://192.168.49.2:30614/db)

# {"db":"ok"}

```

✅ **Resultado:** El servicio se restauró completamente y los datos persistieron.



---



## ✅ Resultados y Verificación



### Estado final del cluster

```bash

kubectl get pods

```

```text

NAME                          READY   STATUS    RESTARTS   AGE

fastapi-app-fccc757b6-6277x   1/1     Running   0          15m

fastapi-app-fccc757b6-dkhz7   1/1     Running   0          15m

fastapi-app-fccc757b6-m8vb8   1/1     Running   0          15m

nginx-5bbdd4445d-abc12        1/1     Running   0          3m

postgres-7549d89b68-nmvwf     1/1     Running   0          25m

redis-68bbc94689-hfn2x        1/1     Running   0          25m

```



### Endpoints funcionando



| Endpoint | Respuesta | Estado |

|---|---|---|

| `http://192.168.49.2:30614/` | `{"message":"Hello World","hits":9}` | ✅ |

| `http://192.168.49.2:30614/db` | `{"db":"ok"}` | ✅ |



---



## 📚 Conclusión y Aprendizajes



### Lo que se demostró

| Concepto | Evidencia |

|---|---|

| **Despliegue de microservicios** | 6 pods funcionando (3 FastAPI, 1 Nginx, 1 Postgres, 1 Redis) |

| **Comunicación entre servicios** | FastAPI conecta exitosamente a Redis y PostgreSQL |

| **Balanceo de carga** | Nginx distribuye tráfico entre 3 réplicas de FastAPI |

| **Auto-recuperación** | Kubernetes recreó el pod de Nginx eliminado en ~7 segundos |

| **Mantenimiento controlado** | Se escaló Nginx a 0 y luego a 1 sin pérdida de datos |

| **Persistencia** | El contador en Redis aumentó consistentemente (7 → 8 → 9) |



### Lecciones técnicas aprendidas

1. **`imagePullPolicy: Never`** es necesario en entornos locales cuando se usan imágenes construidas manualmente, especialmente con tag `latest`.

2. **`eval $(minikube docker-env)`** es fundamental para construir imágenes en el runtime correcto de Kubernetes.

3. Los **Deployments** de Kubernetes garantizan auto-recuperación manteniendo el número deseado de réplicas.

4. La **memoria es crítica** en entornos con recursos limitados (4GB RAM requiere ajustes finos).
