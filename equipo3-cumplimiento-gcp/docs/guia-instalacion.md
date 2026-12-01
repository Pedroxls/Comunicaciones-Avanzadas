# Guía de instalación y despliegue

Para una persona externa al equipo. Versión v1.0-RC1.

Con esta guía se instala el sistema completo en un proyecto nuevo de Google Cloud. Casi todo lo crea Terraform. A mano solo quedan el proyecto, las cuentas externas y cargar las variables.

## 1. Requisitos

**Herramientas en la computadora de quien instala:**

- git
- gcloud (Google Cloud CLI)
- terraform 1.9.8
- gh (GitHub CLI)
- Python 3.12 (solo para correr las pruebas del agente)

**Cuentas y permisos:**

| Necesitas | Para qué |
|---|---|
| Una cuenta de Google con rol Owner sobre el proyecto | Crear todos los recursos con el bootstrap |
| Una cuenta de facturación activa y permiso para crear presupuestos en ella (Billing Account Costs Manager o Administrator) | El presupuesto con alertas. Sin ese permiso, el bootstrap falla con 403 en google_billing_budget |
| Un repositorio de GitHub con este código y permiso de administrador | Cargar las variables y proteger main |
| Un espacio de Slack donde puedas crear una app | Las alertas del agente |
| Acceso a Looker Studio con la misma cuenta de Google | El reporte |
| Una cuenta en infracost.io (opcional, gratis) | Ver el costo estimado en cada PR |

El monto del presupuesto debe estar en la misma moneda que la cuenta de facturación. Si la cuenta es de México, la moneda es MXN.

## 2. Procedimiento

Los comandos se corren desde la carpeta `equipo3-cumplimiento-gcp/` del repositorio, salvo donde se indica.

### Paso 1. Clonar el repositorio

```sh
git clone https://github.com/Pedroxls/Comunicaciones-Avanzadas.git
cd Comunicaciones-Avanzadas/equipo3-cumplimiento-gcp
```

### Paso 2. Crear el proyecto y ligarlo a la facturación

```sh
gcloud projects create <proyecto>
gcloud billing projects link <proyecto> --billing-account=<000000-000000-000000>
```

### Paso 3. Encender las dos APIs de arranque y las credenciales locales

```sh
gcloud auth login
gcloud services enable serviceusage.googleapis.com cloudresourcemanager.googleapis.com --project <proyecto>
gcloud auth application-default login
gcloud auth application-default set-quota-project <proyecto>
```

El resto de las APIs las enciende Terraform.

### Paso 4. Configurar las variables del bootstrap

```sh
cd infra/bootstrap
cp terraform.tfvars.example terraform.tfvars
```

En `terraform.tfvars` se llenan `project_id`, `billing_account`, `budget_amount_usd` (el monto, en la moneda de la cuenta) y `budget_currency`. También van las listas de acceso por rol, por ejemplo `miembros_cumplimiento = ["user:correo@dominio"]`. Este archivo tiene datos privados y nunca se sube al repositorio: Git lo ignora.

### Paso 5. Aplicar el bootstrap

```sh
terraform init
terraform apply
```

Crea unos 106 recursos: identidades sin llaves, presupuesto con alertas, buckets de estado y de evidencia, el bus, BigQuery con sus tablas y vistas, Artifact Registry, los 4 servicios de Cloud Run, el job de drift y el envío de Audit Logs. Es el equivalente a las migraciones de una base de datos: las tablas y vistas las crea Terraform. Si el primer apply falla porque una API recién encendida no responde, se vuelve a correr.

Después se borra la red default que Google crea en todo proyecto nuevo (control CTL-RED-03):

```sh
sh ../modules/network/scripts/delete_default_network.sh <proyecto>
```

Para guardar el estado en el bucket y no en la computadora, se crea `infra/bootstrap/backend_override.tf` (Git lo ignora) con el bucket `<proyecto>-tfstate` y el prefijo `bootstrap`, y se corre `terraform init -migrate-state`.

### Paso 6. Cargar las variables en GitHub

```sh
gh variable set GCP_PROJECT_ID   --body "$(terraform output -raw gcp_project_id)"
gh variable set GCP_WIF_PROVIDER --body "$(terraform output -raw gcp_wif_provider)"
gh variable set GCP_PLAN_SA      --body "$(terraform output -raw gcp_plan_sa)"
gh variable set GCP_APPLY_SA     --body "$(terraform output -raw gcp_apply_sa)"
gh variable set GCP_DEPLOY_SA    --body "$(terraform output -raw gcp_deploy_sa)"
gh variable set AGENTE_URL       --body "$(terraform output -raw agente_url)"
gh secret set INFRACOST_API_KEY  # opcional
```

Opcionales: `MODO_POLITICAS=advertencia` para reportar sin bloquear (sin ella el modo es bloqueo) y `GCP_REGION` si la región no es us-central1.

### Paso 7. Proteger la rama main

Desde la raíz del repositorio, con una cuenta de administrador:

