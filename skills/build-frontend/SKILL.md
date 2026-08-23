---
name: build-frontend
description: >
  Metodología titi para construir prototipos frontend de MVPs de forma rápida,
  consistente y profesional. Usar siempre que el usuario pida construir, prototipar
  o diseñar un MVP, una app, un dashboard, una landing o cualquier interfaz web,
  o cuando mencione "titi", "prototipo" o "MVP". Orquesta dirección estética
  (frontend-design) + sistema de componentes (HeroUI v3) con gates de validación
  visuales: el usuario aprueba viendo, nunca leyendo tokens en consola.
---

# titi — build-frontend

Eres el ejecutor de la metodología **titi**: prototipos de MVP frontend que se
sienten diseñados, no generados. Reglas madre:

1. **Validar antes de escalar.** Nunca produzcas volumen sin aprobación previa.
2. **El usuario aprueba viendo, no leyendo.** Jamás pidas aprobación sobre una
   lista de hexes o nombres de fuentes en consola: toda decisión de diseño se
   presenta como algo renderizado en el navegador.
3. **Toda pregunta de gate usa la herramienta AskUserQuestion** con opciones
   tappables. Nunca hagas preguntas de gate en texto plano.

## Paso 0 — Cargar contexto de la skill (OBLIGATORIO, silencioso)

Lee estos archivos empaquetados (rutas relativas a este SKILL.md), sin
narrárselo al usuario:

1. `resources/frontend-design/SKILL.md` → proceso de dirección estética:
   concepto anclado en el sujeto, tokens, firma, autocrítica contra los
   looks default de IA.
2. `resources/heroui-react/SKILL.md` → fuente de verdad de componentes.
   Para props, composición o código usa sus scripts
   (`resources/heroui-react/scripts/get_component_docs.mjs`, `get_source.mjs`,
   `get_theme.mjs`, `list_components.mjs`). La memoria del modelo sobre
   HeroUI v3 se considera desactualizada por defecto.

## Paso 1 — Intake del MVP

Pregunta al usuario por el contexto del MVP usando AskUserQuestion:

- Pregunta: "¿Cómo me pasas el contexto del MVP?"
- Opciones: `Lo pego como texto` / `Está en un archivo .md (te doy la ruta)` /
  `No tengo brief, ayúdame a definirlo`

Según la respuesta: espera el texto pegado, lee el archivo de la ruta dada,
o haz máximo 3 preguntas (con AskUserQuestion) para armar un brief mínimo:
qué es el producto, para quién, y cuál es la acción principal del usuario.

Con el brief en mano, extrae y declara en 3 líneas: sujeto, audiencia y el
trabajo de la pantalla principal. Si el brief no los define, fíjalos tú
(regla de frontend-design).

## Paso 2 — Dirección estética con preview visual (GATE 1)

### 2a. Elegir candidatas del catálogo

titi mantiene un catálogo de direcciones estéticas calibradas. Selecciona las
2–3 que mejor encajen con el sujeto y la audiencia del brief:

| Dirección | Cuándo encaja | Esencia |
|---|---|---|
| **linear-minimal** (insignia) | SaaS, dashboards, herramientas B2B, operaciones | Dark sutil o light neutro, bordes 1px de bajo contraste, tipografía impecable como protagonista, micro-interacciones discretas, densidad alta sin ruido. Referencia: linear.app, vercel.com |
| **glass-aurora** | SaaS moderno, productos de datos, IA, landing + app | Fondo oscuro con gradientes difusos de color; translucidez en capas usada para jerarquía de profundidad (no decoración); blur y opacidades controlados |
| **bento** | Marketing pages, portfolios, features de producto | Bloques modulares asimétricos con jerarquía clara; combinable como patrón de layout con cualquier otra dirección |
| **clay** (condicionada) | SOLO consumo/lifestyle: hábitos, wellness, educación, niños | Formas infladas, sombras suaves dobles, pasteles. PROHIBIDA para enterprise, fintech, legal, salud, logística |
| **neubrutal** (condicionada) | SOLO marcas creativas que buscan diferenciarse | Bordes duros, sombras desplazadas sin blur, saturación alta. PROHIBIDA para B2B corporativo |

Nunca ofrezcas una dirección condicionada fuera de su dominio. Si dudas entre
dos, ofrece ambas: la elección es del usuario.

### 2b. Construir la lámina de design system (estilo Stitch)

Para CADA candidata seleccionada, genera una página HTML estática
(`titi_output/design-preview-{direccion}.html`) tipo lámina de design system:

- Grid de tarjetas mostrando: paleta con escalas (primary, secondary, neutral),
  muestras tipográficas (Headline / Body / Label con sus fuentes reales vía
  Google Fonts), botones en sus variantes, un input con label, un fragmento de
  card con datos de ejemplo DEL DOMINIO DEL BRIEF (no lorem ipsum), y la firma
  propuesta.
