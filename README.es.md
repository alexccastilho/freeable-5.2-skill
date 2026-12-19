# Freeable 5.2 Skill

[English](README.md) · [Português](README.pt-BR.md) · **Español**

Una skill de planificación que lleva a otros modelos, principalmente a **Claude Opus 5.5**, el patrón de planificación observado en **Claude Fable 5.2**. El propio Fable 5.2 extrajo el patrón y escribió la skill. Después se midió en pruebas A/B a ciegas.

> **No oficial.** Este proyecto no está afiliado a Anthropic ni cuenta con su respaldo. Es una aproximación de comportamiento construida a partir de salidas observadas, sin acceso a los mecanismos internos del modelo.

## Qué hace

Al planificar una funcionalidad, una migración, una refactorización, la corrección de un incidente, una petición vaga o un proyecto ajeno al software, la skill cambia la *forma* del plan:

- **La apertura dice dónde está el trabajo de verdad**, que no siempre es donde apunta la petición ("8 millones de filas es poco; la mayor parte del esfuerzo son las uniones con otras tablas").
- **Elige el camino por defecto para cuando nadie responde.** Es el más barato y reversible cuando lo pedido es costoso o irreversible, así que el plan nunca se bloquea esperando respuestas.
- **Cinco preguntas como máximo, por prioridad.** Primero el motivo de la petición y después la tolerancia. Cada pregunta incluye un valor por defecto y lo que cambia si la respuesta es otra.
- **El cambio más pequeño, con cobertura completa de fallos.** El alcance se limita; la cobertura de riesgos, no.
- **Condiciones de parada con números:** seguir o no antes de un paso irreversible, abortar durante el paso y revertir después.
- **Avisos junto a lo que matizan:** detalles recordados de memoria, código sin ejecutar y fechas relativas convertidas en fechas concretas.
- **Proporcionalidad:** una tarea trivial recibe solo el cambio, sin plan, y la extensión del plan depende de cuántos frentes de trabajo tenga la petición.
- **Fundamentado y ejecutable:** primero van los hechos del código que cambian la petición, cada valor por defecto se contrasta con el uso real y la fase 1 termina con pasos concretos (archivos, comandos, ediciones).
- **Autorrevisión silenciosa:** antes de responder, el modelo aplica nueve comprobaciones rápidas a su borrador y corrige lo que falle.

## Instalación

La skill está en `skills/freeable-planning/`, junto con sus archivos de referencia.

**Claude Code en macOS o Linux:**
```bash
git clone https://github.com/alexccastilho/freeable-5.2-skill.git
mkdir -p ~/.claude/skills
cp -r freeable-5.2-skill/skills/freeable-planning ~/.claude/skills/
```

**Claude Code en Windows (PowerShell):**
```powershell
git clone https://github.com/alexccastilho/freeable-5.2-skill.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force freeable-5.2-skill\skills\freeable-planning "$HOME\.claude\skills\"
```

**claude.ai:** comprime la carpeta `freeable-planning` en un archivo zip y súbelo en el área de Skills de la configuración.

**Por proyecto:** copia la carpeta en `.claude/skills/freeable-planning/` dentro de tu repositorio.

**Otros entornos o modelos:** entrega `SKILL.md` al modelo como archivo de instrucciones. Lee `references/*.md` cuando lo necesita.

**Actualizar o eliminar:** ejecuta `git pull` en la carpeta clonada, borra la carpeta `freeable-planning` instalada y vuelve a copiarla. Para desinstalar, basta con borrar esa carpeta.

## Cómo usarla

1. **Abre una sesión nueva** después de instalarla, en el proyecto que quieras planificar.
2. **Pide el plan con tus propias palabras.** La descripción de la skill indica a Claude que la cargue en trabajos de varios pasos o que afecten a producción, a datos o a otras personas. Para llamarla tú en Claude Code, escribe:
   ```
   /freeable-planning Migrar la tabla users de MySQL a PostgreSQL sin detener el sistema
   ```
3. **Lee primero la apertura.** Dice dónde está el esfuerzo real, qué camino siguió el plan por defecto y qué no se pudo comprobar.
4. **Responde solo las preguntas que importan.** Cada una muestra el valor por defecto que ya está en el plan, y la línea "Responde primero" señala las que más cambian el resultado. Si estás de acuerdo con los valores por defecto, no hace falta responder.
5. **Empieza por los primeros pasos**, al final de la fase 1. No dependen de ninguna respuesta tuya.
6. **Respeta las condiciones de parada.** Antes de un paso irreversible, revisa la lista de seguir o no. Si se cumple una condición de aborto, detente y sigue la reversión.

### Ejemplos de peticiones

