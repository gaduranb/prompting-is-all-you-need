<p align="center">
  <img src="assets/logo.png" alt="Tití Logo" width="350">
</p>

<p align="center">
  <a href="README.md">🇺🇸 English</a> | <strong>🇪🇸 Español</strong>
</p>

# 🐒 Tití — Prompting is all you need

> **Deja el vibe coding, fluye con Tití.**
> *Stop vibe coding, flow with Tití.*

Metodología de prompting estructurado para equipos de desarrollo que usan
[Claude Code](https://code.claude.com), implementada como una familia de
skills. Nacida en Colombia 🇨🇴, nombrada por el tití cabeciblanco: pequeño,
ágil y preciso.

---

> ## 🚧 Versión en construcción
>
> Esta es una **primera versión (v0.x)** de la metodología y sus skills.
> Está en fase de diseño, prueba y calibración con casos reales, y **puede
> cambiar sin previo aviso** hasta su oficialización como v1.0.
> Feedback, issues y experiencias de uso son bienvenidos desde ya.

---

## El problema

Los ingenieros vibecodean: le dicen a Claude *"esto no funciona,
resuélvelo"* — sin contexto, sin análisis, sin estructura — e iteran
indefinidamente sobre el mismo problema sin cuestionarlo. El resultado es
conocido: sesiones eternas, contexto contaminado con intentos fallidos,
parches que suprimen síntomas y cero aprendizaje para el equipo.

El problema no es el modelo. Es cómo le hablas.

Así como *Attention Is All You Need* cambió la arquitectura de los modelos,
Tití busca cambiar la arquitectura de cómo los desarrolladores se comunican
con ellos.

## La metodología

Tití estructura cada interacción con Claude en dos fases, gobernadas por
**10 mandamientos**. Las fases 1–5 son responsabilidad del ingeniero
(diagnóstico); las 6–10, del modelo (ejecución disciplinada).

### Fase 1 — Diagnóstico

El ingeniero aporta el conocimiento que el modelo no puede inferir.
Sin diagnóstico completo, no se toca código.

| # | Mandamiento | Idea central |
|---|-------------|--------------|
| 1 | **Describe el síntoma, literal** | El error exacto, el stack trace, la captura. Nunca de memoria. |
| 2 | **Declara la condición de reproducción** | Qué acción lo dispara, con qué dato, en qué entorno. |
| 3 | **Define el comportamiento esperado** | Cómo se ve lo correcto, en términos observables. |
| 4 | **Señala las fuentes de verdad** | Archivos, docs y patrones del codebase contra los que validar. |
| 5 | **Formula la hipótesis del gap** | Dónde crees que está la brecha y por qué. El sello de Tití: pensar antes de delegar. |

### Fase 2 — Ejecución

| # | Mandamiento | Idea central |
|---|-------------|--------------|
| 6 | **Convierte lo esperado en un check ejecutable** | Un test que falle reproduciendo el bug, antes del fix. |
| 7 | **Ataca la causa raíz, no suprimas el síntoma** | Prohibido el catch vacío, el retry que oculta, el test comentado. |
| 8 | **Exige evidencia, no afirmaciones** | Output del check, comando y resultado. Nunca "listo, arreglado". |
| 9 | **Dos correcciones fallidas = contexto contaminado** | `/clear` y reinicio con relevo estructurado, no insistencia por inercia. |
| 10 | **Si no puedes verificarlo, no lo despliegues** | Sin check en verde no hay commit; sin evidencia no hay merge. |

La metodología es **recursiva**: cuando una sesión se contamina, Tití genera
un prompt de relevo listo para copiar que tiene exactamente la estructura de
los mandamientos 1–5. La salida de un Tití fallido es un prompt Tití.

## Skills

| Skill | Estado | Qué hace |
|-------|--------|----------|
| [`titi-hotfix`](skills/titi-hotfix/SKILL.md) | 🚧 v0 | Convierte cualquier reporte de bug en un hotfix diagnosticado, con causa raíz y evidencia verificada. |
| `titi-feature` | 🗺️ Roadmap | Estructurar la construcción de una feature nueva. |
| `titi-refactor` | 🗺️ Roadmap | Refactorizar con contexto y alcance explícitos. |

### Instalación de `titi-hotfix`

Copia la carpeta de la skill en tu proyecto:

```bash
mkdir -p .claude/skills
cp -r skills/titi-hotfix .claude/skills/
```

O instálala globalmente para todos tus proyectos:

```bash
cp -r skills/titi-hotfix ~/.claude/skills/
```

### Uso

Invócala explícitamente:

```
/titi-hotfix el login falla después del timeout de sesión
```

O deja que se active sola: cuando reportes un bug de forma vaga ("esto no
funciona"), Tití te detendrá y te pedirá el diagnóstico completo antes de
tocar código. Esa fricción inicial es la metodología funcionando.

Al cerrar un fix exitoso, Tití deja un reporte auditable en
`titi_output/fixes_applied/` — la bitácora de hipótesis confirmadas y
refutadas de tu equipo.

## Tití y las metodologías macro (BMAD, Spec-kit, BMALPH...)

Tití no compite con marcos de proceso como BMAD, Spec-kit o BMALPH —
opera en otra capa:

```
Metodología macro → qué construir y en qué orden        (nivel proceso)
Tití              → cómo comunicarle cada tarea a Claude (nivel conversación)
Vibe coding       → ninguna capa, caos puro
```

**Si ya tienes una metodología macro**, Tití convive como un **inquilino**:
se instala dentro de tu proceso sin exigirle cambios al edificio. BMAD,
Spec-kit o BMALPH te dan la estructura macro — fases, specs, stories — pero
cuando el ingeniero se sienta a ejecutar una tarea concreta, queda solo
frente a Claude. Ahí aparece el *"no funciona, resuélvelo"*. Tití habita
exactamente ese vacío: la conversación individual dentro de cada story o
spec que tu metodología ya definió.

**Si tu proyecto nació sin metodología** — como tantos — Tití funciona
igual de bien por sí solo: no necesita specs previas, épicas ni fases para
operar. Es la puerta de entrada más barata a trabajar con disciplina:
empiezas estructurando cada conversación, y si algún día adoptas un marco
macro, Tití ya está ahí, listo para mudarse como inquilino.

## Respaldo

Los mandamientos de ejecución (6–10) están alineados con la guía oficial
de Anthropic; los de diagnóstico (1–5) nacen de práctica empírica en
proyectos reales y convergen con esa guía — con un aporte propio: la
**hipótesis del gap** (mandamiento 5), que exige al ingeniero un acto de
razonamiento antes de delegar.

Referencias oficiales:

- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) — docs oficiales
- [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) — blog de ingeniería de Anthropic
- [Anthropic Academy](https://anthropic.skilljar.com/) — cursos oficiales (Claude Code 101, Agent Skills, Subagents)

## Estado del proyecto y contribuciones

- **v0.x — en construcción.** La estructura de los mandamientos, los
  formatos de reporte y el protocolo de relevo están en calibración con
  bugs reales.
- La v1.0 se oficializará cuando la skill `titi-hotfix` haya sido probada
  en suficientes casos y la metodología quede congelada.
- ¿Ideas, casos de uso, resultados? Abre un
  [issue](../../issues) — especialmente valiosos los reportes de
  "usé Tití en este bug y pasó esto".

## Licencia

[MIT](LICENSE) — usa, modifica y comparte libremente, conservando la
atribución.

---

*Tití — Prompting is all you need. La primera metodología de prompting
estructurado para Claude Code nacida en Latinoamérica.* 🇨🇴