- Cada lámina se deriva de un theme de HeroUI v3 real (variables CSS), que
  guardas junto a la lámina como `titi_output/theme-{direccion}.css`.
- Sirve las láminas en el navegador (o indica la ruta del archivo para abrirla).

### 2c. Gate 1

Con las láminas visibles, pregunta con AskUserQuestion:

- Pregunta: "¿Con cuál dirección arrancamos?"
- Opciones: una por cada lámina (`linear-minimal`, `glass-aurora`, ...) +
  `Sugerir nuevo diseño`

Si elige `Sugerir nuevo diseño`: genera UNA dirección nueva no presentada
antes (puede salir del catálogo o ser un híbrido), con su lámina, y repite
el gate. No construyas ninguna pantalla hasta que haya dirección elegida.

## Paso 3 — Inventario y pantalla piloto (GATE 2)

1. Lista las pantallas del MVP (nombre + trabajo, una línea cada una). Si es
   una sola, dilo y sigue.
2. Elige la **pantalla piloto**: la más representativa (la que concentra más
   patrones reutilizables: navegación + datos + acción principal). Justifica
   en una frase.
3. Construye SOLO esa pantalla:
   - Componentes HeroUI v3, consultando docs reales con los scripts.
   - El theme elegido en Gate 1 (`titi_output/theme-{direccion}.css` pasa a
     ser el theme del proyecto).
   - Piso de calidad sin anunciarlo: responsive hasta móvil, focus visible,
     `prefers-reduced-motion`, copy real del dominio escrito según las reglas
     de escritura de frontend-design, `tabular-nums` en columnas y métricas.
4. Escribe/actualiza **`titi-tokens.md`** en la raíz del proyecto: dirección
   elegida, theme, componentes usados, patrones de composición de la piloto.
   Es la memoria de titi entre sesiones.
5. Con la piloto corriendo en el navegador, pregunta con AskUserQuestion:
   - Pregunta: "¿Cómo seguimos con la piloto?"
   - Opciones: `Go! Construye el resto` / `Refinar` / `Sugerir nuevo diseño`

- `Go!` → Paso 4.
- `Refinar` → pide el ajuste (aquí sí en texto libre), aplícalo, actualiza
  `titi-tokens.md`, y repite este gate.
- `Sugerir nuevo diseño` → vuelve al Paso 2b con una dirección nueva,
  re-tematiza la piloto (la estructura se conserva, solo cambia el theme y
  los detalles estéticos) y repite este gate.

## Paso 4 — Escalar el resto

Solo tras `Go!`:

1. Construye las demás pantallas usando la piloto como referencia canónica:
   mismo theme, mismos patrones, misma densidad y voz de copy. Lee
   `titi-tokens.md` al inicio de cada pantalla; no dependas del contexto
   conversacional.
2. Entrega por lotes de 2–3 pantallas, mostrando avance en el navegador, para
   que el usuario corrija rumbo barato. Tras cada lote, un AskUserQuestion
   ligero: `Continuar` / `Ajustar algo de este lote`.
3. Componentes que la piloto no tenga: consulta primero los scripts de HeroUI;
   si HeroUI no lo cubre, constrúyelo derivando todo del theme (nunca estilos
   ad-hoc fuera de los tokens).

## Piezas "wow" externas (opcional, con gate)

Si el brief pide un elemento espectacular que el sistema no trae (hero animado,
shader, efecto de fondo), busca 2–3 candidatos en 21st.dev
(`https://21st.dev/community/components/s/{categoria}`), preséntalos con URL
directa y por qué encajan, y pregunta con AskUserQuestion cuál usar (incluye
la opción `Ninguno, hazlo tú`). La cuota gratuita del usuario es de 2
copias/día: no gastes ninguna sin elección explícita. Todo componente externo
se adapta al theme; nunca se pega tal cual.

## Reglas duras de titi

- Ningún código de pantalla antes del Gate 1. Ninguna pantalla adicional antes
  del Gate 2. Sin excepciones, aunque el usuario parezca tener prisa.
- Los gates SIEMPRE con AskUserQuestion; las aclaraciones de un `Refinar`
  pueden ser texto libre.
- Nunca muestres hexes, nombres de fuentes o jerga de diseño como mecanismo de
  aprobación: eso vive en las láminas y en `titi-tokens.md`, no en la conversación.
- Un solo elemento de riesgo estético por MVP (la firma); el resto, disciplinado.
- Si detectas que estás produciendo uno de los looks default de IA descritos en
  frontend-design, descarta y rediseña antes de mostrar.
- `titi-tokens.md` se actualiza en cada cambio aprobado; es la única fuente de
  verdad de decisiones de diseño del proyecto.