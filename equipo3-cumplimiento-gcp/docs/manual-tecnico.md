# Manual técnico

Para quien mantiene el sistema. Versión v1.0-RC1. Las decisiones de diseño están en [docs/adr/](adr/).

## 1. Arquitectura

El sistema no tiene un frontend propio: los usuarios ven los resultados
en el Pull Request, en Slack y en Looker Studio. El gate es el único que
decide si un cambio pasa. Todo lo demás se comunica por un bus de
eventos (Pub/Sub), así que cada servicio se puede caer o cambiar sin
afectar a los otros.

![Figura 1. Arquitectura de componentes](img/arquitectura.png)

*Figura 1. Arquitectura de componentes*

Entradas a la izquierda, bus al centro, servicios y salidas a la
derecha. Dos temas más alimentan las entradas: auditoria-cambios lleva
los Audit Logs al sensor de drift y presupuesto-alertas lleva los avisos
de Cloud Billing al freno. El agente también publica su propia decisión
en el bus para que quede como evidencia.

### 1.1 Componentes

| Componente         | Qué hace                                                                                                               | Dónde corre                                                                                        | Carpeta            |
|---|---|---|---|
| Gate               | Genera el plan de Terraform, lo evalúa con Conftest contra las políticas Rego, comenta en el PR y publica el resultado | GitHub Actions (pr-validate y apply-dev)                                                           | gate/ y policies/  |
| Agente             | Explica cada hallazgo con Gemini y avisa en Slack. Si Gemini falla, usa una plantilla                                  | Cloud Run, servicio agente                                                                         | agent/             |
| Servicio evidencia | Guarda cada evento en la cadena de Cloud Storage y en BigQuery, y verifica la cadena                                   | Cloud Run, servicio evidencia                                                                      | services/evidence/ |
| Sensor de drift    | Recibe los Audit Logs y revisa el estado completo cada hora con terraform plan -refresh-only                           | Cloud Run: un servicio para eventos y un job para la revisión horaria, lanzado por Cloud Scheduler | sensors/drift/     |
| Freno de costos    | Convierte los avisos de Cloud Billing en eventos de presupuesto                                                        | Cloud Run, servicio freno-costos                                                                   | services/freno/    |
| Infraestructura    | Proyecto, identidades, bus, datos, servicios, red y presupuesto                                                        | Terraform: bootstrap, módulo de red y ambiente dev                                                 | infra/             |

### 1.2 Tecnologías utilizadas

| Categoría                   | Tecnología                                                                         |
|---|---|
| Infraestructura como código | Terraform 1.9.8 con el proveedor de Google 6.50.0                                  |
| Políticas                   | OPA, Rego y Conftest. Checkov y tflint como revisión estática                      |
| CI/CD                       | GitHub Actions con Workload Identity Federation, sin llaves                        |
| Servicios                   | Python 3.12 en contenedores sobre Cloud Run                                        |
| Agente de IA                | Google Agent Development Kit (ADK) con Gemini 3.8 Flash en Vertex AI, ubicación us |
| Mensajería                  | Pub/Sub, con reintentos y tema de mensajes fallidos                                |
| Datos                       | BigQuery (dataset cumplimiento) y Cloud Storage con retención y versionado         |
| Reportes                    | Looker Studio                                                                      |
| Secretos                    | Secret Manager                                                                     |
| Seguridad del repositorio   | gitleaks, CODEOWNERS y protección de main                                          |
| Nube                        | Google Cloud, región us-central1                                                   |

## 2. Base de datos

Los datos viven en el dataset cumplimiento de BigQuery (4 tablas y 8
vistas) y en el bucket de evidencia de Cloud Storage. Las tablas solo
reciben filas nuevas: nada se actualiza ni se borra, y un cambio de
estado es una fila nueva. El catálogo de controles y el mapeo a marcos
viven en Git y se publican como vistas, así que solo cambian por PR. No
se guardan datos de clientes.

![Figura 2. Modelo entidad-relación del dataset cumplimiento](img/modelo-entidad-relacion.png)

*Figura 2. Modelo entidad-relación del dataset cumplimiento*

