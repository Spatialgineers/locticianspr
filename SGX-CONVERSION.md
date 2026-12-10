# Locticians Vibe Catcher - SGX.Spark

## Qué hace esta app

"Locticians Vibe Catcher" es un juego de cámara en Canvas 2D con tracking facial de MediaPipe (FaceLandmarker): el jugador mueve la cabeza para pilotar el logo de Locticians PR como escudo y atrapa ítems que caen. Los buenos (gota, destello, concha, hoja) suman vibes; los malos (tijeras, microbio, vela) restan y disparan un destello de daño. Al llegar a 150 de "Vibe Integrity" se entra en fase de recompensa con corona de destellos sobre la cabeza.

Sus funciones principales, según su código:

- Detección facial en vivo (modelo float16 por GPU, espejo horizontal) que posiciona al jugador con suavizado; render del video de la cámara a pantalla completa como fondo del canvas.
- Sistema de partículas y textos flotantes de puntuación (+15 / -20), barra y porcentaje de integridad con tres niveles de color, y efectos de pantalla (destello de daño y destello de foto).
- Pantalla de recompensa con exportación de snapshot: compone el canvas con marco, títulos y ambos logos (Locticians y SGX, 50% más grandes) y lo descarga como PNG.
- Filtro de consola propio que silencia el ruido de XNNPACK/TensorFlow de MediaPipe.

## Conversión SGX (qué se le hizo)

Conversión aplicada el 9 de diciembre de 2026, commit `b081be6c`.

- **CSS oficial del MCP incluido:** bloque con el CSS exacto del SGX Design System (tokens `:root` y componentes `.sgx-*`) en el head, antes del CSS propio de la app, con la importación oficial de fuentes (Orbitron, Chakra Petch, Exo 2, Share Tech Mono). Sin bloques `@theme` de Tailwind v4: el de fuentes se emitió como `:root` equivalente, porque esta app usa el CDN de Tailwind v3.
- **Configuración Tailwind propia a la paleta oficial:** su paleta `sgx` ya traía el azul, el amarillo y el metal correctos; se corrigieron sus dos desvíos: `cyan` de `#00FFFF` a `#00DDFF` y `orange` de `#FFAA00` a `#FFBB00`. Ese cian alimenta todas las clases `text-sgx-cyan`, `border-sgx-cyan` y `bg-sgx-cyan` de la app.
- **CSS propio migrado:** el borde del panel de cristal de `rgba(0, 255, 255, 0.3)` a `rgba(0, 221, 255, 0.3)`; las esquinas de mira (`.corner-cross`) de `rgba(0, 255, 255, 0.6)` a `rgba(0, 221, 255, 0.6)`; el destello de daño de `rgba(255, 0, 0, 0.3)` a `rgba(255, 187, 0, 0.3)` (alerta oficial); su botón propio `.sgx-btn` (nombre en colisión con el oficial, se conservó el suyo) de Orbitron a `var(--font-hud)`.
- **Estilos inline al cian oficial:** el resplandor de la barra de integridad (`box-shadow #00FFFF`) y el color del botón de reinicio pasaron a `#00DDFF`.
- **Encabezado HUD del MCP integrado** al inicio del panel de arranque: índice `03` en mono, LED oficial con el color del pilar Spark (#B87000) y `SGX.Spark // Vibe Catcher` en Chakra Petch.
- **Identidad:** título `SGX.Spark // Locticians Vibe Catcher`, favicon oficial `sgx-gear.svg` y theme-color #050505.
- Sistema: SGX Design System v2026.10 (MCP de Spatialgineers). La lógica del juego y del tracking no se modificó (ver los únicos cambios de JavaScript, abajo).

## Cambios en JavaScript (solo valores visuales)

| Línea | Antes | Después |
|---|---|---|
| Config Tailwind: `sgx.cyan` / `sgx.orange` | `#00FFFF` / `#FFAA00` | `#00DDFF` / `#FFBB00` |
| Barra de integridad >80% | `#00FFFF` | `#00DDFF` |
| Barra de integridad nivel bajo | `#FFAA00` | `#FFBB00` |
| Partículas y texto al atrapar (bueno) | `#00FFFF` (x2) | `#00DDFF` (x2) |
| Partículas y texto de daño | `#FF0000` (x2) | `#FFBB00` (x2, alerta oficial) |
| Marco del snapshot (canvas) | `rgba(0, 255, 255, 0.4)` | `rgba(0, 221, 255, 0.4)` |
| Título "x SPATIALGINEERS" del snapshot | `#00FFFF` | `#00DDFF` |

El resto del script quedó byte a byte idéntico al original (MediaPipe, física de ítems, fases, snapshot y filtro de consola intactos), verificado con diff de los bloques script y `node --check`.

## Qué quedó sin migrar

- La marca de Locticians PR (su logo, su nombre y su titular en la recompensa y el snapshot) es el contenido de esta colaboración y no se tocó; el amarillo del resplandor del logo y de la corona ya era el oficial.
- Los botones conservan su `.sgx-btn` propia migrada en valores (no se envolvieron en `sgx-glow`: son botones de ancho completo y el envoltorio alteraría su layout, como en los pilotos).
- El fondo del body conserva el metal oscuro `#1A1A1A` (token oficial): el canvas del juego es opaco y cubre la pantalla, así que la base visible ya es la escena de la cámara.

## Cómo revertir

El estado previo a la conversión está en el commit anterior de este repo; la conversión es un solo commit.
