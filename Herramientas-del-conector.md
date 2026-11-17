# Herramientas del conector

Las 73 herramientas que ve la IA, agrupadas por área. Las marcadas con 👁 solo miran (no cambian nada). Las marcadas con 🔒 tocan una impresora real y siempre piden tu aprobación.

La descripción completa de cada una (en inglés, como la lee la IA, con sus campos y un ejemplo) sale con `Pinocchio --mcp --guide`, o pidiéndole a la IA la herramienta `help`.

---

## Básicas

- `status` 👁 — qué está cargado: modo (sin ventana o en vivo), proyecto, pestañas, malla, esqueleto y qué haría deshacer. Es lo primero que llama la IA.
- `help` 👁 — lee la guía por tema: `overview`, `conventions`, `cad`, `assembly`, `sketch`, `features`, `mesh`, `print`, `calibration`, `projects`.
- `selection` 👁 — en vivo: lo que seleccionaste con el mouse (caras, aristas, sketches, planos), con los números que usan las demás herramientas.
- `undo` / `redo` — deshacer y rehacer los últimos 20 cambios. En vivo solo deshace lo de la IA.

## Plan y preguntas (con la app abierta)

- `plan` — lee o cambia el plan del proyecto: el objetivo y los pasos que ves arriba del chat. La IA pone el objetivo, agrega pasos y los marca hechos.
- `ask_user` — te hace preguntas en forma de encuesta en el chat (hasta 10, con opciones o para escribir). No se puede enviar hasta responder todas, y la IA recibe las respuestas.

## Proyectos y pestañas

- `project_new` — proyecto vacío (se deshace).
- `project_open` — abrir un `.pinocchio`.
- `project_save` — guardar el proyecto.
- `cad_tab_create` — nueva pestaña de diseño o de ensamble.
- `cad_tab_rename` — renombrar una pestaña.
- `cad_tab_delete` — borrar una pestaña con todo lo que tiene.

En vivo, abrir, crear y guardar proyectos está apagado: eso lo haces tú.

## Mirar y medir

- `view` 👁 — imagen PNG de la pieza, el ensamble, la malla o las piezas cortadas, con los números de caras o aristas y resaltes. Vistas iso, frente, arriba, lados, atrás, abajo o cualquier ángulo.
- `measure` 👁 — medidas, distancias, ángulos, radios y centros entre caras, aristas y puntos.
- `viewer` 👁 — en vivo: revisa el visor de la app (qué dibuja, FPS, tiempos, captura tal como lo ves, aceleración GPU, pruebas de velocidad).

## Leer un diseño

- `cad_design` 👁 — operaciones en orden, sketches, parámetros y piezas resultantes (tamaño, volumen); con `detail` el JSON de cada operación.
- `cad_geometry` 👁 — caras y aristas numeradas, qué operación las hizo, tipo, normal, centro, área o largo. Se puede filtrar, por ejemplo, solo caras que miran hacia arriba.

## Sketches

- `sketch_create` — sketch nuevo en un plano, sobre una cara o en un plano de referencia, con figuras y restricciones en una sola llamada.
- `sketch_add` — agregar figuras o restricciones a un sketch, o quitar restricciones en conflicto.
- `sketch_edit` — borrar, mover, girar, escalar, arrastrar un punto, espejo, patrones, desfase, recortar, construcción.
- `sketch_use` — traer aristas, caras, la sección, la silueta u otro sketch al sketch, ligados al modelo.

## Operaciones de pieza

- `cad_extrude` — extruir (sumar o cortar): distancia, a través de todo, hasta una cara, simétrica o a los dos lados.
- `cad_revolve` — revolución alrededor de un eje, una línea del sketch o una arista.
- `cad_primitive` — caja, cilindro, cono, esfera, toro, tornillo, tuerca o arandela métrica, sin sketch.
- `cad_fillet` — redondear aristas.
- `cad_chamfer` — chaflán.
- `cad_shell` — vaciar dejando paredes, con caras abiertas.
- `cad_add_feature` — cualquier otra operación en JSON: agujeros, patrones, espejo, barrido, transición, desmoldeo, partir, booleanas, mover, hélices, roscas, engranes, planos, ejes y puntos de referencia, relieve sobre escaneos.
- `cad_edit_feature` — cambiar, renombrar o suprimir una operación.
- `cad_delete_feature` — borrar una operación (y las que dependen de ella, si se pide).
- `cad_parameters` — parámetros con nombre y fórmulas que manejan las medidas.
- `cad_part` — nombre, color y transparencia de una pieza (por ejemplo, una tapa de acrílico transparente), u ocultarla.
- `cad_export` — exportar las piezas a STEP, STL, 3MF, OBJ, PLY o GLB.

