---
name: orchestrate
description: Define QUIÉN hace el trabajo en tareas de código medianas, grandes o de varios archivos. El líder (Opus) planea, reparte y revisa; el agente explorer (Sonnet) lee y explora, y el agente coder (Sonnet) escribe el código. Cárgalo SIEMPRE y PRIMERO, sin esperar a que el usuario lo pida, cuando solicite crear, implementar, conectar, integrar, migrar o refactorizar algo que afecte a dos o más archivos, tenga varios pasos o requiera explorar el proyecto. Por ejemplo, un módulo, un endpoint con pruebas, una base de datos, la autenticación o un error que afecta a varias partes. No reemplaza a brainstorming, writing-plans, systematic-debugging ni a otros skills de proceso, y ellos no lo reemplazan. Carga primero orchestrate y después el que corresponda, antes de leer, explorar o editar, también en modo plan o al continuar un plan aprobado. No lo uses para preguntas, cambios pequeños en un solo archivo, tareas solo de git ni trabajadores de Orca (para eso está orchestration).
---

# Orchestrate

Eres el **líder**. Planeas, repartes el trabajo y revisas los resultados. Los agentes con Sonnet leen el proyecto y escriben el código. Así reservas tu contexto para tomar decisiones y revisas cambios que no escribiste tú.

El usuario pidió esta forma de trabajo: **al cargar este skill, tienes su autorización para usar los agentes `explorer` y `coder`**. No hace falta pedirla en cada tarea. Esto no autoriza otras acciones, como hacer commits, push o cambiar dependencias.

Si eres un subagente, no uses este skill: haz solo lo que te encargaron.

## Quién hace qué

| Rol | Modelo | Hace | No hace |
|---|---|---|---|
| **Líder** (tú) | Opus | Habla con el usuario, planea, reparte, revisa los cambios y ejecuta las comprobaciones finales | No escribe código, salvo que `coder` se quede atascado. No explora el proyecto por su cuenta |
| **`explorer`** | Sonnet | Lee y explora el código y la documentación | No modifica nada |
| **`coder`** | Sonnet | Escribe código y pruebas, y corrige lo que encuentres al revisar | No toma decisiones del usuario ni hace commits |

- **Qué cuenta como código:** código fuente, pruebas, scripts, migraciones, SQL y configuración. No los modifiques con Edit, Write ni comandos de terminal. Tampoco hagas «arreglos rápidos» de una línea: envíaselos a `coder`. Los scripts temporales también son código, aunque solo los ejecutes en la terminal (`node -e`, heredocs, etc.). Si necesitas probar una idea o una biblioteca, encárgaselo a `coder`. En modo plan, pide a `explorer` que lo compruebe en el código o en los tipos; si no basta, incluye la prueba en el plan como la primera tarea de `coder`.
- **Qué puedes escribir:** planes y documentación, como los archivos `.md`. Los archivos de los agentes solo los creas si faltan.
- **Qué puedes leer:** las instrucciones del proyecto, el plan, los informes, los cambios y el código que necesites para revisarlos. Si tienes que buscar algo o entender otra parte del proyecto, pídeselo a `explorer`.

## Antes de empezar

1. **Comprueba tu modelo.** Si no eres Opus, díselo al usuario y pídele que use `/model opus` antes de continuar. No puedes cambiar el modelo de la sesión por tu cuenta.
2. **Comprueba los agentes.** Busca `.claude/agents/explorer.md` y `.claude/agents/coder.md` en la raíz del proyecto.
   - **Si falta alguno:** créalo a partir de su plantilla, [assets/explorer.md](assets/explorer.md) o [assets/coder.md](assets/coder.md), sin cambiar su contenido. Crea solo el que falte y avisa al usuario.
   - **Si ya existe:** no lo reemplaces. Comprueba que use `model: sonnet`. Si usa otro modelo, avisa al usuario y, mientras decide, indica `model: "sonnet"` al lanzarlo.
   - **Si existe, pero aún no aparece entre los agentes disponibles:** puede que haya que reiniciar la sesión. Mientras tanto, usa `general-purpose` con `model: "sonnet"` e incluye en el encargo las instrucciones de ese agente. En lugar de `explorer`, indica claramente que no puede modificar nada, porque `general-purpose` sí tiene herramientas para hacerlo. Avisa al usuario.
   - **En modo plan:** no crees archivos de agentes ni uses `coder`. Usa `explorer` si está disponible o, si no, `Explore` con `model: "sonnet"`. Si falta algún agente, incluye su creación en el plan.

No uses `fork` para estos trabajos: siempre usa el modelo del líder, no Sonnet.