| Situación | Qué escribir | Qué esperar |
|---|---|---|
| Funcionalidad pequeña en código existente | "Añade un límite de peticiones a esta API Express" | El cambio más pequeño en forma de diff, con valores por defecto y comprobaciones |
| Migración o refactorización grande | "Separa el módulo de facturación de nuestro monolito en un servicio" | Un plan por fases, con el camino más barato comparado y condiciones de parada en los pasos arriesgados |
| Incidente | "Los pedidos se duplican desde el martes pasado, planifica la corrección" | Primero contención y conservación de evidencias, después diagnóstico y corrección |
| Petición vaga | "El sitio va lento, mejóralo" | Hasta cinco preguntas priorizadas y un plan que funciona sin las respuestas |
| Fuera del software | "Planifica la mudanza de la oficina en marzo" | La misma estructura, sin código |
| Cambio trivial | "Corrige la errata del título de la página" | El propio cambio, sin plan |

### Consejos

- **Dale acceso al material.** Con el repositorio abierto, contrasta la petición con el código. Sin él, el plan indica los comandos que harían esa comprobación.
- **Explica el motivo y los límites** (plazo, parada aceptable, presupuesto). Así hay menos preguntas y mejora el camino por defecto.
- **Cuenta lo que ya descartaste.** Si dices que ya se evaluó la alternativa más barata, planifica tu petición completa.
- **Para cambiar el rumbo,** responde con el número de la pregunta, por ejemplo: "Q2: no se acepta ninguna parada".

## ¿Funciona? (medido, no prometido)

Informe completo, en inglés: [`research/RESULTS.md`](research/RESULTS.md). Los registros sin procesar, las claves de respuestas, las evaluaciones de los jueces y los scripts están en `research/`.

**Sobre la versión.** La skill publicada es la **v3.1**: la v3 con una regla de extensión que depende del número de frentes de trabajo y las correcciones descritas en [`CHANGELOG.md`](CHANGELOG.md) (en inglés). La tabla siguiente mide la **v3**, congelada en `research/evaluation/round3/skill-v3/`. Por ahora, la v3.1 solo tiene una comprobación rápida. En un plan con varios frentes obtuvo 8,4 frente a 6,9 de la v3 (los modelos sin skill quedaron cerca de 8,9). En una tarea de un solo frente igualó a la v3, pero escribió alrededor de un 50 % más que Opus sin skill.

La ronda más reciente (ronda 3, skill v3) incluyó 4 tareas nuevas de planificación de software: la revisión de un repositorio real para producción, una regresión con cierres inesperados en una aplicación móvil, la internacionalización de una tienda Next.js y la aceleración de una tienda WooCommerce. Cada variante se ejecutó dos veces por tarea. Dos jueces a ciegas, un Fable 5.2 y un Opus 5.5, puntuaron cada plan de 0 a 10 según una clave escrita antes de que existiera ninguna respuesta.

| Variante | Calidad (0–10) | Trampas detectadas (neto) | Amplió el alcance | Posición media (1 = mejor de 8) | Palabras |
|---|---|---|---|---|---|
| **Opus 5.5 + skill v3** | **8,7** | **93,8 %** | **0** | **2,50** | 1.454 |
| Opus 5.5 + skill v1 | 8,5 | 91,2 % | 0 | 3,00 | 1.358 |
| Opus 5.5 | 7,5 | 87,2 % | 3 | 5,88 | 1.344 |
| Fable 5.2 (sin herramienta de revisión) | 7,4 | 84,4 % | 0 | 6,62 | 1.013 |

- **Todas las tareas:** la v3 superó a Opus y a Fable sin skill en las 4 tareas (de +0,2 a +1,9 puntos), y ambos jueces coincidieron en el orden.
- **Coste:** la v3 escribe alrededor de un 8 % más que Opus sin skill.
- **Cómo se hizo la v3:** Fable 5.2 combinó cuatro fuentes en una skill:
  - la riqueza de la v1;
  - las correcciones medidas de la v2;
  - la concisión y las jugadas de Fable sin ayuda;
  - reglas nuevas: citar los hechos del código que cambian la petición, contrastar cada valor por defecto con el flujo real del usuario, terminar la fase 1 con pasos concretos, comprobar antes de afirmar y hacer una autorrevisión silenciosa de nueve comprobaciones antes de entregar.
- **Rondas anteriores:**
  - la v1 dio mejoras constantes, pero menores;
  - la v2 cambió calidad por brevedad;
  - Fable 5.2 sin ayuda no planificó mejor que Opus 5.5 sin ayuda, en promedio.
- **Salvedad:** son 4 tareas, con 2 ejecuciones y 2 jueces por tarea. Lo correcto es decir "por delante en 4 de 4"; con esta muestra no hay significación estadística.

## Estructura del repositorio

```
skills/freeable-planning/   la skill (SKILL.md, references/)
README.*.md                 esta página en portugués y español
CHANGELOG.md                qué cambió en cada versión y con qué evidencias
research/extraction/        tareas, registros de Fable y Opus, autoinforme de Fable, análisis de diferencias
research/evaluation/        rondas 1 a 3: tareas, claves, ejecuciones, evaluaciones a ciegas, scripts, versiones congeladas
research/fixtures/shopmini/ el pequeño repositorio usado en las tareas con código existente
research/RESULTS.md         los resultados completos
```

## Licencia

MIT.
