# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Qué es este repositorio

Colección de skills para Claude Code. Cada skill es una carpeta en la raíz con un `SKILL.md` (frontmatter `name` y `description`, más las instrucciones) y, si los necesita, sus archivos en `assets/`. Todo es Markdown con frontmatter YAML: no hay compilación, lint ni pruebas automáticas. El contenido está en español.

La `description` del `SKILL.md` determina cuándo se carga el skill, así que cambiarla modifica su comportamiento. La de `orchestrate` incluye a propósito cuándo cargarlo, cuándo no y en qué orden respecto a otros skills.

## `orchestrate`

Reparte el trabajo entre un líder (Opus, la sesión principal) y dos agentes con Sonnet: `explorer`, que solo lee, y `coder`, que escribe el código. Define **quién** hace el trabajo; los skills de proceso (brainstorming, writing-plans, etc.) definen **cómo**.

Los archivos de `assets/` son plantillas de agentes, no agentes activos en este repositorio. Al usar el skill en un proyecto, el líder las copia sin cambios en `.claude/agents/` solo si faltan, y nunca reemplaza las existentes. Por eso, los cambios en una plantilla **no llegan** a los proyectos que ya tienen su copia.

`SKILL.md` y las plantillas dependen entre sí. Al cambiar uno, revisa los demás:

- **Nombres y modelo:** `SKILL.md` busca `explorer.md` y `coder.md`, y comprueba que usen `model: sonnet`.
- **Permisos:** `explorer` es de solo lectura porque su lista `tools` no incluye herramientas de edición ni de terminal; no depende solo de las instrucciones. `SKILL.md` cuenta con ello: si lo sustituye por `general-purpose`, exige indicar que no puede modificar nada.
- **Encargos e informes:** los agentes no ven la conversación y el líder solo recibe su informe final. La plantilla de encargo de `SKILL.md` debe darle a `coder` todo lo que necesita. Los informes de ambos agentes deben incluir lo que el líder usa para planear y revisar.
- **Estados de `coder`:** `COMPLETADO`, `COMPLETADO CON DUDAS`, `FALTA INFORMACIÓN` y `BLOQUEADO`. Las reglas de «Si `coder` se queda atascado» usan `BLOQUEADO` por su nombre y tratan la falta de información como un caso aparte, que no cuenta como atasco.
- **Límites compartidos:** algunas reglas aparecen en ambos lados, como no hacer commits, no cambiar dependencias sin que se pida o no tocar archivos de otro `coder`.