```sh
sh equipo3-cumplimiento-gcp/scripts/configurar_github.sh
```

Exige los 4 checks y una aprobación, incluso para los administradores.

### Paso 8. Primer despliegue

```sh
gh workflow run build-images.yml
gh workflow run apply-dev.yml
```

El primero construye las 4 imágenes y despliega los servicios. El segundo aplica la red de dev. Desde aquí corren solos en cada merge a main. Ya funcionan el gate, el drift y la evidencia. El agente explica con la plantilla hasta los pasos 9 y 10.

### Paso 9. Conectar Slack

1. En api.slack.com, crear una app con el permiso `chat:write`, instalarla en el espacio de trabajo e invitar al bot al canal #cumplimiento-alertas.
2. Cargar el token del bot en Secret Manager, sin pasarlo por el repositorio:

   ```sh
   printf '%s' "xoxb-..." | gcloud secrets versions add slack-bot-token --data-file=- --project <proyecto>
   ```

3. En `terraform.tfvars`, poner `slack_habilitado = true` y volver a correr `terraform apply`.

### Paso 10. Activar Gemini

No hace falta una llave: Vertex AI usa la identidad del agente. Primero se corren los 30 casos de prueba:

```sh
python3 -m pip install -r agent/requirements.txt
cd agent
USE_VERTEX=1 GOOGLE_GENAI_USE_VERTEXAI=TRUE \
GOOGLE_CLOUD_PROJECT=<proyecto> GOOGLE_CLOUD_LOCATION=us \
PYTHONPATH=..:. python3 -m cumplimiento.evaluar
```

Pasa si la salida trae `"fuentes": {"vertex": 30}` y menos de 10 % de fallidos. Después, en `terraform.tfvars`, poner `usar_vertex = true` y `vertex_location = "us"`, y volver a aplicar el bootstrap. El modelo no existe en us-central1: por eso la ubicación es us.

### Paso 11. Armar el reporte en Looker Studio

1. Crear un informe con una fuente por vista del dataset cumplimiento: resumen_por_marco, reporte_por_marco, hallazgos_abiertos, hallazgos_historico y evaluaciones.
2. En cada fuente, dejar **Credenciales de los datos** en **Credenciales del lector**. Así cada persona ve solo lo que su rol permite.
3. Compartir el informe como lector con las personas de Cumplimiento y Auditoría. Nunca con una liga abierta.

## 3. Verificación

La instalación está completa cuando pasan estas cinco pruebas, en este orden:

| Prueba | Cómo | Resultado esperado |
|---|---|---|
| El gate bloquea | Abrir un PR que agregue una regla de firewall con el puerto 23 abierto a 0.0.0.0/0 | El check cumplimiento falla con CTL-RED-04 y GitHub no deja fusionar. Cerrar el PR sin fusionar |
| La evidencia se guarda | Revisar la tabla cumplimiento.evaluacion en BigQuery y la carpeta cadena/ del bucket de evidencia | Una fila nueva y un registro nuevo en la cadena |
| El drift se detecta | Cambiar a mano en la consola el rango de una regla de firewall de dev, y después regresarlo | Una alerta en #cumplimiento-alertas con quién y cuándo |
| La evidencia no se borra | Intentar borrar un registro reciente de cadena/ con su generación (`gcloud storage rm "gs://...#<generación>"`) | Error 403 por la retención. No usar rm sin la generación: con el versionado eso solo esconde el registro |
| El acceso por rol funciona | Abrir el informe con una cuenta de la lista y con una que no esté | La primera ve los datos y la segunda no |

## 4. Problemas comunes

| Síntoma | Causa | Solución |
|---|---|---|
| El bootstrap falla con 403 en google_billing_budget | Falta permiso sobre la cuenta de facturación | Pedir el rol Billing Account Costs Manager a quien administra la cuenta |
| El presupuesto falla con error 400 | La moneda no coincide con la de la cuenta | Poner `budget_currency = "MXN"` (o la moneda de la cuenta) |
| El primer apply falla con una API recién encendida | La API todavía no responde | Esperar un minuto y volver a correr `terraform apply` |
| Los scripts fallan en Windows | Fin de línea CRLF | Clonar de nuevo: .gitattributes fuerza LF |
| El agente siempre responde con la plantilla | Vertex AI no responde en la ubicación elegida | Usar `vertex_location = "us"`, o global como respaldo |
| El reporte no muestra datos nuevos | Caché de Looker Studio | Menú del informe para actualizar los datos |
| Una cuenta con rol no ve datos | La fuente usa las credenciales del propietario o el rol no se aplicó | Revisar que la fuente use las credenciales del lector y volver a aplicar el bootstrap |

## 5. Desinstalar

Al terminar, quitar los accesos de las listas por rol y volver a aplicar, revocar el token de Slack en api.slack.com y cerrar el proyecto con `gcloud projects delete <proyecto>`. La evidencia con retención activa no se puede borrar antes de que venza.
