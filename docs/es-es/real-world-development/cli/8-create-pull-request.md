---
title: "Lección 8 - Crear y fusionar la PR de la función"
description: "Revisa el filtrado, las instrucciones, la actualización de la habilidad, el perfil de QA y las pruebas conjuntamente, después crea una PR y utiliza Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las actualizaciones de las instrucciones, la actualización de la habilidad, el perfil de aseguramiento de la calidad (QA) y las pruebas están guardados en una rama. Es el momento de revisarlos conjuntamente y abrir una solicitud de cambios. Tú fusionaste personalmente la solicitud de cambios de la valoración con estrellas; esta vez permitirás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente, separaríamos la función, las actualizaciones de las instrucciones, la actualización de la habilidad y el agente de QA en varias PR. Para simplificar el taller, has mantenido el flujo completo de filtrado y calidad en una conversación y una rama, y todo ese trabajo se incluye en esta PR.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de vida de una fusión.
- inspeccionarás el cambio completo de la función y las evidencias de comprobación.
- crearás la PR del filtrado.
- habilitarás Agent Merge solo después de realizar la revisión y confirmarás que se ha fusionado la PR.

## Escenario

Durante el flujo de filtrado, has utilizado Copilot para planificar, implementar y comprobar una función. Tailspin Toys ahora quiere automatizar el resto del trabajo de la PR y, al mismo tiempo, mantener la autorización de fusión bajo el control del desarrollador.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo restante necesario para integrar una solicitud de cambios. Cuando lo habilitas, Copilot aborda los elementos que bloquean la PR —corrige las comprobaciones fallidas de integración continua (CI), responde a comentarios de revisión y realiza rebase cuando hace falta— y, después, habilita la fusión automática de GitHub cuando el repositorio lo permite.

Hasta este momento has seleccionado **Merge pull request** tú mismo. Agent Merge puede asumir esa responsabilidad. Revisa el trabajo y decide si está listo antes de habilitar Agent Merge.

## Usa Agent Merge para gestionar la PR

Con todo el código creado, vamos a revisarlo conjuntamente, crear la PR y permitir que Agent Merge gestione el resto del proceso.

1. Vuelve al Codespace.
2. Abre el diálogo del agente escribiendo `/agent`.
3. Selecciona **Default** en la lista de opciones y pulsa <kbd>Enter</kbd>.
4. Crea una PR nueva con el comando `/pr create`.
5. Activa Agent Merge con `/pr agentmerge`.
6. Copilot supervisará el proceso de integración continua de la PR. Cuando todo termine correctamente, realizará la fusión.
7. Comprueba que aparezca un mensaje de Copilot similar a «PR #14 was squash-merged successfully.»

> [!IMPORTANT]
> Agent Merge no evita aprobaciones requeridas, protecciones de rama, colas de fusión, configuración del repositorio ni permisos ausentes. Si se bloquea, lee el motivo indicado y completa manualmente la fusión revisada cuando el repositorio lo permita.

## Resumen y próximos pasos

Has automatizado varias partes del proceso de desarrollo, como generar código, probarlo y validarlo, y ahora el proceso de solicitudes de cambios. Has:

- aprendido qué es Agent Merge y cómo automatiza el ciclo de vida de una fusión.
- inspeccionado el cambio completo de la función y las evidencias de comprobación.
- creado la PR del filtrado.
- habilitado Agent Merge solo después de realizar la revisión y confirmado que se ha fusionado la PR.

A continuación, [explorarás otros comandos de barra diagonal útiles de Copilot CLI][next-lesson] para el contexto, los modelos, el uso compartido y la delegación opcional a la nube.

## Recursos

- [Gestionar solicitudes de cambios con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
