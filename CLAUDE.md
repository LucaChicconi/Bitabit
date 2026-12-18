# BitaBit

Material de estudio interactivo y gamificado para la materia **Técnicas de Diseño de Algoritmos**.
Pensado para que otros estudiantes recorran los temas evitando las "asperezas didácticas"
del curso (empezar por la intuición, no por el formalismo).

## Qué es, técnicamente

- **Una página HTML** (`index.html`) + **una hoja de estilos** (`bitabit.css`), sin build.
  HTML y JS viven en el HTML; todo el estilo vive en `bitabit.css`. Se abre con doble clic.
- Fuentes locales en `fonts/` (Big Shoulders Display, Albert Sans, JetBrains Mono; .woff2
  variables, subset latin + griego en JetBrains Mono para la Θ; licencia SIL OFL con su texto al
  lado). Declaradas con `@font-face` en `bitabit.css`. Todo anda offline.
- El progreso del estudiante se guarda en `localStorage` (clave `bitabit.v1`).
- Estética **Sakura Chroma**, definida en `design.md` (fuente de verdad del estilo): catálogo de
  casetes impreso en papel crema, tinta marrón, seis primarios, títulos en Big Shoulders 900 en
  mayúsculas, bordes de 1.5px en tinta, cero redondeos salvo los "pétalos" circulares, única
  sombra 8px 8px 0 tinta, textura de puntos de imprenta. Sin itálica: el énfasis es color/peso.

## La mecánica de juego

- **Mapa / árbol de habilidades** como pantalla de inicio: los temas son nodos agrupados en
  Fundamentos · 1º Parcial · 2º Parcial. El árbol refleja el grafo de dependencias entre temas.
- **Pase Bit** = la puerta de cada tema. Un desafío corto (quiz) que repasa los prerrequisitos.
  Al aprobarlo se desbloquea el tema. Es la *llave*, y es **reproducible**: si se borra el
  navegador, el estudiante vuelve a pasarlo y entra de nuevo (no queda trabado).
- **Bits** = la recompensa/puntaje. Se ganan (+100) al aprobar la **autoevaluación** de un tema.
  Son progreso acumulado, NO la llave: perderlos no bloquea nada.
- **Regla de acceso a un tema** (alcanza con UNA de las dos vías):
  1. Tener aprobadas las autoevaluaciones de sus prerrequisitos (`completed`) → se abre directo.
  2. Si no, aprobar su Pase Bit → queda en `S.unlocked`.
- Estados: `available` (falta alguna vía; se puede rendir el Pase Bit) → `unlocked` (abierto)
  → `completed` (autoevaluación aprobada). Los temas `free` arrancan `unlocked`.
  No hay estado "bloqueado": el Pase Bit siempre se puede rendir.

## Molde de cada ficha de tema (profundidad: "guía conceptual")

Secuencia fija, pensada para bajar la aspereza (intuición primero):

1. Idea en una frase
2. ¿Cuándo lo uso? (señales de reconocimiento)
3. La técnica paso a paso (receta)
4. Ejemplo resuelto (con visualización cuando aporta)
5. Cómo demostrar correctitud (engancha con la ficha de Demostraciones)
6. Complejidad
7. Errores comunes / asperezas
8. Ejercicios de la práctica (mapeados, con pistas desplegables)
9. Autoevaluación (quiz que otorga los Bits)

## Arquitectura del código (dentro de index.html)

- `TOPICS` : objeto con todos los temas (id, título, grupo, prerrequisitos `pre`, `free`, `ready`).
- `PASE`   : preguntas del Pase Bit por tema.
- `CONTENT`: función por tema que devuelve el HTML de su ficha.
- `AFTER`  : función por tema que corre *después* de montar la ficha (monta quizzes y visualizaciones).
- Helpers reutilizables: `mountQuiz()` (autoevaluación + Bits), `qEl()` (una pregunta),
  `openPaseBit()/gradePase()`, `renderMap()/nodeEl()`, `statusOf()`, `toast()`.
- Visualizaciones de Divide & Conquer: `mergeSortViz()` (merge sort paso a paso) y
  `masterCalc()` (calculadora del Teorema Maestro).

### Para agregar un tema nuevo

1. En `TOPICS`, poné su `ready:true` y revisá sus `pre`.
2. Agregá su entrada en `PASE` (repaso de los prerrequisitos).
3. Escribí `CONTENT['<id>'] = () => \`...\`` siguiendo el molde de 9 secciones.
4. En `AFTER['<id>']`, llamá a `mountQuiz('quiz-<id>','<id>', [...preguntas...])`
   y a cualquier visualización propia.
5. Mantené la convención de clases CSS existentes (`.block`, `.card`, `.steps`, `.warn`, etc.).
   Si hace falta un estilo nuevo, va en `bitabit.css` siguiendo `design.md`, no inline.
   Ojo: no pongas `text-transform:uppercase` en elementos con notación matemática
   (las variables a, b, d cambian de significado).

## Estado actual (prototipo)

Completos:
- `fund-ind`  — Inducción, Recursión y Recurrencias
- `fund-demo` — Demostrar correctitud de recursivos
- `dyc`       — Divide & Conquer (con visualizaciones estrella)

Pendientes (aparecen en el mapa como "EN CONSTRUCCIÓN", `ready:false`):
- 1º Parcial: Backtracking, PD Top-Down, PD Bottom-Up y Reconstrucción, Greedy
- 2º Parcial: Grafos Representación, Recorridos (DFS/BFS), AGM (Prim/Kruskal),
  Dijkstra/Bellman-Ford, Floyd y DAGs, Flujo

## Fuentes de contenido

El mapeo completo tema ↔ práctica está en `mapa-temas.md` (doc del proyecto de claude.ai).
Las guías de ejercicios reales son las prácticas 0 a 6 (PDFs) + el apunte de demostraciones.
Al escribir cada ficha, mapear los ejercicios de la práctica correspondiente con pistas,
sin reproducir enunciados completos: resumir y guiar.

## Pendiente a futuro (fuera del alcance del prototipo)

- Integrar los **laboratorios** (ejercicios de programación competitiva en Codeforces).
- Posible mejora: más visualizaciones (DFS/BFS animado, Dijkstra paso a paso, llenado de
  tablas de PD) en los temas donde más rinden.

## Convenciones

- Idioma: español rioplatense (voseo), tono cercano pero preciso.
- No romper la persistencia: si cambiás la forma de `TOPICS`/estado, versioná la clave de
  localStorage (`bitabit.v1` → `v2`) o migrá, para no dejar a los usuarios con datos corruptos.