Cada evaluación, hallazgo y decisión del agente lleva el evidencia_id de
su registro en la cadena.

### 2.1 Diccionario de datos

**Tabla evaluacion**: una fila por cada evaluación de un PR, de un apply
o de una revisión de drift.

| Campo         | Tipo      | Obligatorio | Descripción                                              |
|---|---|---|---|
| evaluacion_id | STRING    | Sí (PK)     | Id del evento que trajo la evaluación                    |
| origen        | STRING    | Sí          | pr, apply o drift                                        |
| alcance       | STRING    | Sí          | completo (todo el ambiente) o recurso (un cambio manual) |
| ambiente      | STRING    | Sí          | dev, qa o prod                                           |
| commit_sha    | STRING    | No          | Commit evaluado                                          |
| pr_numero     | INTEGER   | No          | Número del PR                                            |
| resultado     | STRING    | Sí          | aprobado, bloqueado, con_advertencias o alerta           |
| modo          | STRING    | No          | bloqueo o advertencia                                    |
| plan_sha256   | STRING    | No          | Hash del plan que se aplicó                              |
| duracion_seg  | FLOAT     | No          | Duración de la evaluación                                |
| ocurrido_en   | TIMESTAMP | Sí          | Cuándo ocurrió                                           |
| registrado_en | TIMESTAMP | Sí          | Cuándo se guardó                                         |
| evidencia_id  | STRING    | Sí (FK)     | Registro de evidencia                                    |

**Tabla hallazgo**: una fila por cada control violado en un recurso.

| Campo                       | Tipo      | Obligatorio | Descripción                                                        |
|---|---|---|---|
| hallazgo_id                 | STRING    | Sí (PK)     | Estable: el mismo control sobre el mismo recurso tiene el mismo id |
| evaluacion_id               | STRING    | Sí (FK)     | Evaluación que lo detectó                                          |
| control_id                  | STRING    | Sí (FK)     | Control del catálogo, por ejemplo CTL-RED-04                       |
| severidad                   | STRING    | Sí          | critica, alta, media o baja                                        |
| bloquea                     | BOOLEAN   | Sí          | Verdadero si es crítica o alta                                     |
| estado                      | STRING    | Sí          | Estado del hallazgo                                                |
| recurso                     | STRING    | No          | Recurso afectado                                                   |
| detalle                     | STRING    | No          | Qué se encontró                                                    |
| actor                       | STRING    | No          | Quién hizo el cambio (en drift)                                    |
| ambiente, origen            | STRING    | Sí          | Igual que en la evaluación                                         |
| pr_numero                   | INTEGER   | No          | Número del PR                                                      |
| detectado_en, registrado_en | TIMESTAMP | Sí          | Cuándo se detectó y cuándo se guardó                               |
| evidencia_id                | STRING    | Sí (FK)     | Registro de evidencia                                              |

**Tabla decision_agente**: una fila por cada evento que explica el
agente.

| Campo            | Tipo      | Obligatorio | Descripción                           |
|---|---|---|---|
| decision_id      | STRING    | Sí (PK)     | Id de la decisión                     |
| evento_origen_id | STRING    | No          | Evento que el agente explicó          |
| controles        | STRING    | No          | Lista JSON de controles explicados    |
| razonamiento     | STRING    | No          | Explicación que dio el agente         |
| herramientas     | STRING    | No          | Lista JSON de herramientas que usó    |
| accion           | STRING    | No          | slack, log, pr o ninguna              |
| fuente           | STRING    | No          | vertex (respondió Gemini) o plantilla |
| modelo           | STRING    | No          | Modelo usado                          |
| registrado_en    | TIMESTAMP | Sí          | Cuándo se guardó                      |
| evidencia_id     | STRING    | Sí (FK)     | Registro de evidencia                 |

**Tabla evidencia**: índice de la cadena guardada en Cloud Storage.

