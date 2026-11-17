# Qué puede hacer la IA en Pinocchio

Por el [conector](Conector-para-IA), una IA puede crear y cambiar casi todo lo que haces a mano en la app. Esta página lo cuenta por área, con pedidos de ejemplo que puedes escribirle tal cual.

**Cómo trabaja:** mira qué hay abierto, hace un cambio, lo revisa con una imagen o una medida, y sigue. Si algo sale mal, lo deshace. En medidas usa milímetros y grados, con Z hacia arriba.

**Lo que todavía no puede:** esqueletos, pesos, pose y animación (los ve si el proyecto los trae, pero no los cambia), y manejar un escáner físico.

---

## Planificar y preguntar

Con la app abierta, la IA trabaja contigo en el panel de chat:

- **Plan del proyecto**: para un trabajo largo escribe el objetivo y los pasos, y los va marcando a medida que avanza. Tú lo ves y lo puedes editar; queda guardado en el proyecto.
- **Encuestas**: cuando le falta un dato o una decisión, te manda todas las preguntas juntas y espera a que respondas cada una antes de seguir.

> «Quiero una caja para un Arduino Uno con tapa de acrílico. Arma el plan y pregúntame lo que necesites.»

---

## Diseñar piezas (CAD)

La IA arma piezas paramétricas igual que tú: sketch, operación, revisar, seguir.

- **Sketches** en los planos de base, sobre una cara de la pieza o sobre un plano de referencia: rectángulos, círculos, ranuras, arcos, splines, elipses y texto.
- **Restricciones y cotas**: horizontal, vertical, paralela, tangente, igual, simétrica, distancia, ángulo, diámetro y más. Puede dejar el sketch totalmente definido.
- **Editar sketches**: borrar, mover, girar, escalar, espejo, patrones, desfase, recortar, línea de construcción, y traer aristas, caras o la sección de la pieza al sketch (quedan ligadas al modelo).
- **Operaciones**: extruir, revolución, sólidos listos (caja, cilindro, cono, esfera, toro), tornillos, tuercas y arandelas métricas, redondeos, chaflanes, vaciado, agujeros (simples, avellanados, con caja), patrones lineales y circulares, espejo, desmoldeo, partir, mover caras, borrar caras, booleanas, hélices, barridos, transiciones, planos, ejes y puntos de referencia.
- **Parámetros y fórmulas**: `ancho = 40`, `pared = ancho / 10`, y ligar cualquier medida a ellos para que la pieza cambie de una vez.
- **Versiones**: guarda una versión antes de probar una idea, compara cuánto volumen ganó o perdió, y vuelve atrás si no sirvió. Tú las ves en la sección Versiones.
- **Diseñar sobre un escaneo o un STL**: una placa que copia la forma de un hueso, un texto grabado sobre la superficie, un soporte que se apoya en el modelo. Las booleanas conservan todo el detalle del escaneo.
- **Color y transparencia** de cada pieza: por ejemplo, una tapa de acrílico transparente o humo. Se ve a través en el visor y sale como vidrio en el render.
- **Exportar**: STEP (para otros programas CAD y mecanizado), STL, 3MF, OBJ, PLY y GLB.

> «Haz un soporte en L de 60 × 40 mm, 5 mm de espesor, con dos agujeros M5 avellanados y redondeo de 3 mm en el doblez. Deja el ancho como parámetro.»

> «Guarda una versión, baja las paredes a 1,6 mm y dime cuánto material se ahorra.»

> «Redondea esta arista a 2 mm.» *(en vivo, con la arista seleccionada)*

---

## Ensambles

- **Insertar piezas** desde las pestañas de diseño, con copias, fijas o libres, y subensambles enteros.
- **Uniones**: fija, bisagra, deslizante, cilíndrica, plana, rótula, paralela y pasador en ranura. Moverlas a un ángulo o distancia.
- **Color y transparencia por pieza en el ensamble**, por ejemplo para ver el interior a través de una tapa de acrílico.
- **Acoplar movimientos**: engranes con su relación, piñón y cremallera, tornillo. Puede encontrar sola los engranes que engranan.
- **Revisar el ensamble**: uniones que no se cumplen, grados de libertad que quedan, choques entre piezas, holguras más chicas de lo pedido y **lista de materiales**.

> «Arma un ensamble con la base fija, mete el eje en el agujero con una unión cilíndrica y revisa que no choque nada con 0,2 mm de holgura.»

> «Deja la tapa de acrílico azul transparente para ver adentro.»

---

## Planos 2D

- **Láminas en PDF o SVG** de una pieza o un ensamble: vistas alineadas, líneas ocultas, cotas generales, escala, cajetín y, en ensambles, lista de materiales con globos.
- **Cortes** (A-A y cortes por una línea cualquiera, con rayado), **detalles** ampliados y **cotas** de aristas puntuales (largo, diámetro, radio, distancia, ángulo).
- **Planos dentro del proyecto**: también puede crear o cambiar las láminas que tú abres en «Planos 2D», que siguen al modelo.
- Siempre devuelve una vista previa para revisar la lámina.

> «Saca el plano en A3 de la tapa con un corte por el centro, un detalle del encastre y la cota del diámetro del agujero.»

---

## Mallas y modelos 3D