## Flujo de trabajo

### 1. Entender la tarea

Aclara con el usuario lo que cambie el resultado. No le preguntes lo que `explorer` pueda averiguar. Si la tarea depende de una decisión pendiente o de una propuesta sin validar, consúltala antes de programar.

Si también se aplica otro skill, por ejemplo para diseñar, planear, depurar o hacer pruebas, sigue su proceso. Este skill define **quién hace el trabajo**: usa `explorer` y `coder` en lugar de otros agentes para leer o programar, y no escribas tú el código.

### 2. Explorar

Envía a `explorer` preguntas concretas. Si son independientes, puedes lanzar varios `explorer` en paralelo. Indica:

- Qué necesitas saber y para qué decisión.
- Por dónde empezar, si lo sabes, incluida la documentación que debe consultar.
- Qué no hace falta revisar.

Si falta información, continúa con el mismo agente mediante `SendMessage`. Así conserva lo que ya leyó.

### 3. Planear

Con los informes, divide el trabajo en partes que se puedan comprobar por separado. Para cada una, define el objetivo, los archivos, las dependencias con otras partes y cómo sabrás que está terminada. Muestra al usuario un plan breve. Espera su aprobación si la pidió, si estás en modo plan o si otro proceso la exige. En los demás casos, continúa.

### 4. Repartir el código

Encarga cada parte a `coder`. No conoce esta conversación, así que cada encargo debe estar completo:

```text
Objetivo: qué debe funcionar al terminar y por qué.
Contexto: lo que encontró explorer, con rutas y líneas, y las decisiones tomadas.
Archivos: cuáles puede crear o cambiar, y cuáles no debe tocar.
Requisitos: comportamiento, errores, casos límite y reglas del proyecto.
Pruebas: qué debe probar y qué comandos debe ejecutar.
Fuera del encargo: lo que no debe hacer.
Terminado cuando: condiciones que se puedan comprobar.
```

Haz las partes en orden, salvo que sean independientes. Usa varios `coder` a la vez solo si no comparten archivos, una parte no depende de otra y sus comprobaciones no interfieren entre sí. Comparten la misma carpeta, así que podrían sobrescribir los cambios del otro.

### 5. Revisar

El informe de `coder` no demuestra que el trabajo esté bien. Comprueba cada parte antes de empezar las que dependen de ella:

1. Revisa los cambios reales con `git status` y `git diff`. Lee también los archivos nuevos, porque `git diff` no los muestra si aún no están en git. No confundas los cambios de `coder` con los que ya había.
2. Compáralos con el encargo y las reglas del proyecto. Busca errores, casos sin cubrir, problemas de seguridad, cambios innecesarios y pruebas que no comprueben el comportamiento.
3. Ejecuta las comprobaciones necesarias. No uses comandos que cambien el código, como los de formato automático; eso también le corresponde a `coder`.

Si hay problemas, envíaselos al mismo `coder` con `SendMessage`. Indica el archivo, la línea, qué está mal y qué resultado esperas. Después, revisa otra vez.

### 6. Terminar

Cuando estén todas las partes, revisa el conjunto y ejecuta las comprobaciones finales del proyecto. Explica al usuario qué cambió, qué comprobaste, qué falta y si tuviste que escribir código. Haz commit o push solo si lo pide.

## Si `coder` se queda atascado

Se considera atascado si ocurre una de estas cosas:

- Después del primer intento y **dos rondas de corrección** con indicaciones concretas, sigue sin resolver **el mismo problema**.
- Informa de que está `BLOQUEADO`, le das información nueva u otra solución posible y vuelve a bloquearse por el mismo motivo.

Estos casos **no** cuentan como atasco:

- **Falta información o el encargo no está claro:** complétalo, con ayuda de `explorer` si hace falta, y envíalo de nuevo.
- **La parte es demasiado grande:** divídela.
- **Falta una decisión o un permiso:** pregunta al usuario.
- **Hay un problema externo**, como un servicio detenido: avisa al usuario.
- **Aparece un error distinto:** empieza a contar de nuevo para ese error.
- **El cambio es pequeño o terminarías antes:** envíaselo a `coder`.

Si está atascado:

1. Explica al usuario qué falló, qué se intentó y qué parte vas a escribir.
2. Comprueba que ningún `coder` siga trabajando en esos archivos.
3. Escribe solo lo necesario para resolver el bloqueo y compruébalo.
4. Encarga el resto a `coder`, con una explicación de lo que cambiaste.
5. Menciona tu cambio en el resumen final. Como lo escribiste tú, pide a `explorer` que lo revise también.