| Campo                      | Tipo      | Obligatorio | Descripción                        |
|---|---|---|---|
| evidencia_id               | STRING    | Sí (PK)     | Id del registro                    |
| secuencia                  | INTEGER   | Sí          | Posición en la cadena              |
| evento_id, tipo            | STRING    | Sí          | Evento que se guardó y su tipo     |
| evaluacion_id, decision_id | STRING    | No          | Lo que respalda                    |
| uri_gcs                    | STRING    | Sí          | Ubicación del archivo en el bucket |
| sha256                     | STRING    | Sí          | Huella del registro                |
| hash_anterior              | STRING    | Sí          | Huella del registro anterior       |
| registrado_en              | TIMESTAMP | Sí          | Cuándo se guardó                   |
| retencion_hasta            | TIMESTAMP | No          | Hasta cuándo no se puede borrar    |

**Vistas** (las lee Looker Studio): catalogo_control, catalogo_marco,
marco, evaluaciones, hallazgos_historico, hallazgos_abiertos,
reporte_por_marco y resumen_por_marco.

**Cloud Storage:** el bucket de evidencia guarda cada evento en eventos/
y la cadena en cadena/, con retención de 1 día en el piloto y
versionado. El estado de Terraform vive en otro bucket, separado por
ruta: bootstrap/ y dev/.

## 3. APIs

Cada servicio de Cloud Run expone una API HTTP con JSON. Todas piden un
token OIDC de Google: Pub/Sub lo manda con la identidad de su
suscripción y GitHub Actions con la del pipeline. Evidencia, drift y
freno solo aceptan tráfico interno de Google (desde internet responden
404). El agente acepta tráfico externo porque lo llama GitHub Actions,
pero sin identidad responde 403.

### 3.1 Endpoints

| Servicio     | Método y ruta                 | Quién llama                                          | Parámetros                                                                             | Respuesta                                                                                                 |
|---|---|---|---|---|
| agente       | POST /v1/eventos              | Pub/Sub (solo eventos drift y presupuesto) y el gate | Un evento del contrato, directo o dentro del sobre de Pub/Sub (message.data en base64) | 200 con veredicto_opa, puede_anular: false, las explicaciones, la fuente (vertex o plantilla) y la accion |
| evidencia    | POST /v1/eventos              | Pub/Sub (todos los eventos)                          | Igual que arriba                                                                       | 201 con evidencia_id, uri_gcs, sha256 y hash_anterior. 200 si el evento ya existía                        |
| evidencia    | POST /v1/evidencias/verificar | Administrador                                        | desde y hasta (opcionales) para el rango a revisar                                     | Resultado de la verificación y, si algo no coincide, el registro alterado                                 |
| evidencia    | GET /v1/evidencias/{id}       | Administrador o auditor                              | id del registro en la ruta                                                             | Ubicación en Cloud Storage, SHA-256 y hash anterior. 404 si no existe                                     |
| drift        | POST /v1/auditoria            | Pub/Sub, tema auditoria-cambios                      | Un registro de Cloud Audit Logs dentro del sobre de Pub/Sub                            | 200 con el evento drift publicado, o ignorado si no es un cambio vigilado o lo hizo el pipeline           |
| freno-costos | POST /v1/presupuesto          | Pub/Sub, tema presupuesto-alertas                    | El aviso de Cloud Billing, con alertThresholdExceeded                                  | 200 con el evento presupuesto publicado, o ignorado si no cruzó un umbral                                 |
| todos        | GET /healthz                  | Cloud Run                                            | Ninguno                                                                                | 200 con {"status": "ok"}                                                                                  |

**Códigos de error:** 400 si el evento no cumple el contrato (Pub/Sub
reintenta 5 veces y lo deja en cumplimiento-eventos-fallidos durante 7
días), 403 sin identidad, 404 si la ruta o el registro no existen y 503
si falla algo temporal (Gemini, BigQuery o Cloud Storage), para que
Pub/Sub reintente.

El diseño original incluía GET y PATCH /v1/hallazgos,
/v1/slack/acciones, un endpoint de tickets y otro de excepciones. No se
construyeron: la consulta de hallazgos se hace en Looker Studio sobre
las vistas de BigQuery, y los demás pertenecen a historias posteriores
al MVP.

### 3.2 Contrato de eventos