## Versiones del diseño

- `cad_versions` 👁 — lista las versiones y compara: volumen ganado y perdido, operaciones y parámetros que cambiaron.
- `cad_version` — guardar, volver a una versión o borrarla.

## Ensambles

- `asm_insert` — poner piezas (o un ensamble entero como subensamble), con copias, posición, giro y fija o libre.
- `asm_mate` — unir dos piezas eligiendo una cara de cada una: fija, bisagra, deslizante, cilíndrica, plana, rótula, paralela, pasador en ranura.
- `asm_instance` — mover, girar, fijar, renombrar o quitar una pieza del ensamble, y darle su color y transparencia en ese ensamble.
- `asm_mate_edit` — cambiar una unión, darle un ángulo o distancia, o quitarla.
- `asm_relation` — acoplar uniones: engranes, piñón y cremallera, tornillo; o encontrar solos los engranes que engranan.
- `asm_check` 👁 — uniones cumplidas, grados de libertad, choques, holguras y lista de materiales.

## Planos 2D

- `drawing_export` — lámina en PDF o SVG con vistas, cortes, detalles, cotas, cajetín y lista de materiales; devuelve una vista previa.
- `drawing_sheet` — crear o cambiar una lámina dentro del proyecto (las de «Planos 2D»).

## Mallas

- `mesh_import` — importar GLB/glTF, OBJ, STL o PLY como objeto nuevo.
- `mesh_from_part` — convertir una pieza CAD en malla (y actualizarla si el diseño cambia).
- `scan_import` — rearmar un escaneo guardado (nube de puntos PLY) como superficie con color.
- `mesh_info` 👁 — tamaño, triángulos, volumen, si está cerrada; con `diagnose`, los defectos.
- `mesh_repair` — reparar: duplicados, normales, geometría rota, agujeros, piezas sueltas, cuerpos que se cruzan.
- `mesh_remesh` — simplificar, suavizar, triángulos parejos, vóxeles o quads.
- `mesh_uv` — desplegar UV y hornear las texturas.
- `mesh_export` — exportar a GLB/glTF, OBJ, STL, PLY, 3MF o USDZ.

## Preparar para imprimir

- `print_check` 👁 — revisar: cerrada, paredes delgadas, voladizos, si cabe, gramos de filamento.
- `print_scale` — escalar por factor, tamaño, eje o volumen.
- `print_orient` — apoyar en la mejor cara.
- `print_cut` — cortar en piezas que caben en la cama.
- `print_joints` — pernos y huecos entre piezas (redondo, cuadrado, cola de milano, bayoneta, riel, terraza, puzzle).
- `print_plates` — acomodar en camas y escribir un archivo por placa, con vaciado opcional.
- `print_prepare` — todo lo anterior en un paso.
- `print_skin` — grabar un patrón en relieve en una zona del modelo.

## Laminar

- `print_machines` 👁 — impresoras del laboratorio que se pueden laminar, con calidades, filamentos y perfiles de resina.
- `print_slice` — G-code para filamento con el motor de OrcaSlicer.
- `resin_tilts` 👁 — las mejores orientaciones para resina.
- `resin_slice` — balsa, soportes, respiraderos, vaciado y archivo de la impresora de resina.
- `resin_calibration` — piezas de prueba de exposición para resina.

Laminar solo escribe archivos; no manda nada a la impresora.

## Impresoras en red

- `printer_list` 👁 — impresoras guardadas en la app.
- `printer_status` 👁 — todo lo que dice la impresora: avance, temperaturas, offset Z, malla de la cama, historial, archivos.
- `printer_control` 🔒 — una orden: offset Z, temperaturas, ventiladores, luz, mover, autonivelar, PID, input shaping, velocidad, flujo, excluir objeto, G-code, reimprimir, borrar archivo, timelapse, reiniciar.
- `printer_send` 🔒 — subir un G-code y, si se pide, imprimirlo.

## Calibración

- `calibration_status` 👁 — qué está calibrado en una impresora con un filamento y una boquilla, y cuál es el siguiente paso.
- `calibration_test` — laminar una prueba de calibración y explicar cómo leerla; imprimirla 🔒 solo con tu aprobación.
- `calibration_save` — guardar el valor que elegiste (o que se vio en la foto de la prueba).

## Render

- `render_image` — imagen realista con el motor de render de Pinocchio: fondo de estudio, blanco, transparente, color o cielo HDR; calidad borrador, normal o alta.

---

## Dos pedidos listos (prompts)

- `get_started` — mira lo que hay abierto y explica qué se puede hacer.
- `tune_printer` — recorre las pruebas de calibración de una impresora, una a la vez, y guarda los resultados.
