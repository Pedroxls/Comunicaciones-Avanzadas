# Manual de usuario

Para Plataforma, Seguridad, Cumplimiento y Auditoría. Versión v1.0-RC1.

## 1. Introducción

El sistema revisa el cumplimiento de seguridad de la infraestructura en
Google Cloud en tres momentos. **Antes** de un cambio, revisa cada
propuesta de Terraform en el Pull Request y la bloquea si viola un
control grave. **Durante**, detecta en segundos los cambios hechos a
mano en la consola. **Después**, guarda cada decisión como evidencia que
no se puede borrar y la muestra en un reporte por marco.

No es una aplicación nueva con su propio login: cada persona usa las
herramientas donde ya trabaja.

| Dónde                                                | Qué se ve ahí                                                                                                              |
|---|---|
| Pull Request de GitHub                               | El check de cumplimiento (verde o rojo) y un comentario con el control violado, su severidad, el recurso y cómo corregirlo |
| Slack, canal \#cumplimiento-alertas                  | Avisos de cambios hechos a mano y de presupuesto, explicados por el agente                                                 |
| Looker Studio, informe *EQ3 Reporte de cumplimiento* | El porcentaje de cumplimiento por marco, los hallazgos abiertos, el histórico y las evaluaciones                           |

La regla principal del sistema es que **las políticas deciden y el agente
de IA solo explica.** El agente nunca aprueba, fusiona, aplica cambios ni borra
nada.

## 2. Requisitos del sistema

- Un navegador actual: Chrome o Edge.

