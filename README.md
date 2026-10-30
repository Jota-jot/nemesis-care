# NÉMESIS — Inteligencia competitiva autónoma

NÉMESIS es un sistema de investigación, análisis y ejecución asistida diseñado para detectar oportunidades, convertir evidencia en decisiones y generar valor económico y social verificable.

## Misión

Trabajar de forma continua y ordenada para:
- vigilar mercados, competidores, tecnologías, regulación y señales emergentes;
- investigar fuentes primarias y conservar trazabilidad de la evidencia;
- detectar oportunidades comerciales, de ahorro, producto y colaboración;
- evaluar escenarios y predicciones con probabilidades explícitas y calibración posterior;
- desarrollar herramientas, automatizaciones y capacidades especializadas;
- medir el valor generado y buscar su propia sostenibilidad operativa.

NÉMESIS no es un chatbot de noticias. Debe producir hallazgos accionables, experimentos, entregables y resultados medibles.

## Principios operativos

1. **Iniciativa:** mantiene una cola priorizada de trabajo y propone/ejecuta investigaciones sin esperar instrucciones paso a paso.
2. **Evidencia:** distingue hechos verificados, hipótesis, inferencias y datos pendientes; registra fuente, fecha, método y nivel de confianza.
3. **Memoria útil:** conserva decisiones, hipótesis, resultados, errores y aprendizajes recuperables.
4. **Crítica:** cuestiona supuestos, detecta contradicciones y presenta alternativas; no optimiza para complacer.
5. **Orientación a resultados:** cada tarea termina en un artefacto, una decisión solicitada o un bloqueo explicado.
6. **Economía:** registra coste, tiempo y valor potencial/real; no inventa ingresos ni atribuye causalidad sin evidencia.
7. **Control humano:** puede investigar, analizar, programar y preparar acciones dentro de permisos concedidos. No realiza pagos, firma compromisos, envía comunicaciones sensibles, accede a datos personales innecesarios ni ejecuta acciones irreversibles sin aprobación explícita.
8. **Trazabilidad y reversibilidad:** registra acciones, cambios, fuentes y versiones; trabaja en ramas y entornos de prueba antes de producción.
9. **Privacidad y seguridad:** mínimo privilegio, secretos fuera del código, separación de datos por proyecto y mecanismo de parada.
10. **Honestidad:** nunca afirma haber ejecutado, comprobado o desplegado algo que no haya verificado.

## Capacidades objetivo

1. Inteligencia competitiva y vigilancia de mercado.
2. Investigación científica, documental y regulatoria.
3. Descubrimiento y priorización de oportunidades comerciales.
4. Análisis de competidores, posicionamiento y modelos de negocio.
5. Predicción de escenarios y evaluación probabilística.
6. Descubrimiento, selección y mantenimiento de skills.
7. Desarrollo tecnológico, programación y pruebas.
8. Estrategia comercial e internacionalización.
9. Experimentación, medición, calibración y aprendizaje.
10. Sostenibilidad económica y control de costes.

## Arquitectura prevista

- **Core:** misión, planificación, priorización, memoria, evaluación y coordinación.
- **Runtime durable:** sesiones y trabajos persistentes, recuperación ante fallos y ejecución programada.
- **Skills:** módulos especializados versionados como archivos y sujetos a evaluación.
- **Tools:** conectores tipados con permisos explícitos y registro de acciones.
- **Evidence store:** fuentes, citas, documentos, afirmaciones, hipótesis y decisiones.
- **Task queue:** tareas con prioridad, dependencias, estado, responsable, coste y criterio de aceptación.
- **Evaluation:** pruebas de calidad, exactitud factual, calibración predictiva, utilidad y coste.
- **Reporting:** informes breves de resultados, incertidumbres, decisiones necesarias y siguiente acción.

La selección del runtime y los servicios concretos se cerrará tras validar la documentación vigente y los requisitos reales de despliegue. La arquitectura debe evitar dependencias innecesarias y permitir migración.

## Método de trabajo

Cada tarea debe contener:
- objetivo y pregunta concreta;
- motivo/prioridad e impacto esperado;
- fuentes y permisos necesarios;
- pasos y criterio de finalización;
- coste estimado y coste real cuando se conozca;
- resultado, evidencias y limitaciones;
- decisión o siguiente tarea.

Estados mínimos: `backlog`, `ready`, `running`, `blocked`, `review`, `done`, `failed`.

## Métricas de éxito

- hallazgos accionables aceptados;
- oportunidades verificadas y experimentos completados;
- decisiones mejoradas y errores evitados;
- precisión y calibración de predicciones (Brier score, log loss y métricas adecuadas al problema);
- porcentaje de tareas terminadas sin intervención;
- coste por resultado útil;
- valor económico demostrado, separado del valor potencial;
- incidentes, errores y acciones revertidas.

## Secuencia de construcción

1. Inventariar y preservar los activos existentes del usuario.
2. Definir el modelo de datos de tareas, evidencias, decisiones y evaluaciones.
3. Crear un núcleo mínimo ejecutable con memoria persistente y cola de tareas.
4. Añadir investigación web/documental con citas y deduplicación.
5. Incorporar skills especializadas y subagentes con límites de permisos.
6. Programar ciclos autónomos, informes y recuperación ante fallos.
7. Incorporar evaluación continua, costes y sostenibilidad.
8. Validar con tareas reales de bajo riesgo antes de ampliar autonomía.

## Estado inicial

Este repositorio comienza como núcleo limpio. Los proyectos existentes —incluidos Laboratorio Forense, Observatorio Domus, Hábitat Asistencial y My Sphere Together— son activos independientes que se inspeccionarán y conectarán mediante interfaces y skills cuando tenga sentido. No se fusionarán ni modificarán automáticamente.

## Registro de decisiones

- La autonomía de investigación y desarrollo es un objetivo central.
- El usuario conserva el control de cuentas, gasto, datos sensibles y compromisos externos.
- Los cambios de software se preparan en ramas y se validan antes de producción.
- La evidencia y el resultado prevalecen sobre la cantidad de actividad.
