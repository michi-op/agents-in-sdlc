---
title: "Lección 10 - Resumen y próximos pasos"
description: "Recapitula el flujo de trabajo de Copilot CLI, dos solicitudes de cambios, personalizaciones reutilizables y otros recursos."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Has utilizado GitHub Copilot CLI en un flujo de trabajo continuo de Tailspin Toys. Has:

- preparado un Codespace, instalado Copilot CLI, explorado el proyecto y encontrado la incidencia de filtrado preconfigurada.
- añadido valoraciones con estrellas, revisado el resultado en un navegador redirigido y fusionado manualmente tu primera solicitud de cambios (PR).
- comenzado a partir de la incidencia de filtrado, definido el enfoque en el modo Plan, creado el cambio en el modo Autopilot y revisado el resultado en el modo Interactive.
- orientado al agente con instrucciones personalizadas, después personalizado la habilidad existente `quality-checks` y utilizado esa habilidad para ejecutar pruebas unitarias, análisis estático y comprobaciones de tipos.
- añadido el servidor de Model Context Protocol (MCP) de Playwright y lo has utilizado para explorar el filtrado en un navegador real.
- creado y seleccionado un agente personalizado de aseguramiento de la calidad (QA) para evaluar los requisitos, la cobertura, los resultados de las habilidades y las evidencias del navegador.
- revisado el cambio completo de filtrado y autorizado Agent Merge para la PR del filtrado.
- explorado comandos de barra diagonal para el contexto, los modelos, el uso compartido y la delegación opcional a la nube.

## Lo que has creado

El taller tiene dos hitos de PR, cada uno en su propia rama creada a partir de `main` actualizado:

1. **Valoraciones con estrellas:** muestra el `starRating` existente y un estado explícito de sin valoración en las tarjetas de los juegos.
2. **Flujo de filtrado y calidad:** implementa el filtrado, actualiza las instrucciones y aplícalas a la función, personaliza el informe de `quality-checks`, crea un perfil de QA e incluye las pruebas asociadas.

Desde la planificación del filtrado hasta la apertura de su PR, has utilizado la misma conversación y rama. Hemos combinado ese trabajo en una única PR para simplificar el taller.

## Distintos tipos de comprobación

Has comprobado el código de varias formas: pruebas automatizadas, tu propia inspección en el navegador y la exploración del navegador realizada por Copilot mediante MCP. La habilidad `quality-checks` ejecutó pruebas unitarias, análisis estático y comprobaciones de tipos, y presentó los resultados en tu nuevo formato. QA reunió esos resultados con una revisión de los requisitos y la cobertura de pruebas antes de crear la PR.

Las pruebas añadidas deben cubrir lagunas reales; una ejecución de QA que no necesite pruebas nuevas puede ser correcta. Revisa el código y las evidencias antes de autorizar la fusión y actualiza las evidencias afectadas después de realizar cambios.

## Mejores prácticas

El contexto y las herramientas que proporciones a Copilot determinan su trabajo. En este taller has actualizado las instrucciones, personalizado una habilidad, creado un perfil de QA y configurado un servidor MCP. Reutiliza estas personalizaciones en distintas conversaciones y ajústalas a medida que cambien las necesidades de tu equipo. Las instrucciones establecen estándares, las habilidades describen tareas repetibles, los agentes personalizados definen funciones especialistas y los servidores MCP conectan herramientas externas. Revisa los cambios reales y los resultados de las herramientas, no solo el resumen del agente.

Haz coincidir el **modo y el modelo** con la tarea. Usa **Plan** para pensar en un enfoque antes de implementar, **Interactive** para mantenerte informado sobre cambios específicos y **Autopilot** para tareas bien delimitadas. Elige un modelo más rápido para modificaciones rutinarias y uno más capaz para tareas complejas.

El contexto sigue siendo tan importante como la infraestructura. Describir claramente *qué* quieres crear, *por qué* y *cómo* modifica significativamente el resultado.

## Más para explorar

Ya has visto el flujo de trabajo principal. Estas son otras funciones de CLI que merece la pena explorar:

- `/review` para pedir al agente de revisión de código que analice los cambios.
- `/rubber-duck` para comentar un problema y obtener otra perspectiva.
- `/fleet` para organizar subtareas independientes en paralelo.
- `/worktree` para aislar una tarea independiente.
- `/delegate` para enviar una tarea al agente de nube de Copilot.

## Próximos pasos

¡La mejor forma de mejorar con una herramienta es seguir utilizándola! Úsala con código de producción, con proyectos personales o con esa pequeña aplicación que tienes en mente desde hace años y que nunca has creado. Comparte tus aprendizajes con el equipo y aprende de lo que hayan descubierto. Y, como siempre, explora la documentación.

Si quieres ampliar Tailspin Toys desde el terminal, continúa con la serie opcional [Foundry Backer Concierge][foundry]. Para comparar otros entornos, explora el [taller de VS Code][vscode], el [taller de la aplicación GitHub Copilot][app] o el [taller del agente de nube de Copilot][cloud].

## Recursos

- [Información sobre GitHub Copilot CLI][about-cli]
- [Referencia de comandos de Copilot CLI][cli-reference]
- [Personalizar Copilot CLI][customize-cli]
- [Gestionar solicitudes de cambios con Copilot CLI][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