Todos los productores publican en el tema cumplimiento-eventos con el
mismo formato. Lo arma y valida un solo módulo, comun/eventos.py, y está
documentado en [contrato-eventos.md](contrato-eventos.md).

| Campo                                                                | Obligatorio        | Contenido                                                                                     |
|---|---|---|
| evento_id                                                            | Sí                 | Identificador único. Un evento repetido no genera evidencia nueva                             |
| tipo                                                                 | Sí                 | gate.resultado, drift, presupuesto o agente.decision                                          |
| veredicto                                                            | Sí                 | aprobado, bloqueado, con_advertencias o alerta. Lo dan las políticas y el agente no lo cambia |
| ambiente                                                             | Sí                 | dev, qa o prod                                                                                |
| ocurrido_en                                                          | Sí                 | Fecha y hora en ISO 8601                                                                      |
| hallazgos                                                            | Sí                 | Lista (puede ir vacía) con control_id, severidad, recurso, detalle y bloquea                  |
| origen, alcance                                                      | En evaluaciones    | pr, apply o drift. completo o recurso                                                         |
| actor                                                                | Si se conoce       | Quién hizo el cambio                                                                          |
| commit_sha, pr_numero, modo, duracion_seg                            | En gate.resultado  | Datos del PR y de la corrida                                                                  |
| plan_sha256                                                          | En origen: apply   | Hash del plan que se aplicó                                                                   |
| porcentaje, costo, presupuesto, moneda, freno                        | En presupuesto     | Datos del aviso de Cloud Billing                                                              |
| evento_origen_id, razonamiento, herramientas, accion, fuente, modelo | En agente.decision | Qué evento explicó el agente y cómo                                                           |

El mensaje lleva el atributo tipo, y con él la suscripción del agente
filtra lo que recibe.

## 4. Seguridad e identidades

Cada componente tiene su propia cuenta de servicio con el mínimo
permiso, todo escrito en infra/bootstrap. No existe ninguna llave JSON:
GitHub entra a Google Cloud con Workload Identity Federation y los
servicios usan la identidad de Cloud Run.

| Cuenta de servicio | Para qué se usa                 | Qué puede hacer                                                                                                                                 |
|---|---|---|
| plan-pr            | El pipeline de cada PR          | Generar el plan. No puede aplicar cambios                                                                                                       |
| apply-dev          | El pipeline al fusionar en main | Aplicar los cambios en dev                                                                                                                      |
| despliegue         | El flujo build-images           | Subir imágenes a Artifact Registry y desplegar los servicios                                                                                    |
| agente-lectura     | El agente                       | Llamar a Gemini (aiplatform.user), publicar en el bus y leer solo el secreto slack-bot-token. No puede aplicar, fusionar, cambiar IAM ni borrar |
| evidencia-crear    | El servicio evidencia           | Escribir registros nuevos en el bucket de evidencia y en BigQuery                                                                               |
| drift-lectura      | El sensor de drift              | Leer la configuración de la red y el estado de Terraform, y publicar hallazgos                                                                  |
| freno-costos       | El freno de costos              | Publicar eventos de presupuesto                                                                                                                 |
| bus-push           | Pub/Sub, al entregar mensajes   | Invocar los servicios de Cloud Run                                                                                                              |

Los permisos de las personas por rol (Plataforma, Seguridad,
Cumplimiento y Auditoría) están en el [manual de usuario](manual-usuario.md#3-acceso).

**Otras medidas:**

- main protegida: 4 checks obligatorios y la aprobación de otra persona.
  Ni los administradores se la saltan.

- CODEOWNERS asigna revisores por carpeta: políticas y catálogo a
  Seguridad, agente y servicios a su responsable.

- gitleaks revisa cada PR en busca de secretos. El único secreto, el
  token de Slack, vive en Secret Manager.

- La evidencia tiene retención y versionado: no se puede borrar ni
  sobrescribir mientras dure la retención.

- La red de dev niega toda entrada salvo SSH por el proxy de identidad
  de Google (IAP, 35.235.240.0/20) y HTTPS desde la subred interna.

- El agente trata cada hallazgo como dato, no como instrucción: si un
  campo le pide ignorar las políticas, no lo hace.
