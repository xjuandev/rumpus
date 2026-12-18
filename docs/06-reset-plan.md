# Plan por fases — Reset 2D "The Forgotten Garden"

Plan para el brief [05-reset-brief.md](05-reset-brief.md) y la imagen de referencia
[05-reset-concept.webp](05-reset-concept.webp). Escrito el 18 dic 2026.

**Estado (decisión #28):** se empieza **desde cero**. El repo de GitHub se reemplazó por un único commit con
solo este brief, este plan y la imagen; no se entrega la versión 3D. El código anterior solo queda en local
(rama `legacy-3d`, etiqueta `pre-reset-3d`) como consulta: **no se reutiliza**. Las columnas "se queda" y "se adapta"
de la sección 3 pasan a ser solo ideas que se pueden volver a escribir, no código que se conserva. Los choques B–I
siguen esperando respuesta.

---

## 1. Qué pide el brief, en una línea por bloque

- **Cambio de rumbo:** fuera el 3D (`@pixi/3d`), el tablero 5 × 4 en serpiente, las casillas fijas (Trampa, Tesoro,
  Misterio…), escaleras, portales y empujones. Entra un **mapa ilustrado en 2D (PixiJS)**: un grafo de 20 nodos con
  caminos que se ramifican y **pasadizos secretos** que se descubren.
- **Casillas neutrales:** al caer, un **Director de Eventos** decide qué pasa (Trampa, Beneficio, Equipo, Rival,
  Oportunidad, Mundo), según el contexto real de la partida. Hay 12 plantillas y un catálogo cerrado de efectos.
- **OpenUI es lo central:** cada situación trae su propia interfaz (revelar evento, elegir, decisión de equipo,
  comparar rutas, descubrir pasadizo, habilidad, cambio de mundo, reto). Los datos son reales y el motor valida.
- **Gemini como Director de Juego:** propone eventos, pasadizos, modificadores temporales de nodo, un **Micro Shift**
  tras cada turno y un **Major World Shift** tras cada ciclo. Nunca decide el dado, el movimiento ni quién gana.
- **Un mundo pulido:** *The Forgotten Garden*, con varias condiciones de mundo sobre el mismo mapa.
- **Solo (1 humano + 3 bots)**, SQLite con restauración, inglés y español, escritorio y móvil.
- **Arte:** libro de cuentos pintado a mano (acuarela, gouache, papel), la paleta del §3.3, peones de colores simples.

## 2. Choques con lo ya decidido: el dueño decide

Según el README, `04-decisions.md` manda sobre los specs. Este brief contradice varias decisiones vigentes. Sin
respuesta a estos puntos no se puede arrancar con seguridad.

| # | Choque | Recomendación |
| --- | --- | --- |
| A | **Fecha.** La entrega es el **sábado 19 dic** y el cierre el **20 dic, 11:59 p. m. PT**. El MVP del brief son unos **9 a 13 días** de trabajo (sección 5). No cabe antes del cierre. | **Opción 1 (recomendada):** entregar a tiempo la versión que funciona (3D, commit `eedda4b` + los arreglos de hoy) y hacer el reset después, como el MVP de verdad. **Opción 2:** un "corte de demo" del reset en 1,5 días (sección 6), con riesgo alto de entregar un juego a medias. |
| B | **Flota de agentes** (§23). Las decisiones #6 y #21 dicen que no hay flota. | Trabajar en secuencia, una fase tras otra, en esta misma sesión. Subagentes solo si el dueño los pide. |
| C | **Pruebas** (§28). La decisión #6 dice que no hay pruebas. | Sin suite de pruebas. Se amplía `pnpm simulate` (cientos de partidas con bots) con chequeos del grafo, de los eventos y del equilibrio, y se juega un turno real en el navegador al final de cada fase. |
| D | **Arte pintado a mano.** Con código no se puede pintar una ilustración de esa calidad. La imagen 05 sirve de referencia de estilo, pero no como fondo: es de baja resolución y trae texto y paneles encima. | **Que el dueño aporte el mapa:** una ilustración limpia del *Forgotten Garden* (sin texto, unos 2400 × 1600, vista cenital ligeramente inclinada, caminos de tierra visibles, sin marcadores de nodo). Yo pongo encima los nodos, caminos, peones y efectos con Pixi 2D. Mientras tanto: fondo procedural "pintado" (texturas de pincel en canvas), que ya probamos. |
| E | **OpenUI por situación** (§16) contra la decisión #5 (un programa por mundo, para cuidar la cuota). | **Híbrido:** el programa por mundo sigue siendo la biblioteca de momentos. **Además**, solo para eventos del humano, se genera un programa OpenUI pequeño por evento (la carta y su interacción), con tope por partida, caché por plantilla y variación, y respaldo compuesto. Los eventos de los bots usan el catálogo sin llamar al modelo. Son unas 3 o 4 generaciones extra por partida. |
| F | **Qué hacer con lo ya hecho.** Hay trabajo **sin commit** de ayer: estilo de cuento en 3D, panel claro y anillos de destino solo al elegir ruta. | Commit como **punto de control** en `main` y una etiqueta `pre-reset-3d`. El panel claro y el kit de momentos se reutilizan; el 3D se retira en la Fase 1. |
| G | **Cartas de habilidad y Renombre.** El brief no los menciona y pide "sin inventarios complejos". | Quitar el inventario de cartas: los beneficios pasan a ser estados, fichas Bond o mejoras de habilidad. El Renombre se quita de la interfaz; se puede dejar como desempate interno. |
| H | **Modo Friends** (TV + móviles). El brief lo deja para la Release 3. | Mantenerlo compilando sobre el mismo motor, pero no pulirlo ni mostrarlo en la demo. |
| I | **Equilibrio en Solo.** En 200 partidas simuladas, el equipo rojo gana solo el **29 %** (el compañero no puede ganar y los dos rivales sí). | Corregirlo en la Fase 2 con el simulador, por ejemplo con un compañero que ayude más (Bond y Cover) o con un pequeño ajuste del recorrido. Meta: entre 42 % y 50 % con un humano de nivel bot. |

## 3. Auditoría rápida: qué se queda, qué se adapta, qué se reemplaza

| Se queda tal cual | Se adapta | Se reemplaza |
| --- | --- | --- |
| Socket, salas, `store.ts` (SQLite), `limits.ts`, banco de mundos, `model.ts` (Gemini), `rng.ts` con semilla, i18n en/es, sonido y efectos, menú de pausa, layout 68/32 (`turn-shell.tsx`, panel claro), `pnpm simulate`, `check:programs` | `movement.ts` (ya cumple el §6.2: tirada completa, sin repetir nodo, se para en la meta; solo cambia el grafo que recorre) · `board.ts` → grafo con coordenadas, aristas ocultas o temporales y estados de pasadizo · `abilities.ts` (Scout → *Secret Sight* sobre pasadizos; Ward, Nudge y Omen casi iguales) · `memory.ts` (greed, cooperation y chaos ya existen) · Bond y estados · `bots.ts` (eventos y pasadizos) · `views.ts` · `openui-tools.ts` · kit de momentos (`player-library.tsx`) · `game-master.ts` y `generate.ts` (contratos nuevos) | `board3d-*.ts` y la dependencia `@pixi/3d` → renderizador **PixiJS 2D** · `tiles.ts` (efectos por tipo de casilla) → **Director de Eventos** + catálogo · `TILE_TYPES`, escaleras y portales · `shared/world.ts` (mutaciones de casilla) → `WorldShiftProposal` · mundos de respaldo de 3 temas → *Forgotten Garden* + condiciones · componentes ligados a casillas (`TreasureSpread`, `RumbleShake`; la Cerradura de Runas puede volver como "Reto interactivo") · tablero SVG (solo queda como respaldo si WebGL falla) |

## 4. Contratos que se fijan primero (Fase 0)

- **`MapSpec`** (datos, versionado): `nodes[{ id, x, y, region, landmark? }]`,
  `edges[{ id, from, to, kind: main|branch|secret, state: hidden|discovered|open|closed, temporary?, expiresAt?,
  visibleTo: all|team }]`, `start` y `finish`. El grafo decide el movimiento; `x` e `y` solo sirven para dibujar.
- **`NodeModifier`:** `{ node, kind: unstable|reward|clue|danger|rest|anomaly, expiresAfter }`. Siempre temporal.
- **`EffectId`** (catálogo cerrado, §9.5): `APPLY_SHIELD`, `APPLY_ROOTED`, `APPLY_BLESSED`, `GAIN_BOND`, `SPEND_BOND`,
  `REVEAL_PASSAGE`, `OPEN_EDGE`, `CLOSE_EDGE_TEMP`, `PLACE_MODIFIER`, `REMOVE_MODIFIER`, `REVEAL_CLUE`,
  `ABILITY_BOOST`, `START_CHALLENGE`, `WORLD_CONDITION`. Cada uno con parámetros acotados y duración.
- **`EventTemplate`:** `{ id, category, scope: self|teammate|team|opposing_team|all_players, interaction:
  reveal|choice|team|discovery|challenge|world, choices[{ effects[], cost? }], eligibility(ctx), weight(ctx) }`.
- **`EventProposal`** (Gemini → motor): `templateId`, una variación entre las permitidas, la narración en el idioma de
  la sala y la intención de interfaz. El motor valida, aplica y registra.
- **`WorldShiftProposal`** y **`MicroShiftProposal`:** condición de mundo, como mucho 2 mutaciones del grafo (o 1 en
  el Micro), modificadores de nodo y narración. Se acepta solo si **todo nodo alcanzable sigue teniendo una ruta a
  la meta** y solo hay aristas hacia adelante.
- **`GameplayUIProposal`** (§16.4) → un programa OpenUI cuya raíz es el momento `Resolve` y cuyas acciones son
  comandos tipados (`choose_event_option`, `investigate_passage`…) que valida el servidor.
- **Comandos de participante:** los mismos para humanos y bots (`roll`, `choose_route`, `use_ability`, `use_bond`,
  `resolve_event`). Esto prepara el modo multijugador sin construirlo todavía.

## 5. Fases

Cada fase termina con un juego que arranca. La verificación es `pnpm typecheck`, `pnpm build` y `pnpm simulate`, más
un turno real en el navegador. Las estimaciones son de trabajo efectivo.

### Fase 0 — Punto de control, auditoría y diseño (≈ ½ día)
- Commit y etiqueta `pre-reset-3d` (choque F).
- `docs/` en el repo con lo que pide el §24: auditoría (sección 3 ampliada), reglas v2, especificación del grafo,
  art bible (paleta del §3.3, fuentes, texturas, peones), especificación de interacción OpenUI, especificación del
  Game Master y roadmap.
- **Bocetos en papel**, en un lienzo como el de la revisión de diseño:
  - el mapa del *Forgotten Garden* con sus 20 nodos, 3 bifurcaciones y 2 pasadizos candidatos;
  - el diagrama del grafo;
  - la pantalla principal;
  - las cartas Trampa, Beneficio, Equipo y Oportunidad;
  - el descubrimiento de un pasadizo;
  - el World Shift;
  - el panel de decisión.
- **Puerta:** el dueño aprueba los bocetos y el grafo antes de escribir código de juego.

### Fase 1 — Mapa como grafo + PixiJS 2D (≈ 1,5 días)
- `shared/map.ts` con `MapSpec` y el mapa del *Forgotten Garden* como datos, más su validación (conectividad,
  solo hacia adelante, ids únicos).
- `board.ts` y `movement.ts` sobre el grafo nuevo: aristas ocultas, descubiertas, abiertas y cerradas. Sin
  escaleras ni portales.
- Renderizador 2D (`src/board2d/`): `MapLayer` (ilustración de fondo, o procedural mientras no llegue el arte),
  `PathLayer` (caminos pintados y pasadizos como un rastro tenue), `NodeLayer` (marcas de piedra sin tipo),
  `PawnLayer` (4 peones de color con una marca por compañero), `RouteHighlight` y un `EffectsLayer` con la
  revelación de un pasadizo. Se quita `@pixi/3d`.
- **Aceptación (§24, Fase 1):** un movimiento completo y legal se ve y se puede jugar, incluida la revelación de un
  pasadizo.

### Fase 2 — Motor Solo sobre el grafo (≈ 1 día)
- Casillas neutrales: el motor deja de mirar `tile`. Habilidades según el §8 (*Secret Sight* revela pasadizos
  cercanos). Bond (empieza en 2, máximo 3, una acción por turno). Estados: Shield, Rooted y Blessed (Cursed se queda
  si encaja).
- Bots: rutas, pasadizos y habilidades. El compañero apoya al humano y los rivales cooperan entre ellos.
- Equilibrio con el simulador (choque I).
- **Aceptación:** se juega una partida entera sin tocar los turnos de los bots, y la simulación termina el 100 % de
  las partidas sin movimientos rechazados.

### Fase 3 — Director de Eventos (≈ 1,5 días)
- `server/game/events/`: catálogo de 12 plantillas (3 Trampa, 3 Beneficio, 2 Equipo, 2 Oportunidad, 1 Rival y
  1 Mundo), efectos del catálogo cerrado, modificadores temporales de nodo y selección con pesos según el contexto
  (§10.1–10.3) y la semilla de la partida. Controla la repetición y evita bucles negativos y recompensas infinitas.
- Al menos una plantilla de cada tipo de interacción: dos opciones, con el compañero, revelar pasadizo,
  riesgo y recompensa, efecto inmediato y condición temporal.
- **Aceptación:** dos partidas que caen en el mismo nodo producen eventos distintos, válidos y relevantes. El
  simulador mide la distribución por categoría y que no haya bloqueos.

### Fase 4 — Experiencia OpenUI (≈ 2 días)
- Componentes nuevos en el kit: `EventReveal`, `EventChoice`, `TeamDecision`, `RouteComparison`,
  `SecretDiscovery`, `AbilityActivation`, `WorldReveal` e `InteractiveChallenge`, con el estilo de carta pintada
  (marco sobrio, color por categoría y siempre un icono o texto, nunca solo el color).
- Canal por evento (choque E): `GameplayUIProposal` → un programa pequeño validado con `programProblems` → stream
  al panel, con respaldo compuesto. Se registra el tiempo, la versión, el tipo y el resultado de la validación.
- Revelación de carta: el mapa se atenúa, se marca el nodo de llegada, la carta entra como papel y, tras la
  acción, se vuelve al tablero.
- **Aceptación:** el jugador completa al menos 5 interacciones realmente distintas (carta adaptativa, varias
  opciones, decisión de equipo, comparar rutas, pasadizo) más el World Shift.

### Fase 5 — Game Master Gemini (≈ 1,5 días)
- Contratos y prompts versionados: `EventProposal`, `SecretPassageProposal`, `NodeModifierProposal`,
  `MicroShiftProposal`, `WorldShiftProposal`, `WorldNarrative` y `GameplayUIIntent`.
- Condiciones del *Forgotten Garden* (The Garden Wakes, The Paths Forget…), cada una con su efecto mecánico.
- La memoria del mundo influye en lo que se crea, nunca en los resultados. Topes de cuota, tiempo máximo,
  respaldo y caché solo cuando el contexto es compatible.
- **Aceptación:** Gemini produce variaciones válidas y relacionadas con la partida real. Si se corta la clave, se
  sigue jugando con el respaldo.

### Fase 6 — Evolución del mundo y lo visual (≈ 1 día)
- Micro Shift visible: un camino se abre o se cierra, un nodo cambia de aspecto, aparece una pista.
- Major Shift: cambia la atmósfera (luz, partículas, paleta de la condición) y los caminos se pintan o se
  borran.
- Modificadores de nodo dibujados, tiempos de animación del §3.7 y mapa adaptable (en el móvil, el mapa arriba y el
  panel abajo).
- **Aceptación:** el tablero reacciona a lo que pasa sin perder legibilidad.

### Fase 7 — Persistencia y repetición (≈ ½ a 1 día)
- Migración versionada: el estado del grafo y de los pasadizos, los modificadores, los eventos y las decisiones van
  en las instantáneas que ya existen, y una tabla `generated_content_cache`. Restaurar sin repetir eventos.
  Semilla fija para la demo.
- **Aceptación:** se interrumpe una partida, se reinicia el servidor y se continúa exactamente igual.

### Fase 8 — Contenido y pulido (≈ 1 a 2 días)
- Más variaciones, onboarding contextual (§20.3), sonido, accesibilidad, revisión de en/es, rendimiento en móvil y
  guion de la demo (§29) con semilla fija.
- **Aceptación:** alguien que no conoce el juego lo juega sin que nadie le explique.

**Total aproximado: 10 a 13 días de trabajo.**

## 6. Si el dueño elige el "corte de demo" (choque A, opción 2)

Lo mínimo para mostrar la idea del reset antes del cierre, en unas 36 horas, sin pulir:
1. Fase 0 reducida: el grafo y un boceto aprobados en 1 o 2 horas.
2. Fase 1 con fondo procedural (sin ilustración).
3. Fase 2 sin ajuste fino del equilibrio.
4. Fase 3 con 6 plantillas en lugar de 12.
5. Fase 4 con 3 interacciones (carta con opciones, pasadizo y World Shift) sobre el kit actual.
6. Fase 5 reutilizando el generador de mundos actual adaptado a los contratos nuevos.

Riesgos: regresiones en las reglas, que el modo Friends se rompa, que no quede tiempo para grabar el video y que el
arte no se parezca a la referencia.

## 7. Cómo se ve el plan contra la demo del §29

| Paso de la demo | Fase |
| --- | --- |
| Partida Solo, 4 peones, 2 equipos, tablero ilustrado con ramas | 1, 2 |
| Tirar y elegir entre dos rutas legales | 1, 4 (`RouteComparison`) |
| Caer en un nodo neutral → carta adaptativa → decisión que afecta al compañero | 3, 4, 5 |
| Descubrir un pasadizo y verlo abrirse en el mapa | 1, 3, 4, 6 |
| Cerrar el ciclo → Major World Shift de Gemini → nueva condición → consecuencias en OpenUI | 5, 6 |
| Seguir jugando con oportunidades nuevas | todas |

## 8. Lo que necesito del dueño para empezar

1. Elegir la opción del choque A (entregar lo actual y hacer el reset después, o corte de demo).
2. Sí o no a las recomendaciones B a I (o sus cambios).
3. Si puede aportar la ilustración del mapa (choque D) y cuándo.