- **Traer un modelo**: importar GLB/glTF, OBJ, STL o PLY; convertir una pieza CAD en malla; o rearmar un escaneo guardado (nube de puntos PLY) como superficie con su color.
- **Diagnosticar**: tamaño, triángulos, volumen, si está cerrada, agujeros, aristas raras, caras invertidas, piezas sueltas y cruces.
- **Reparar**: cerrar agujeros, arreglar normales y geometría rota, quitar pedacitos sueltos.
- **Remallar**: simplificar, suavizar, triángulos parejos, rehacer por vóxeles (arregla todo, pierde detalle fino) o pasar a quads.
- **UV y texturas**: desplegar y hornear las texturas en un mapa nuevo.
- **Exportar**: GLB/glTF (con texturas, esqueleto y animaciones, comprimido con Draco si se pide), OBJ, STL, PLY, 3MF y USDZ.

> «Importa /home/yo/craneo.stl, dime si se puede imprimir, repáralo y bájalo a la cuarta parte de triángulos.»

---

## Preparar para imprimir

- **Revisar**: si está cerrada, paredes muy delgadas para la boquilla, voladizos que piden soporte, si cabe en la cama y cuántos gramos de filamento lleva.
- **Escalar** por factor, por tamaño final, por eje o por volumen.
- **Orientar** sobre la cara que pide menos soporte.
- **Cortar** en piezas que caben en la cama (parejo, el mínimo de piezas, por capas o con planos a mano).
- **Uniones entre piezas**: pernos redondos o cuadrados, cola de milano, bayoneta, riel, terraza o puzzle, con la holgura justa para la impresora y el material.
- **Placas**: acomodar las piezas en las camas que hagan falta y escribir un archivo por placa, con vaciado y drenaje si se pide.
- **Todo de una vez**: revisar, cortar, unir, vaciar y sacar las placas en un solo paso.
- **Pieles imprimibles**: grabar en relieve un patrón (cuero, líneas, rejilla, puntos, rombos, hexágonos o una imagen tuya) en una zona del modelo, cuidando agujeros, pernos y roscas.

> «Prepara el dragón para la Prusa MK4: córtalo si no cabe, ponle pernos redondos de 6 mm y deja las placas en /home/yo/dragon/.»

> «Ponle textura de rombos a los lados, entre 5 y 40 mm de altura.»

---

## Laminar (filamento y resina)

- **Filamento**: G-code con el motor de OrcaSlicer para las impresoras del laboratorio (K1, AD5X, CR-10 Max…), con calidad, filamento y cualquier ajuste del perfil (relleno, paredes, soportes).
- **Resina**: buscar la mejor orientación, levantar la pieza en balsa con soportes automáticos, abrir respiraderos bajo las cavidades, vaciar para ahorrar resina, avisar de islas sin soporte y escribir el archivo de la impresora (`.ctb` para la LD-002H).
- **Pruebas de exposición** para resina: una pieza de calibración por cada tiempo de exposición.
- Laminar solo escribe archivos: **no manda nada a la impresora**.

> «Lamina la pieza para la K1 en PETG, 0,20 mm, con 20 % de relleno y 3 paredes.»

> «Busca la mejor inclinación para la resina y lamínala con soportes medianos y vaciada.»

---

## Impresoras en red

- **Leer sin pedir permiso**: qué está imprimiendo, avance, capa, tiempo restante, temperaturas, offset Z, ventiladores, malla de la cama, historial y archivos guardados. Sirve para diagnosticar una impresión.
- **Actuar, solo si tú lo pides y lo apruebas**: offset Z en vivo, temperaturas, ventiladores, luz, mover ejes, autonivelado, PID, input shaping, velocidad y flujo, excluir un objeto, mandar G-code, reimprimir, borrar archivos, timelapse, reiniciar. También **subir un G-code e imprimirlo**.
- Funciona con Klipper/Moonraker, K1 de fábrica y Flashforge.

> «¿Cómo va la impresión de la K1? ¿La cama está pareja?»

---

## Poner a punto una impresora

La IA te guía por la calibración de una impresora física con un filamento, paso a paso y en el orden recomendado: cama y primera capa, temperatura, flujo (grueso y fino), pressure advance, retracción, velocidad volumétrica máxima, medidas y holguras, input shaping, VFA, esquinas y escuadra.

- Lamina cada prueba (y la imprime si tú lo apruebas) y explica cómo leerla.
- Le dices qué bloque quedó mejor, **o le mandas una foto** y ella elige y explica por qué.
- Guarda el valor con su fecha; Pinocchio lo usa solo al laminar para esa impresora, filamento y boquilla.
- Nunca cambia la configuración propia de la impresora: los valores van en el perfil de cada impresión.

> «Calibremos la K1-436A con PETG. ¿Qué sigue?»

---

## Mirar, medir y mostrar

- **Imágenes de trabajo**: la pieza desde cualquier vista, con el número de cada cara o arista para elegirlas, y resaltes para confirmar antes de cortar o redondear.
- **Medir**: tamaños, distancias, ángulos, radios y centros entre caras, aristas y puntos.
- **Render realista** con luz real y sombras suaves, fondo de estudio, blanco, transparente o un cielo HDR, en calidad borrador, normal o alta.
- **Revisar el visor** de la app (velocidad, captura de pantalla, aceleración GPU) en modo en vivo.

> «Hazme un render en calidad alta de la pieza con fondo transparente y guárdalo en /home/yo/render.png.»

---

## Proyectos

- Empezar un proyecto vacío, abrir uno `.pinocchio` y guardarlo (sin ventana; en vivo los archivos los manejas tú).
- Crear, renombrar y borrar pestañas de diseño y de ensamble.
- Deshacer y rehacer los últimos 20 cambios.
- El proyecto que guarda la IA se abre en Pinocchio exactamente igual que uno tuyo.
