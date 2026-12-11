---
slug: es-es/real-world-development/cli
title: "GitHub Copilot CLI"
description: "Crea, verifica y entrega dos cambios de Tailspin Toys mientras aprendes sobre los modos, las personalizaciones, las herramientas MCP y la automatización de solicitudes de incorporación de cambios en Copilot CLI."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot CLI][about-copilot-cli]** incorpora GitHub Copilot al terminal como asistente de programación con agentes. Explora bases de código, genera código, ejecuta comandos y se conecta a herramientas externas, todo desde la línea de comandos para que puedas mantener el flujo de trabajo sin cambiar a un editor gráfico.

El taller sigue un flujo continuo de Tailspin Toys:

1. Preparar el proyecto en GitHub Codespaces, instalar Copilot CLI y familiarizarse con el proyecto.
2. Hacer un cambio acotado para mostrar valoraciones con estrellas, revisar el resultado en el navegador y fusionar manualmente la primera solicitud de incorporación de cambios (PR).
3. Partir de la incidencia de filtrado, definir el enfoque en el modo Plan, implementarlo en el modo Autopilot y revisarlo en el modo Interactive.
4. Actualizar las instrucciones del repositorio y aplicarlas al trabajo de filtrado.
5. Personalizar la habilidad `quality-checks` existente y usarla para ejecutar las comprobaciones del proyecto.
6. Añadir el servidor Playwright Model Context Protocol (MCP) y usarlo para explorar el filtrado en un navegador.
7. Crear un agente personalizado de control de calidad (QA) y usarlo para revisar los requisitos, la cobertura y las pruebas de verificación.
8. Revisar todos los cambios de filtrado y usar Agent Merge para la PR.
9. Explorar comandos de barra útiles para gestionar el contexto, los modelos, el uso compartido y la delegación opcional a cloud agent.

Para centrarnos en el taller, crearás dos PR: una para las valoraciones con estrellas y otra para el filtrado con las actualizaciones de instrucciones, la actualización de la habilidad, el perfil de QA y las pruebas. El filtrado y el flujo de trabajo de calidad comparten una conversación y una rama para que puedas basarte en el trabajo existente mientras exploras cada herramienta.

## Ejercicios

| Lección | Tema | Descripción |
| ------ | ----- | ----------- |
| [0. Requisitos previos][ex0] | Configuración | Crea tu repositorio y Codespace |
| [1. Instalar Copilot CLI][ex1] | Instalación | Instala y autentica Copilot CLI, y familiarízate con la herramienta |
| [2. Añadir valoraciones con estrellas: una mejora rápida][ex2] | Primer cambio | Muestra las valoraciones existentes y el valor alternativo para los juegos sin valorar; después, fusiona tu primera PR |
| [3. Modos de agente: Plan y Autopilot][ex3] | Modos de agente | Planifica la funcionalidad desde su incidencia, créala con Autopilot y revísala en el modo Interactive |
| [4. Guiar a Copilot con instrucciones personalizadas][ex4] | Contexto | Explora y actualiza las instrucciones, y aplícalas al filtrado |
| [5. Personalizar y usar una habilidad de comprobaciones de calidad][ex5] | Comprobaciones repetibles | Explora la habilidad existente, cambia el formato del informe y ejecútala |
| [6. Validar la funcionalidad con Playwright MCP][ex6] | Observación en el navegador | Configura MCP en la CLI e inspecciona el comportamiento del filtrado |
| [7. Crear y usar un agente de QA][ex7] | Requisitos y cobertura | Crea y selecciona un perfil especializado y reúne las pruebas de verificación finales |
| [8. Crear y fusionar la PR de la funcionalidad][ex8] | Revisión y fusión | Revisa todos los cambios, crea la PR y usa Agent Merge |
| [9. Comandos de barra de GitHub Copilot CLI][ex9] | Funciones de la CLI | Explora el contexto, los modelos, el uso compartido y la delegación opcional a cloud agent |
| [10. Recapitulación y siguientes pasos][ex10] | Resumen | Repasa el flujo de trabajo, las personalizaciones reutilizables y otros recursos |
| [Opcional: Incorporar Foundry][foundry] | Agentes alojados | Prepara un modelo, implementa un agente basado en el catálogo y conéctalo al sitio web |

## Requisitos previos

Antes de asistir a este taller, asegúrate de tener:

- [ ] Una cuenta de GitHub con un plan activo de **Copilot Student, Pro, Pro+, Business o Enterprise**
- [ ] Permiso para crear un repositorio y un Codespace
- [ ] Nociones básicas del terminal o de la línea de comandos

> [!TIP]
> ¿No tienes un plan de pago? Los estudiantes verificados pueden obtener GitHub Copilot gratis a través de [GitHub Education][callout-student-plan-education]. El plan **Copilot Student** incluye las funciones de agente, MCP, revisión de código y Copilot CLI que utiliza este taller, así que puedes completar con él todos los recorridos.

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> Si usas Copilot Business o Copilot Enterprise, asegúrate de que tu administrador haya habilitado Copilot CLI.

## Empezar

**[Empieza por los requisitos previos →][ex0]**

[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
[foundry]: 8-foundry-agent/
