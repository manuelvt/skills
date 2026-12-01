# Skills para Claude Code

Colección de skills para [Claude Code](https://claude.com/claude-code), en español.

| Skill | Para qué sirve |
|---|---|
| [`orchestrate`](orchestrate/SKILL.md) | Reparte las tareas de código medianas o grandes entre un líder que planea y revisa, y agentes que exploran el proyecto y escriben el código |

## Instalación

Clona el repositorio:

```bash
git clone https://github.com/manuelvt/skills.git
cd skills
```

Después, desde esa carpeta, copia el skill a tu carpeta personal para usarlo en todos tus proyectos.

**PowerShell**

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force orchestrate "$HOME\.claude\skills\"
```

**Bash**

```bash
mkdir -p ~/.claude/skills
cp -r orchestrate ~/.claude/skills/
```

Para usarlo en un solo proyecto, cópialo en la carpeta `.claude/skills/` de ese proyecto. Copia siempre la carpeta completa, porque el skill necesita las plantillas de `assets/`.

Para actualizarlo, ejecuta `git pull` y vuelve a copiar la carpeta. Esto reemplaza los cambios que hayas hecho en los archivos del skill instalado. Los agentes ya creados en tus proyectos no se actualizan (consulta [Agentes](#agentes)).

## `orchestrate`

| Rol | Modelo | Qué hace |
|---|---|---|
| **Líder** (sesión principal) | Opus | Habla contigo, planea, reparte el trabajo, revisa los cambios y ejecuta las comprobaciones finales |
| **`explorer`** | Sonnet | Lee y explora el proyecto, sin modificar nada |
| **`coder`** | Sonnet | Escribe código y pruebas, y corrige lo que el líder encuentra al revisar |

Así, el líder reserva su contexto para tomar decisiones y revisa cambios que no escribió. Solo escribe código si `coder` se queda atascado, y te avisa antes de hacerlo.

### Cómo usarlo

Está pensado para que Claude lo cargue automáticamente en tareas de código que afecten a varios archivos, tengan varios pasos o requieran explorar el proyecto. También puedes cargarlo tú:

```text
/orchestrate añade un endpoint para exportar pedidos, con pruebas
```

No está pensado para preguntas, cambios pequeños en un solo archivo, tareas solo de git ni trabajadores de Orca.

Usa Opus en la sesión principal (`/model opus`). Si usas otro modelo, el líder te pedirá que lo cambies antes de continuar.

Se puede combinar con skills de proceso, como los de diseño, planificación o depuración. Esos skills definen cómo se hace el trabajo y `orchestrate` define quién lo hace.

Al cargarlo, autorizas el uso de `explorer` y `coder`. Esto no autoriza a hacer commits, push ni cambios en las dependencias.

### Agentes

Si faltan `explorer.md` o `coder.md` en `.claude/agents/`, en la raíz del proyecto, el líder los crea a partir de las plantillas de [`assets/`](orchestrate/assets). En modo plan no los crea, sino que incluye ese paso en el plan. Puede que tengas que reiniciar la sesión para que Claude Code detecte los agentes nuevos. Mientras tanto, el líder usa una alternativa y te avisa.

Los agentes existentes nunca se reemplazan. Puedes adaptarlos a cada proyecto, pero **no recibirán los cambios de las plantillas**. Para actualizarlos, aplica los cambios a mano en la copia de cada proyecto.

Las plantillas también incluyen herramientas opcionales: CodeGraph para explorar el código y, en el caso de `coder`, Context7 para consultar documentación.
