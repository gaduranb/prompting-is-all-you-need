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
 
## ¿Qué es "un Tití"?
 
En esta metodología, **un Tití es un proyecto con un propósito particular** —
un microservicio, un monolito, un POC, un backend+front. El límite de un Tití
es un límite de **comprensión, no de despliegue**: un repo puede contener
varios Titís, y un servicio enorme suele ser varios Titís viviendo en el
mismo desplegable.
 
Todo en la metodología es **ingeniería guiada por hipótesis**: cada
interacción empieza declarando una hipótesis (dónde está el bug, cómo está
estructurado el sistema) y termina con un veredicto (confirmada o refutada).
No tienes que acertar — tienes que pensar antes de delegar.
 
## El ciclo de vida
 
```
/titi:design     →  diseñar el Tití        (qué es, sus dominios, sus límites)
/titi:prototype  →  prototipar su frontend (brief → conceptos → MVP funcional)
/titi:feature    →  construir sobre él     (roadmap)
/titi:hotfix     →  reparar con evidencia  (v0)
```
 
## Skills
 
| Skill | Estado | Qué hace |
|---|---|---|
| [`/titi:design`](skills/design/SKILL.md) | 🚧 v0 | Diseña tu Tití a muy alto nivel — dominios, límites, relaciones — expresados como mapas visuales navegables. Nada se lee sin tu consentimiento; nada se genera sin tu confirmación. |
| [`/titi:prototype`](skills/prototype/SKILL.md) | 🚧 v0 | Lleva un brief a un prototipo de frontend funcional: conceptos de diseño con identidad propia, una pantalla piloto validada y luego el resto. Apruebas viendo, nunca leyendo tokens. |
| [`/titi:hotfix`](skills/hotfix/SKILL.md) | 🚧 v0 | Convierte cualquier reporte de bug en un hotfix diagnosticado, con causa raíz verificada, evidencia y un commit trazable. |
| `/titi:feature` | 🗺️ Roadmap | Estructurar la construcción de una feature nueva, gateada por el mapa de diseño. |
| `/titi:poc` | 🗺️ Roadmap | Validar una idea rápido: una hipótesis, una feature, un stack opinado. |
| `/titi:refactor` | 🗺️ Roadmap | Refactorizar con contexto y alcance explícitos. |
 
### Instalación
 
Agrega el marketplace e instala el plugin:
 
```
/plugin marketplace add gaduranb/prompting-is-all-you-need
/plugin install titi@titi
```
 
## `/titi:design` — la capa de diseño
 
Antes de construir nada, diseña tu Tití: una **hipótesis estructural** de
sus dominios, qué queda fuera de su límite y cómo se relacionan sus partes —
a muy alto nivel (sin contratos, sin endpoints, sin puertos; eso viene
después, en otro lugar).
 
El diseño se expresa como **mapas** que viven en `titi_output/titi_map/`:
 
```
titi_output/titi_map/
  titi-map.md                    ← nivel 0: los dominios   (fuente de verdad)
  titi-map.html                  ← su proyección visual    (interactiva, un solo archivo)
  titi-child-<dominio>.md/.html  ← nivel 1: un dominio expandido en features
```
 
Cómo funciona el sistema de mapas:
 
- **El markdown es la fuente de verdad; el HTML es una proyección** —
  interactiva, con branding, autocontenida, navegable (clic en un dominio →
  abre su mapa de features; breadcrumb para volver; navbar de hermanos).
- **Layout data-driven:** la skill solo escribe los datos del grafo
  (`const graph = {meta, nodes, edges}`) — un motor JS embebido computa
  toda la geometría al renderizar: ordenamiento de rieles por baricentro
  (Sugiyama), selección de riel computada, puertos perimetrales con
  separación angular, esquive de nodos y resolución de colisiones entre
  labels. Nunca coordenadas hardcodeadas.
- **Referencias cross-dominio:** un tipo de nodo `ref` representa una
  feature de otro dominio del mismo Tití, dibujado en el riel inferior
  con el color de acento de ese dominio + chip "@ dominio".
- **Cada mapa cabe en una pantalla.** Máximo ~9 nodos por mapa. Si tu
  sistema necesita más, el mapa no crece — el Tití se divide. Un mapa
  que no cabe en la comprensión humana ES el diagnóstico.
- **Pereza deliberada:** solo el nivel 0 se crea de entrada. El mapa de
  features de cada dominio se genera la primera vez que alguien trabaja
  ahí ("mapa pendiente" hasta entonces).
- Cada nodo declara su propósito **y lo que NO es su responsabilidad**
  — la línea que evita que los equipos mezclen dominios.