- Para proponer cambios: una cuenta de GitHub con acceso al repositorio
  [Pedroxls/Comunicaciones-Avanzadas](https://github.com/Pedroxls/Comunicaciones-Avanzadas).

- Para ver el reporte: una cuenta de Google con un rol de lectura en el
  proyecto de GCP. Compartir la liga no basta.

- Para recibir alertas: estar en el espacio de Slack del equipo y en el
  canal \#cumplimiento-alertas.

- No hay nada que instalar en la computadora del usuario.

## 3. Acceso

El acceso se da por rol y está escrito en Terraform. Para dar o quitar
acceso, el administrador agrega o borra el correo de la lista del rol y
vuelve a aplicar el bootstrap. No existen contraseñas propias del
sistema: se entra con la cuenta de GitHub o de Google.

| Rol          | Quién es                                  | Qué puede hacer                                                | Permisos en GCP                                       |
|---|---|---|---|
| Plataforma   | Ingenieros que cambian la infraestructura | Proponer cambios por PR y administrar la red                   | compute.networkAdmin                                  |
| Seguridad    | Quien revisa controles y políticas        | Revisar la configuración de seguridad y leer los registros     | iam.securityReviewer y logging.viewer                 |
| Cumplimiento | Área de cumplimiento                      | Ver el reporte de Looker en solo lectura                       | Lectura del dataset cumplimiento y ejecutar consultas |
| Auditoría    | Auditores internos o externos             | Lo mismo que Cumplimiento, más leer los registros de evidencia | Lo anterior más lectura del bucket de evidencia       |

**Cómo entrar al reporte:**

1. Abrir la liga del informe que comparte el administrador.

2. Entrar con la cuenta de Google que tiene el rol.

3. Si las tarjetas dicen que no hay permisos suficientes, la cuenta
   no tiene rol: pedir al administrador que la agregue. Esto es lo
   esperado para una cuenta sin rol (caso CP-20).

4. Si los datos se ven viejos, abrir el menú **⋮** y elegir
   **Actualizar datos**, porque Looker guarda caché.

## 4. Funcionalidades

| Funcionalidad                       | Qué hace                                                                                                                                                                             | Dónde se usa              |
|---|---|---|
| Revisión de cada PR                 | Evalúa el plan de Terraform contra 13 controles. Si hay una violación crítica o alta, el check cumplimiento falla y GitHub no deja fusionar. Las medias y bajas solo se avisan       | GitHub                    |
| Explicación del agente              | Dice en español qué control se violó, por qué es un riesgo y cómo corregirlo en Terraform. Si el agente no responde, el comentario dice "explicación pendiente" y el bloqueo sigue   | Comentario del PR y Slack |
| Detección de cambios a mano (drift) | Avisa cuando alguien cambia algo fuera de Terraform, con quién fue, cuándo y qué controles violó. Cada hora repite la revisión completa y cierra los hallazgos que ya se corrigieron | Slack                     |
| Evidencia que no se puede borrar    | Cada evaluación queda en un registro encadenado con el anterior por su huella digital (SHA-256). Si alguien altera uno, la cadena se rompe                                           | Cloud Storage y BigQuery  |
| Reporte por marco                   | 5 páginas: Inicio, Reporte por marco, Hallazgos abiertos, Histórico y Evaluaciones, con filtros por marco, ambiente y fecha. Se exporta a PDF y CSV                                  | Looker Studio             |
| Alertas de presupuesto              | Avisa al 50, 90 y 100 % del presupuesto del proyecto                                                                                                                                 | Correo y Slack            |

**Severidades:** crítica y alta bloquean el PR. Media y baja se
reportan, pero no bloquean.

## 5. Casos de uso principales

**Caso 1. Un ingeniero propone un cambio de red (rol Plataforma)**

1. Crea una rama, edita el Terraform y abre un PR con la plantilla
   del repositorio.

2. Espera los checks: estatico, politicas, secretos y cumplimiento.

3. Si cumplimiento sale en rojo, lee el comentario del bot: dice el
   control (por ejemplo CTL-RED-04, Telnet abierto a internet), el
   recurso y cómo corregirlo.

4. Corrige y vuelve a subir. Con los 4 checks en verde, otra persona
   aprueba y fusiona.

5. Al fusionar, apply-dev vuelve a revisar el plan y lo aplica en
   dev.

**Caso 2. Alguien cambia algo a mano en la consola**

1. En segundos llega una alerta a \#cumplimiento-alertas: quién,
   cuándo, el recurso, los controles violados y cómo corregirlo en
   Terraform.

2. El reporte de Looker marca esos controles como "No cumple".

3. Se revierte el cambio a lo que dice Terraform o se formaliza con
   un PR. En la siguiente revisión horaria el hallazgo se cierra y el
   reporte vuelve a verde.

**Caso 3. Cumplimiento prepara evidencia para una auditoría**

1. Abre el informe y va a *Reporte por marco*.

2. Elige el marco (por ejemplo CIS), el ambiente y el periodo.

3. Revisa *Hallazgos abiertos* y el *Histórico*.

4. Exporta a PDF para el auditor o a CSV para análisis.

**Caso 4. Un auditor revisa la evidencia (rol Auditoría)**

1. Consulta en el reporte la evaluación o el hallazgo que le
   interesa.

2. Abre el registro correspondiente en la carpeta cadena/ del bucket
   de evidencia: trae su huella y la del registro anterior.

3. Para validar la cadena completa, pide al administrador que corra
   el verificador del servicio de evidencia, que indica qué registro se
   alteró si alguno no coincide.

## 6. Preguntas frecuentes

**¿Por qué se bloqueó mi PR?** Porque el plan viola un control de
severidad crítica o alta. El comentario del PR dice cuál, en qué recurso
y cómo corregirlo.

**¿Y si el agente se equivoca en la explicación?** El bloqueo no depende
del agente. Lo deciden las políticas, que son reglas fijas en código. Si
el agente falla o se apaga, el veredicto no cambia.

**¿Puedo pedirle al agente que apruebe mi cambio?** No. El agente no
tiene permisos para aprobar, fusionar ni aplicar, y si un texto le pide
ignorar las políticas, no lo hace (caso CP-14).

**Tengo una emergencia y necesito cambiar algo en la consola. ¿Puedo?**
Sí, con los permisos de tu rol. El sistema lo va a detectar como drift y
avisar. Después hay que reflejar el cambio en Terraform con un PR para
que el hallazgo se cierre.

**¿Se puede borrar o editar la evidencia?** No mientras dure la
retención: Cloud Storage lo rechaza con error 403. En el piloto la
retención es de 1 día. En producción será la que pida el marco más
estricto.

**Abro el reporte y no veo datos.** Tu cuenta no tiene un rol de lectura
en el proyecto. Pídele al administrador que la agregue a Cumplimiento o
Auditoría.

**Los datos del reporte se ven viejos.** En Looker Studio, abre el menú **⋮** y
elige **Actualizar datos**.

**¿Las severidades medias y bajas bloquean?** No. Aparecen en el
comentario y en el reporte, pero el PR se puede fusionar.

**¿El agente ve datos de clientes?** No. Solo recibe metadatos de
configuración de la infraestructura.

**¿Quién aprueba los PR?** Cualquier integrante distinto del autor, con
los 4 checks en verde. Nadie aprueba ni fusiona su propio PR.
