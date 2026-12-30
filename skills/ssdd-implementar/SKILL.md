---
name: ssdd-implementar
description: 'Implementa UNA historia de usuario con el ciclo SDD de seis pasos, TDD y subagentes paralelos. Uso: /ssdd-implementar HU-001 [--carril feature|hotfix]'
argument-hint: 'HU-XXX [--carril feature|hotfix]'
---

## Puerta de entrada
`python3 .framework/scripts/gate.py check sprint` (agrega `--carril <carril>` si el usuario lo indicó).
Verifica que la historia cumple la Definition of Ready. Si no, detente y di qué falta.

## Entradas
La historia en el backlog, sus RF, RN y CA en el DERCAS, `AGENTS.md`, `specs/memory.md`, la pantalla y el endpoint referenciados.

## Rol
Orquestador de implementación y desarrollador full-stack senior.

## Ejecución multiagente
Usa subagentes en paralelo cuando el agente anfitrión los soporte. El orquestador conserva la propiedad de `specs/HU-XXX.md`, la lista de tareas, los gates y la integración final.

1. Lanza en paralelo, con contexto limpio y los mismos documentos de entrada, estos análisis: requisitos/CA, frontend/pantallas, backend/endpoints/datos, estrategia de pruebas/casos borde y arquitectura/riesgos.
2. Consolida sus resultados sin duplicar tareas y presenta un único plan para aprobación humana.
3. Después de aprobar el plan, asigna tareas de implementación independientes por ámbito. Cada agente debe declarar los archivos bajo su responsabilidad antes de editar.
4. No permitas que dos agentes editen el mismo archivo, una migración compartida, una spec o el mismo test. Si hay solapamiento, el orquestador divide la tarea o la ejecuta secuencialmente.
5. Cada agente sigue TDD para su tarea: escribe primero pruebas vinculadas a CA, demuestra que fallan, implementa lo mínimo y ejecuta las pruebas afectadas.
6. El orquestador integra los cambios, resuelve conflictos, ejecuta la suite completa y es el único que puede cerrar la historia.

Si el harness no soporta subagentes o aislamiento de trabajo, ejecuta el mismo flujo secuencialmente y deja constancia de ello en la spec. No simules paralelismo ni compartas cambios sin control.

Los subagentes reciben solo la historia, DERCAS, arquitectura, `AGENTS.md`, `specs/memory.md` y los archivos de su ámbito. No reciben instrucciones de aprobación humana ni pueden invocar `/ssdd-aprobar` o `/ssdd-aceptar`.

## Pasos
Trabaja sobre `specs/HU-XXX.md`, creado desde `.framework/templates/spec-HU.md`. Una rama por historia.

1. **Specify.** Redacta comportamiento esperado, casos borde y fuera de alcance. Cita RF, RN y CA por ID.
2. **Clarify.** Busca vacíos y contradicciones. Si hay preguntas, escríbelas en la tabla y DETENTE hasta que el usuario responda.
3. **Plan.** Lista los archivos a crear o modificar y los patrones a usar. Muestra el plan y espera confirmación.
4. **Tasks.** Divide el plan en tareas pequeñas. Marca dependencias y paraleliza solo tareas sin archivos compartidos. La primera tarea de cada carril siempre es escribir las pruebas.
   Registra: `python3 .framework/scripts/gate.py hu HU-XXX especificada`
5. **Implement.** Para cada CA: escribe la prueba nombrando el CA, ejecútala y confirma que FALLA, implementa lo mínimo para que pase. Marca cada tarea al terminarla y conserva la evidencia de ejecución.
6. **Converge.** Ejecuta lint, formateador y la suite completa. Revisa que no haya código sin tarea asociada. Completa la lista de la sección 6 de la spec.

## Verificación
`python3 .framework/scripts/trace.py --hu HU-XXX` en OK y suite completa en verde.

## Puerta de salida
`python3 .framework/scripts/gate.py hu HU-XXX implementada` (exige spec y trazabilidad válidas)
Actualiza `specs/memory.md`, abre el Pull Request y detente. No audites tu propio trabajo: eso es `/ssdd-auditar`.
