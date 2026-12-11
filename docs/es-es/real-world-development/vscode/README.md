---
slug: es-es/real-world-development/vscode
title: "Visual Studio Code"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot Chat](https://code.visualstudio.com/docs/copilot/chat/copilot-chat)** en VS Code incorpora GitHub Copilot al editor que ya usas. En Visual Studio Code y GitHub Codespaces, dirigirás Copilot Chat en modo de agente, conectarás herramientas externas mediante MCP y usarás agentes personalizados, todo ello sin salir del IDE, desde el que Copilot puede acceder a tus archivos, el terminal y los problemas.

Empezarás por añadir instrucciones personalizadas y observar cómo las sigue Copilot; después, usarás el modo de agente para crear una funcionalidad de filtrado que abarque la interfaz, la capa de datos y las pruebas. A continuación, conectarás el servidor Playwright MCP y dejarás que Copilot controle un navegador para probar la funcionalidad antes de abrir una solicitud de incorporación de cambios. Por último, revisarás y usarás un agente personalizado para mejorar la accesibilidad y, después, supervisarás y orientarás los cambios de Copilot, todo ello sin salir del editor.

## Ejercicios

| Ejercicio | Tema | Descripción |
|----------|-------|-------------|
| [0. Requisitos previos][ex0] | Configuración | Crea tu repositorio y Codespace, y configura Copilot Chat |
| [1. Instrucciones personalizadas][ex1] | Contexto | Añade instrucciones y comprueba cómo las sigue Copilot antes y después de actualizarlas |
| [2. Modo de agente][ex2] | Generación de código | Crea una funcionalidad de filtrado con el modo de agente |
| [3. MCP con Playwright][ex3] | Herramientas externas | Prueba la funcionalidad en un navegador con el servidor Playwright MCP y abre una PR |
| [4. Agentes personalizados][ex4] | Agentes especializados | Revisa y usa un agente personalizado de accesibilidad |
| [5. Supervisar y gestionar agentes][ex5] | Supervisión | Supervisa y orienta una sesión de agente en curso |
| [Opcional: Incorporar Foundry][foundry-toolkit] | Agentes de IA | Prepara un modelo, implementa un agente y conéctalo al sitio en tres módulos con VS Code y Foundry Toolkit |

## Requisitos previos

Antes de asistir a este taller, asegúrate de tener:

- [ ] Una cuenta de GitHub con un plan activo **Copilot Student, Pro, Pro+, Business o Enterprise**
- [ ] Acceso a GitHub Codespaces

> [!TIP]
> ¿No tienes un plan de pago? Los estudiantes verificados pueden obtener GitHub Copilot gratis a través de [GitHub Education][callout-student-plan-education]. El plan **Copilot Student** incluye las funciones de agente, MCP, revisión de código y Copilot CLI que se usan en este taller, así que puedes completar todos los recorridos.

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> Si usas Copilot Business o Copilot Enterprise, el administrador debe mantener habilitada la directiva **GitHub Copilot app**. Es una directiva independiente de la de Copilot CLI.
## Empezar

**[Empieza por el ejercicio 0: Requisitos previos →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-agent-mode/
[ex3]: 3-mcp/
[ex4]: 4-custom-agents/
[ex5]: 5-managing-agents/
[ex6]: 6-iterating/
[foundry-toolkit]: 7-foundry-toolkit/