- Las incertidumbres son ciudadanos de primera clase: van a **hipótesis
  abiertas**, para ser refutadas construyendo — nunca al grafo como hechos.
 
<p align="center">
  <img src="assets/titi-map-example.png" alt="Ejemplo: mapa Tití de una plataforma logística" width="800">
  <br><em>Ejemplo: mapa nivel 0 de una plataforma logística — 9 dominios, 5 actores, 6 externos, todo computado por el motor de layout.</em>
</p>
 
## `/titi:prototype` — la capa de prototipado

Lleva un brief a un **prototipo de frontend funcional**, con gates en cada
fase:

```
brief → conceptos de diseño → pantalla piloto → todas las pantallas
         (Gate 1)             (Gates 2a/2b)      (gate ligero por lote)
```

Nada escala antes de validarse: no se diseña ninguna pantalla antes del
Gate 1, no hay código del piloto antes del Gate 2a, no hay pantallas
adicionales antes del Gate 2b. Y **apruebas viendo** — cada gate presenta
un diseño renderizado, nunca códigos hex ni nombres de fuentes en consola.
Gates y menús siempre con opciones seleccionables, nunca texto plano.

Invocarla sin contexto abre un menú: **Full MVP** (el pipeline completo),
**Design System** (solo conceptos — entrega el paquete y termina),
**Continue project** (lee el estado del proyecto y retoma en la fase que
corresponde) y **Brand assets** (próximamente). El menú es elástico: si tu
mensaje ya trae intención y brief, arranca directo.

### Concepto-primero: cada proyecto nace estéticamente de cero

No hay catálogo de direcciones estéticas para elegir — eso es justamente
lo que hace que todo producto hecho con IA parezca el mismo producto. En
cambio, el Gate 1 deriva 2–3 **conceptos con identidad propia** (nombre
propio, historia, paleta) desde el **mundo material del sujeto**: los
objetos, materiales y luces reales del dominio del brief. Una cafetería
recibe la crema de la extracción, el costal de fique, la balanza, el vapor
— no un tema llamado *editorial-warm*.

Los conceptos deben diferenciarse en técnica de superficie *y* en
temperatura, para que tu elección sea una elección real. Y hay un piso
anti-plano: toda superficie combina mínimo dos de {borde, sombra en capas,
blur, gradiente, textura}, y cada lámina abre con una franja hero que
demuestra el concepto a máxima intensidad.

<p align="center">
  <img src="assets/titi-prototype-concepts.png" alt="Ejemplo: Gate 1 de una cafetería colombiana — tres conceptos, tres mundos" width="800">
  <br><em>Gate 1 de una cafetería: tres conceptos, tres mundos — cada uno derivado de un objeto real del café colombiano, con su propia paleta, técnica y firma.</em>
</p>

### Qué orquesta

Tres capas, un solo criterio: el diseño ocurre en el canvas de **Efecto**
(artboards vivos, shaders, brand systems — puedes editarlos tú mismo), la
implementación ocurre con **HeroUI v3** (consultado con sus scripts de docs
reales, porque la memoria del modelo sobre la librería se considera
desactualizada por defecto) y el criterio estético viene de
**frontend-design**. Si el MCP de Efecto no está disponible, el flujo
completo funciona igual — el canvas se vuelve láminas HTML autocontenidas y
ningún gate cambia.

### El entregable es un contrato, y es la memoria

El Gate 1 materializa `titi_output/design_system/`:

```
titi_output/design_system/
  titi-tokens.md        ← el contrato: concepto, tokens, firma, gates superados
  design-preview.html   ← la lámina del concepto aprobado (autocontenida)
  theme.css             ← los tokens como variables CSS, listas para HeroUI
  assets/               ← exports del artboard aprobado
```

`titi-tokens.md` es lo que permite que la skill sobreviva a una sesión
cerrada: es la única fuente de verdad de las decisiones de diseño *y* del
estado del proyecto, así que **Continue project** retoma en la fase correcta
sin repetir gates ya superados. Diseño y código nunca divergen porque ambos
le responden a esa carpeta.

## `/titi:hotfix` — la capa de reparación
 
Estructura cada conversación de bug en dos fases gobernadas por
**10 mandamientos**: 1–5 son el diagnóstico del ingeniero (síntoma literal,
condición de reproducción, comportamiento esperado, fuentes de verdad y la
**hipótesis del gap** — el sello de Tití), 6–10 son la ejecución
disciplinada del modelo (test que falle primero, causa raíz, evidencia,
higiene de contexto, sin verificación → no se despacha). Detalle completo
en la [skill](skills/hotfix/SKILL.md).
 
