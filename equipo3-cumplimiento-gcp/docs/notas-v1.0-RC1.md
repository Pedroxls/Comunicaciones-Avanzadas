# v1.0-RC1

Release Candidate 1 del MVP de cumplimiento regulatorio con Agentic AI y Terraform en GCP. Corre en el proyecto `eq3-cumplimiento-dev-cc01`, ambiente dev.

## Qué trae

- **Gate en cada PR.** Revisa el plan real de Terraform contra 13 controles y bloquea las violaciones críticas o altas. La validación completa de un PR tarda menos de 1 minuto (54 y 58 segundos medidos).
- **Catálogo de 13 controles.** 8 mapeados al CIS Google Cloud Platform Foundation Benchmark v5.0.0 y 5 propios, con 12 políticas en Rego.
- **Módulo de red seguro por defecto**, publicado como `v0.1`.
- **Detección de drift** por evento (Audit Logs) y cada hora. El cambio manual de CP-08 se detectó en 13 segundos, con su autor.
- **Agente con Gemini en Vertex AI** que explica cada hallazgo en el comentario del PR o en Slack. No aprueba, no fusiona y no cambia el veredicto. Acertó en 30 de 30 casos.
- **Evidencia encadenada con SHA-256** en Cloud Storage, con retención, e índice en BigQuery. 176 registros íntegros al 22 de noviembre.
- **Reporte en Looker Studio** de 5 páginas, exportable a PDF y CSV, con acceso por rol dado en Terraform.
- **Presupuesto con alertas** al 50, 90 y 100 %, y costo estimado de Infracost en cada PR.

## Calidad

- 150 pruebas automáticas en verde: 36 de políticas, 112 de Python y 2 del módulo de red.
- 10 de 10 requerimientos obligatorios (Must) y 24 de 24 criterios de aceptación.
- 0 defectos abiertos (16 encontrados y cerrados).

## Documentación

- [Manual de usuario](manual-usuario.md)
- [Manual técnico](manual-tecnico.md)
- [Guía de instalación y despliegue](guia-instalacion.md)
- [Contrato de eventos](contrato-eventos.md) y decisiones de arquitectura en [adr/](adr/)

## Limitaciones conocidas

- La retención de la evidencia es de 1 día en el piloto. En producción será la que pida el marco más estricto (pregunta P-12 al socio).
- El freno de costos solo avisa, no apaga recursos (CR-03).
- El cifrado usa llaves administradas por Google, no propias (CR-01).
- Solo existe el ambiente dev. qa y prod quedan para después del MVP.
- Siguen abiertas las preguntas P-01 (si el agente también sugiere la corrección en el PR) y P-02 (qué marcos son obligatorios además de CIS).
