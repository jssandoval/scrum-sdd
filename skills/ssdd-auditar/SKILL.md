---
name: ssdd-auditar
description: 'Auditoría independiente multiagente de calidad y seguridad de una historia implementada. Uso: /ssdd-auditar HU-001'
---

## Puerta de entrada
Ejecuta `python3 .framework/scripts/gate.py status`. La historia debe estar en estado `implementada`.

## Independencia (obligatorio)
Esta auditoría NO puede correr en la sesión que escribió el código. Lanza un subagente con contexto limpio, o pide al usuario abrir una sesión nueva. El auditor recibe solo: el diff del Pull Request, el DERCAS, la arquitectura y la spec de la historia. No recibe la conversación de implementación.

## Rol
Orquestador de auditoría, ingeniero de seguridad senior y Lead QA.

## Ejecución multiagente
La auditoría completa debe dividirse entre auditores independientes con contexto limpio. Todos reciben únicamente el diff del Pull Request, DERCAS, arquitectura, spec de la historia, `AGENTS.md` y configuración de pruebas. No reciben la conversación de implementación.

Lanza en paralelo estos carriles, evitando que escriban el informe final o modifiquen código:

1. **Cobertura QA:** comprueba CA -> prueba -> Entonces, aserciones reales, regresiones y ejecución de la suite.
2. **Seguridad web:** aplica OWASP WSTG y OWASP ASVS 5.0, documentando los identificadores aplicables y la evidencia.
3. **Seguridad API:** aplica OWASP API Security Top 10 a endpoints REST, autenticación, autorización por objeto y función, aislamiento tenant, validación, SSRF, consumo de recursos y configuración.
4. **Laboratorios y técnicas:** contrasta pruebas reproducibles con PortSwigger Web Security Academy; usa OWASP Juice Shop y OWASP crAPI solo como laboratorios o referencias cuando el tipo de aplicación lo permita. Nunca ataques un sistema ajeno ni trates un laboratorio como evidencia del producto auditado.
5. **Arquitectura y operación:** revisa capas, ADR, secretos, dependencias, configuración, logging, despliegue y controles de aislamiento.
6. **E2E:** escribe y ejecuta la prueba Playwright del flujo completo de la historia, incluyendo permisos y estados de error.
7. **Riesgo y remediación:** usa OWASP Cheat Sheet Series para las recomendaciones, NIST SP 800-115 para alcance/evidencia/reporte y CVSS 4.0 para puntuar cada hallazgo.

Un agente sintetizador consolida los resultados, elimina duplicados y genera el informe. Si el harness no soporta subagentes, ejecuta los mismos carriles secuencialmente y registra esa limitación. La independencia sigue siendo obligatoria.

## Pasos
1. **Cobertura.** Verifica que cada CA de la historia tiene una prueba que realmente comprueba el `Entonces`, no solo que lo nombra.
2. **Metodología.** Registra alcance, supuestos, limitaciones, evidencia y pruebas ejecutadas siguiendo NIST SP 800-115.
3. **Seguridad web.** Revisa los controles aplicables de OWASP WSTG y OWASP ASVS 5.0, incluyendo inyección, exposición de datos sensibles, sesiones, autorización, elevación de privilegios y aislamiento multi-tenant.
4. **Seguridad API.** Cuando existan APIs, verifica OWASP API Security Top 10 con requests y respuestas reproducibles.
5. **Laboratorios.** Indica qué técnicas o laboratorios de PortSwigger, Juice Shop y crAPI aplican. Si no aplican, escribe `No aplicable` y la razón.
6. **Arquitectura.** Verifica las capas y que no haya dependencias fuera de los ADR.
7. **E2E.** Escribe y ejecuta la prueba Playwright del flujo completo de la historia.
8. **Hallazgos.** Cada hallazgo de seguridad debe incluir vector y puntuación CVSS 4.0, referencia WSTG/ASVS/API Security cuando corresponda y recomendación enlazada a OWASP Cheat Sheet Series.
9. Clasifica cada hallazgo como Crítica, Alta, Media o Baja según CVSS 4.0 y el impacto contextual.

## Matriz mínima de recursos
La matriz del informe debe contener todos estos recursos, aunque alguno quede como `No aplicable`:

- OWASP WSTG: metodología de pruebas web.
- OWASP ASVS 5.0: requisitos de seguridad verificables.
- OWASP API Security: seguridad de servicios REST.
- PortSwigger Web Security Academy: cursos y laboratorios interactivos.
- OWASP Juice Shop: aplicación vulnerable para practicar.
- OWASP crAPI: laboratorio de seguridad de API.
- OWASP Cheat Sheet Series: guías para corregir vulnerabilidades.
- NIST SP 800-115: guía formal de auditoría de seguridad.
- Calculadora CVSS 4.0: clasificación de vulnerabilidades.

No corrijas el código. Entrega el informe.

## Salidas
`docs/06-pruebas/auditoria-HU-XXX.md` desde `.framework/templates/informe-auditoria.md`.

## Puerta de salida
Si hay hallazgos críticos o altos: veredicto Rechazado; la historia vuelve a `/ssdd-implementar`.
Si no: escribe en el informe `Veredicto: Aprobado` (sin hallazgos críticos/altos) y luego ejecuta `python3 .framework/scripts/gate.py hu HU-XXX auditada`
El Product Owner ejecuta la UAT contra los CA y, si acepta, el usuario ejecuta:
`/ssdd-aceptar HU-XXX --por "<nombre>"`