Cada fix exitoso deja:
 
- un reporte auditable en `titi_output/fixes_applied/` — la bitácora de
  hipótesis confirmadas y refutadas de tu equipo, y
- un **commit trazable** (ofrecido, nunca forzado) con git trailers:
```
fix(auth): redirigir sesiones expiradas a /login
 
Resolved-by: Tití <titi-hotfix v0.1.0>
Titi-Hypothesis: refuted
Titi-Report: titi_output/fixes_applied/2026-07-11-session-timeout.md
```
 
Lo que hace tu historial consultable con git plano:
 
```bash
# ¿Cuántos fixes resolvió Tití este trimestre?
git log --since="3 months ago" --grep="Resolved-by: Tití" --oneline | wc -l
```
 
La metodología es **recursiva**: cuando una sesión se contamina, Tití
imprime un prompt de relevo listo para copiar con exactamente la estructura
de los mandamientos 1–5. La salida de un Tití fallido es un prompt Tití.
 
## Los artefactos de Tití se versionan. Siempre.
 
Todo lo que Tití produce vive en `titi_output/` y **viaja con el repo**:
los mapas son conocimiento estructural compartido, los reportes de fix son
la pista de auditoría del equipo. Nada de esto es output descartable de
build — es memoria del proyecto. Poner `titi_output/` en `.gitignore` es
una desviación de la metodología, y las skills lo señalarán.
 
## Tití y las metodologías macro (BMAD, Spec-kit, BMALPH...)
 
Tití no compite con marcos de proceso — opera en otra capa:
 
```
Metodología macro → qué construir y en qué orden        (nivel proceso)
Tití              → cómo comunicarle cada tarea a Claude (nivel conversación)
Vibe coding       → ninguna capa, caos puro
```
 
**Si ya tienes una metodología macro**, Tití convive como un **inquilino**:
se instala dentro de tu proceso sin exigirle cambios al edificio. Los marcos
macro te dan fases, specs y stories — pero cuando el ingeniero se sienta a
ejecutar una tarea concreta, queda solo frente a Claude. Tití habita
exactamente ese vacío.
 
**Si tu proyecto nació sin metodología** — como tantos — Tití funciona
igual de bien por sí solo. Es la puerta de entrada más barata a trabajar
con disciplina, y si algún día adoptas un marco macro, Tití ya está ahí,
listo para mudarse como inquilino.
 
**Filosofía de artefactos:** las metodologías macro son dueñas de los
documentos del proyecto (PRDs, constituciones, specs); Tití los *consume*
como fuentes de verdad y produce solo artefactos del tamaño de una
conversación — el mapa de diseño, el diagnóstico, el reporte del fix.
Specs proporcionales: nunca un mazo para romper una nuez.
 
## Respaldo
 
Los mandamientos de ejecución (6–10) están alineados con la guía oficial
de Anthropic; los de diagnóstico (1–5) nacen de práctica empírica en
proyectos reales y convergen con esa guía — con un aporte propio: la
**hipótesis del gap**, que exige al ingeniero un acto de razonamiento
antes de delegar.
 
El contexto de la industria refuerza el caso: la adopción de IA está en
máximos históricos mientras la confianza en el output de IA sigue cayendo,
y la frustración #1 reportada es código que está *"casi bien, pero no del
todo"*. Lo que los equipos dicen necesitar es evidencia y verificabilidad —
exactamente la capa que Tití empaqueta en cada conversación.
 
Referencias oficiales:
 
- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) — docs oficiales
- [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) — blog de ingeniería de Anthropic
- [Anthropic Academy](https://anthropic.skilljar.com/) — cursos oficiales (Claude Code 101, Agent Skills, Subagents)
## Estado del proyecto y contribuciones
 
- **v0.x — en construcción.** Las skills se están calibrando contra bugs
  reales, sistemas reales (incluyendo un servicio en producción con 116
  features) y prototipos reales.
- La v1.0 se oficializará cuando las skills hayan sido probadas en
  suficientes casos y la metodología quede congelada.
- ¿Ideas, casos de uso, resultados? Abre un
  [issue](../../issues) — especialmente valiosos los reportes de
  "usé Tití en esto y pasó esto".
## Licencia
 
[MIT](LICENSE) — usa, modifica y comparte libremente, conservando la
atribución.
 
---
 
*Tití — Prompting is all you need. La primera metodología de prompting
estructurado para Claude Code nacida en Latinoamérica.* 🇨🇴
