# LDA - Lecturas del Año · Registro de prompts

Este historial recoge seis intervenciones en OpenCode por orden de ejecución. Las decisiones de cada fase reflejan su momento. Para trabajar sobre la versión actual, consulta [AGENTS.md](AGENTS.md).

La última intervención recuperó la ilustración de día y de noche solo en Inicio. En el resto de la interfaz se mantiene el diseño editorial. Las pruebas y limitaciones de cada entrada corresponden a esa fase.

## 1. Planificación

**Fase:** Planificación  
**Resultado:** Se propuso un plan incremental; no se modificaron archivos.

**Prompt original**

> Vamos a desarrollar LDA (Lecturas del Año), una aplicación
> web personal para registrar libros, obras de referencia
> y cómics leídos durante el año.
>
> Antes de comenzar, lee íntegramente el archivo AGENTS.md
> y analiza la imagen referencias/diseno.png como referencia
> visual de la aplicación.
>
> Quiero que trabajemos de manera incremental, construyendo
> y probando una funcionalidad cada vez.
>
> Para esta primera fase:
>
> 1. Analiza los requisitos del proyecto.
> 2. Propón un plan de desarrollo dividido en fases pequeñas
>    y ordenadas por dependencia.
> 3. Identifica las funcionalidades imprescindibles para
>    obtener una primera versión funcional.
> 4. Propón cómo organizar el HTML, CSS y JavaScript dentro
>    de un único archivo index.html.
> 5. Explica cómo gestionarás el almacenamiento de datos
>    y portadas mediante IndexedDB.
> 6. Explica cómo adaptarás el diseño de referencia a móvil
>    y escritorio, respetando la apariencia clara y oscura.
> 7. Indica qué pruebas realizarás en cada fase.
> 8. Explica cómo mantendrás actualizado PROMPTS.md con
>    los prompts reales utilizados durante el desarrollo.
>
> Es un ejercicio formativo que debe poder desarrollarse
> en una tarde. Prioriza soluciones sencillas, mantenibles
> y sin dependencias externas.
>
> No escribas código todavía.
> No crees ni modifiques archivos.
> No ejecutes comandos de Git.
> No hagas commit ni push.
>
> Limítate a presentar el plan y espera mi aprobación antes
> de comenzar la implementación.
>
> Responde en español.

## 2. Fase 1: Base visual y navegación

**Fase:** Construcción · Fase 1  
**Resultado:** Se creó `index.html` con navegación entre cinco secciones, selector de año, cronología vacía de doce meses, tema claro/oscuro y diseño responsive. Se crearon estados vacíos; formularios, datos, estadísticas y exportaciones no se implementaron.

**Prompt original**

> Apruebo el plan de desarrollo propuesto.
>
> Antes de comenzar, vuelve a leer AGENTS.md y analiza
> la imagen referencias/diseno.png.
>
> La imagen es la referencia visual aprobada del proyecto.
> Respeta su composición, distribución, estética editorial,
> paleta cromática, tipografía y navegación.
>
> Mantén como requisitos del proyecto la duplicación de
> entradas, las portadas solapadas de cómics, la exportación
> anual para IA y las estadísticas definidas en AGENTS.md.
> Las implementaremos progresivamente.
>
> Vamos a ejecutar exclusivamente la FASE 1:
> BASE VISUAL Y NAVEGACIÓN.
>
> 1. Crea index.html con HTML, CSS y JavaScript integrados.
>
> 2. Implementa una interfaz mobile first, responsive y
> compatible con GitHub Pages.
>
> 3. Implementa los modos claro y oscuro.
>    El modo oscuro será el predeterminado.
>    Incluye un botón para cambiar de tema.
>
> 4. Utiliza tipografía Inter con una alternativa del sistema.
>    Evita cursivas y negritas excesivas.
>
> 5. Crea la navegación inferior funcional con cinco secciones:
>    - Inicio
>    - Libros
>    - Cómics
>    - Año
>    - Datos
>
> 6. Prepara la estructura visual de Inicio con:
>    - Identidad LDA · Lecturas del Año.
>    - Selector de año.
>    - Dos barras de progreso independientes.
>    - Botón ¡LDA!
>    - Botón para añadir lecturas.
>
> 7. Prepara la estructura visual de la sección Año siguiendo
>    especialmente la imagen de referencia:
>    - Selector horizontal de los doce meses.
>    - Cronología vertical.
>    - Separadores finos.
>    - Espacio para portadas, títulos, autores y valoraciones.
>    - Espacio para colecciones de cómics solapadas.
>
> 8. Prepara las demás secciones con estados vacíos coherentes.
>    No introduzcas datos ficticios permanentes.
>    No simules funcionalidades que todavía no existen.
>
> 9. Crea PROMPTS.md y documenta el prompt inicial de
>    planificación y este prompt de construcción, conservando
>    su contenido original, fase y resultado.
>
> 10. Comprueba el funcionamiento de la navegación, el cambio
>     de tema y la adaptación a diferentes tamaños de pantalla.
>     Comprueba especialmente los anchos de 360, 390, 768
>     y 1440 píxeles, si dispones de herramientas para ello.
>
> No implementes todavía formularios, almacenamiento,
> estadísticas reales ni exportaciones.
>
> No modifiques AGENTS.md.
> No utilices frameworks ni librerías externas.
> No ejecutes comandos de Git.
> No hagas commit ni push.
>
> Al finalizar, explícame:
> - Qué archivos has creado o modificado.
> - Qué funcionalidades están operativas.
> - Qué pruebas has realizado y cómo.
> - Qué no has podido comprobar.
> - Cómo puedo abrir la aplicación para revisarla.
>
> Detente al finalizar esta fase y espera mis instrucciones.

## 3. Diagnóstico de navegación y tema

**Fase:** Diagnóstico posterior a Fase 1  
**Resultado:** Se revisó el JavaScript, los manejadores `click`, la consola y los estilos de interacción en la vista `file://`. Los clics de navegador en Libros y en el selector de tema funcionaron, y no se observó un elemento superpuesto en el viewport disponible de 912 px. No se reprodujo el fallo; las herramientas disponibles no permitieron emular eventos táctiles reales ni los anchos móviles indicados. No se identificó una causa concreta ni se modificó `index.html`; esta comprobación no demuestra que el fallo reportado no exista en la configuración móvil de la usuaria.

**Prompt original**

> He probado la aplicación en el ordenador mediante la
> simulación de dispositivos móviles de Chrome y he detectado
> que los botones de navegación inferior y el cambio de tema
> no responden.
>
> Antes de continuar con el desarrollo, quiero que investigues
> y soluciones este problema.
>
> 1. Revisa íntegramente el JavaScript de index.html.
> 2. Comprueba si existen errores de ejecución.
> 3. Revisa los eventos asociados a los botones.
> 4. Comprueba si algún elemento CSS está bloqueando los clics,
>    especialmente en resoluciones móviles.
> 5. Comprueba los valores de z-index, pointer-events,
>    position y posibles elementos superpuestos.
> 6. Verifica que la aplicación funciona al abrir index.html
>    directamente desde el navegador mediante file://.
> 7. Comprueba el funcionamiento mediante clic y eventos
>    táctiles de la navegación inferior y el cambio de tema.
>
> Puedes utilizar las herramientas de diagnóstico y pruebas
> de navegador disponibles.
>
> No modifiques la estructura visual salvo que sea necesario
> para solucionar el problema.
>
> No implementes todavía los formularios ni las estadísticas.
> Los botones de añadir lectura y ¡LDA! deben permanecer
> deshabilitados en esta fase.
>
> Actualiza PROMPTS.md con este prompt y su resultado.
>
> No ejecutes comandos de Git.
> No hagas commit ni push.
>
> Al finalizar, explícame:
> - Cuál era la causa concreta del problema.
> - Qué has modificado.
> - Qué pruebas has realizado realmente.
> - Qué no has podido comprobar.
>
> Si no consigues reproducir el error, indícalo expresamente
> y no inventes una causa.
>
> Detente al finalizar.

## 4. Cierre de implementación LDA

**Fase:** Construcción · bloques 1–8  
**Resultado real:** Se reemplazó el prototipo por una app de un solo archivo con escena pixel art SVG, navegación, formularios y CRUD, IndexedDB, filtros, cronología, objetivos, análisis, exportaciones/restauración y datos temporales de prueba. Se añadió `README.md`. La causa original del fallo de navegación/tema no se reprodujo en esos controles. Durante esta implementación sí se reprodujo y corrigió un error del acceso de añadir: una búsqueda de botón `type="submit"` devolvía `null` después de pasar el botón a `type="button"`.  
**Límites:** Los anchos 360, 390, 768 y 1440 se probaron en marcos Chromium de esos anchos; sus clics fueron `.click()` del DOM y no toques físicos. No hubo emulador táctil. La pestaña de archivo del navegador de pruebas ejecutó realmente la app en `oc-preview`, no en un origen `file://`; el marco bloqueó formularios nativos. Los botones explícitos se cambiaron para llamar al manejador sin navegación y sí se probaron con clic. Las funciones de descarga se inspeccionaron con datos de salida capturados, pero no se verificó un archivo descargado desde un navegador físico ni GitHub Pages.

**Prompt original (un único mensaje con ocho bloques)**

```text
Continúa LDA · Lecturas del Año en la carpeta actual. Trabaja en BUILD sobre el index.html existente. El plan general ya está aprobado y autorizo completar los bloques siguientes en orden, sin detenerte entre ellos para pedirme confirmación. Lee primero AGENTS.md, PROMPTS.md, index.html y las referencias inicio.png y cronologia.png dentro de referencias/. Resume el estado real y el orden de trabajo antes de editar. Respeta las reglas del nuevo AGENTS.md.

Trabaja de forma incremental. Prueba cada bloque antes de pasar al siguiente, corrige los fallos reproducibles y conserva lo que ya funciona. No reinicies el proyecto. No ejecutes comandos de Git, no hagas commit ni push y no publiques nada.

1. Revisa la interacción móvil. A 912 px funcionaron Libros y el cambio de tema, pero falta verificar el diseño por debajo de 700 px. Prueba los cinco destinos, el selector de año y el tema en 360 y 390 px con clic y toque si es posible. Comprueba consola, superposiciones y áreas táctiles. Si no reproduces el fallo, no inventes una causa ni añadas eventos duplicados. Continúa con el resto.

2. Aplica la estética pixel art aprobada. Usa la biblioteca de día y de noche solo en Inicio, con el gato, los libros y la hiedra. Adapta la cronología a la versión compacta. Corrige cabecera, navegación fija, estados vacíos y sincronización de meses. Prioriza controles reales y legibles. El HTML debe funcionar sin la carpeta referencias ni peticiones externas.

3. Activa los dos accesos para añadir lecturas. Implementa el formulario dinámico completo de AGENTS.md y la ficha con edición, duplicación y borrado confirmado. Incluye la puntuación obligatoria, los géneros personalizados y las portadas desde el dispositivo. Guarda registros, portadas comprimidas, preferencias y objetivos en IndexedDB. Conserva cualquier preferencia previa de tema. Verifica la recarga.

4. Completa Libros, Cómics y Año con sus filtros, agrupaciones, listado y portadas. Comprueba que cada grapa tiene su propio registro y que las colecciones se pueden desplegar. No mezcles meses en la cronología ni años al consultar una colección.

5. Implementa los dos objetivos editables por año y el botón ¡LDA! con las dos pestañas y todas las métricas de AGENTS.md. Calcula desde registros reales. Usa gráficos sencillos con CSS y etiquetas numéricas. Actualiza todo al cambiar los datos.

6. Completa Datos. Exporta el año para IA sin imágenes. Permite descargar y restaurar una copia JSON completa y versionada con portadas. Valida antes de sustituir datos y exige confirmación. Comprueba la restauración en un entorno de prueba aislado.

7. Comprueba el recorrido completo en ambos temas. En una base temporal, crea un libro de 100 páginas con nota 0 y una referencia de 50 con 4,5. El grupo debe sumar 2 lecturas, 150 páginas y media 2,25. Añade dos grapas de la misma serie, #2 y #10, en meses distintos. Deben contar como dos cómics, verse en sus meses y ordenarse correctamente al agrupar por colección. Con metas de 4 libros y 8 cómics, verifica 50 % y 25 %. Prueba otro año, edición, duplicación, borrado, recarga y copia inválida. Nunca borres datos de la usuaria. No dejes ejemplos en la aplicación.

8. Actualiza PROMPTS.md conservando el historial y registra este mensaje como un único prompt con sus bloques y resultados reales. No inventes conversaciones. Completa README.md con la justificación para la entrega, uso, limitaciones, copias, pruebas y pasos de publicación en GitHub Pages sin publicarlo. Si falta información personal, identifícala al final.

Entrega un resumen breve de los archivos cambiados, lo que funciona, las pruebas ejecutadas con resultados, lo que no se pudo verificar y cualquier pendiente. No incluyas botones simulados ni presentes como terminadas funciones incompletas. Si alguna herramienta no está disponible, continúa con todo lo que sí puedas completar.
```

### Resultados comprobados por bloque

1. En Chromium se usaron marcos internos de 360, 390, 768 y 1440 px. No hubo overflow; se comprobó el punto superior de los cinco botones de navegación, `position: fixed`, `z-index: 20`, `pointer-events: auto`, el selector y el tema de 44 × 44 px. Los cinco destinos, el cambio de tema y el cambio de año funcionaron con clic DOM. A 912 px también se usaron clics del navegador. No se pudo enviar un toque real. No se reprodujo que navegación o tema fallaran.
2. Se reemplazó la composición anterior por una escena SVG propia de biblioteca, con variantes de día/noche, y se compactó la cronología. La navegación inferior permanece fija; los meses sin lecturas no contienen portadas de relleno.
3. Se activaron `+` y «Añadir lectura»; campos por tipo, 0–5 en pasos de 0,5, autores con país, géneros (máximo tres y personalizados), valoración obligatoria, edición, duplicación, eliminación confirmada y portadas reducidas a JPEG. Se conservó la preferencia del tema en IndexedDB y se probó recargar una base temporal. Se corrigió el error reproducible de `clearReadingForm()` que buscaba un botón submit ya convertido a botón normal.
4. Se probaron filtros por tipo/género, agrupación por autor y colección, cambio de vista y expansión. `#2` precedió a `#10`; las grapas de enero y febrero permanecieron en meses distintos. Se verificó cambio de año sin mezclar registros.
5. Se comprobaron los registros temporales: libros/referencias = 2, páginas = 150 y media = 2,25; objetivos 4 y 8 produjeron 50 % y 25 %. Se implementaron además gráficos CSS y el resto de métricas descritas en `AGENTS.md`; no se verificó manualmente cada desglose estadístico con casos independientes.
6. Se inspeccionó que el JSON de IA usa el año seleccionado y omite portadas. La copia de prueba incluía portadas y preferencias; se rechazó una copia inválida y se restauró una válida tras aceptar una confirmación simulada, en IndexedDB aislada. El navegador de pruebas no entregó un archivo descargable para inspección, así que no se afirma haber validado la descarga física.
7. Se ejercitaron altas, nota 0, nota 4,5, edición, duplicación con portada/nota/opinión vacías, borrado confirmado, cambio de año, objetivos, reload y restauración válida/inválida. Los registros se guardaron solo en `lda-pruebas-aisladas-v1`, no en `lda-lecturas-v1`. La última prueba de clic dejó un registro temporal en la base aislada. Se añadió `#limpiar-pruebas` para vaciarla; la limpieza final no pudo verificarse.
8. Se añadió este prompt sin dividirlo y se creó `README.md`. La forma de registro anterior de Erika queda pendiente de confirmar; no se inventó una herramienta previa. No se publicó nada.

## 5. Revisión funcional y estética completa

**Fase:** Construcción · revisión solicitada el 23-12-2026  
**Resultado real:** Se retiró la escena SVG pixel art, la tipografía monoespaciada decorativa y las barras segmentadas. Se aplicó la paleta editorial indicada y un encabezado con el título solicitado. El formulario ahora empieza por el tipo, presenta filas independientes de autoría y selector de géneros con personalizados persistentes. Se ampliaron las secciones estadísticas para conservar categorías vacías, añadir salto por selector y contar datos incompletos correctamente. Se corrigió el guardado de opinión en duplicados. Se mantuvo la base normal `lda-lecturas-v1`; todas las pruebas de esta revisión fueron en `lda-pruebas-aisladas-v1`.

**Prompt original (un solo mensaje)**

```text
Vamos a realizar una revisión funcional y estética completa de LDA - Lecturas del Año. He probado la aplicación desde mi iPhone mediante un servidor HTTP local y he detectado varios problemas de usabilidad.

Lee AGENTS.md y revisa el index.html existente antes de actuar. Estas nuevas instrucciones sustituyen las decisiones anteriores relativas al diseño pixel art. Actualiza también AGENTS.md para reflejar los cambios aprobados. Trabaja sobre la aplicación existente. No reconstruyas el proyecto desde cero ni elimines funcionalidades que ya funcionan.

1. REDISEÑO VISUAL
Elimina completamente la estética pixel art: ilustración de la biblioteca, marcos pixelados, tipografías monoespaciadas decorativas, barras de progreso segmentadas, adornos y elementos pixelados. Recupera una estética editorial contemporánea, minimalista, elegante, sobria y adulta. Mantén los dos modos. Oscuro: fondo #091F1C, superficies #102E28, texto #FCF5E6, acentos #C3DFB2. Claro: fondo #F7F3E9, superficies #FFFDF6, texto #153D2D, acentos #225440. Inter con alternativas del sistema, separadores finos, márgenes equilibrados, bordes ligeramente redondeados, barras continuas, iconos lineales; sin degradados ni sombras excesivas. El título principal será exactamente «LDA - Lecturas del Año»: LDA en negrita y Lecturas del Año en cursiva y peso normal. Modo oscuro predeterminado y uso móvil prioritario.

2. FORMULARIO
Al pulsar Añadir lectura, lo primero será «¿Qué has leído?» con Libro, Referencia y Cómic. No mostrar el resto hasta elegir. Mostrar solo campos del tipo: Libro, autoría/país y comunes; Referencia, autoría/país/clase/comunes; Cómic, guionista/artista/colección/numeración/comunes. Comunes: título, géneros, editorial, soporte, idioma, año original, páginas, mes/año de finalización, valoración, opinión y portada. Mantener obligatorios de AGENTS.md. Valoración 0–5, pasos 0,5; 0 válido. Revisar setFormType y .field, añadir regla global [hidden] y asegurar que campos ocultos no bloqueen validación.

3. AUTORÍA
No solicitar nombres y países con separadores. Usar campos independientes de nombre y país; añadir/eliminar autores, guionistas y artistas. En cómics no pedir país.

4. CLASE
Solo en Referencia: Ensayo, Biografía, Autobiografía y memorias, Divulgación, Manual, Libro de consulta, Guía, Catálogo de museo o exposición, Otros.

5. GÉNEROS
Reemplazar texto/datalist por selector accesible y cómodo en móvil. Usar listas por tipo, máximo tres, etiquetas eliminables, sin duplicados, deselección, última opción «+ Añadir otro género», campo personalizado y persistencia para futuras lecturas.

6. ESTADÍSTICAS ¡LDA!
Revisar renderAnalysis(), makeBarRows() y sección completa. Botón ¡LDA! abre análisis del año; pestañas Libros y referencias/Cómics, datos independientes por grupo y año. Comunes: total de lecturas, páginas, media de páginas, valoración media, evolución enero-diciembre, mes más lector, distribución de notas 0–5, cinco mejor valoradas, géneros, editoriales, idiomas, soportes, décadas, lectura más extensa/breve y progreso. Libros: autores, países, reparto libro/referencia y clases. Cómics: guionistas, artistas y colecciones. Tarjetas, barras CSS y valores, clasificaciones descendentes, selector para saltar a secciones, scroll vertical y cierre accesible. Mostrar todas las categorías con «Sin datos disponibles». No confundir ausencias con cero; excluir páginas ausentes de medias/extremos e incluir notas 0. Contabilizar individualmente autores/artistas/géneros y cada grapa. Recalcular tras cambios/restauración.

7. DUPLICACIÓN
El duplicado inicia con portada, valoración y opinión vacías; una opinión escrita para la copia debe guardarse. La original permanece intacta.

8. DATOS
Mantener IndexedDB existente, nombre y registros, compatibilidad de copias, exportación IA, portadas y objetivos. Una sola página index.html, sin frameworks ni dependencias externas.

9. PRUEBAS
Usar base aislada. Comprobar registros de los tres tipos, campos ocultos, tres géneros y género personalizado, edición/duplicación/opinión, recarga, ambas pestañas estadísticas, móvil/temas y exportar/importar. Caso libros/referencias: 100 páginas y nota 0, 50 páginas y 4,5: 2 lecturas, 150 páginas, media 75, valoración 2,25. Cómics: dos grapas misma serie, notas 4 y 3,5: 2 lecturas, 1 colección, media 3,75. Grupos independientes. No dejar datos ficticios.

10. DOCUMENTACIÓN Y RESTRICCIONES
Actualizar AGENTS.md, PROMPTS.md y README.md con lo realmente hecho. No inventar resultados. Sin Git, commit, push ni publicación. Al final resumir archivos, errores corregidos, funciones, pruebas y pendientes; ejecutar el prompt completo y esperar instrucciones.
```

### Verificación de esta revisión

- **Formulario:** se abrió el alta y se comprobó que antes del tipo solo aparece la pregunta y las tres opciones. Se recorrieron Libro, Referencia y Cómic; el tipo Referencia presentó la clase y autores, el tipo Cómic mostró guionista/artista/colección/número sin país. Se guardó un libro (100 páginas y nota 0), una referencia y un cómic mediante la interfaz.
- **Géneros:** se seleccionaron tres géneros sin duplicados y se intentó abrir el alta de un género personalizado. Se añadió «Género propio», se recargó y siguió en `state.settings.customGenres.libro`. El límite de tres se aplicó.
- **Duplicación:** el formulario inicia con valoración y opinión vacías. Se guardó una opinión nueva con nota 4,5; el duplicado conservó «Opinión nueva» y la opinión original siguió siendo «Original». Inicialmente un campo guionista oculto bloqueaba la validez al duplicar un libro; se corrigió actualizando `required` después de reconstruir filas.
- **Estadísticas:** en datos temporales se observaron 2 libros/referencias, 150 páginas, media 75 y media de nota 2,25 con nota 0 incluida; el grupo de dos cómics mostró media 3,75. Se vieron las secciones vacías con el mensaje requerido, ambas pestañas y selector de salto. No se completó el caso estadístico final con exactamente solo cuatro registros dentro de un flujo enteramente de interfaz.
- **Datos:** `exportAi()` produjo `lda-2026-ia.json` con 7 registros temporales y sin propiedad `cover`. Se validó y restauró una copia completa válida en la base aislada; una copia inválida fue rechazada y el recuento no cambió.
- **Persistencia y entorno:** el género personalizado y las lecturas sobrevivieron una recarga en `lda-pruebas-aisladas-v1`. A 912 px no hubo overflow horizontal. El tema claro y oscuro se comprobó leyendo los colores computados; se restauró el modo oscuro. No hubo herramienta de emulación táctil ni acceso al servidor HTTP del iPhone; no se repitió esta pasada a 360/390/768/1440 ni en dispositivo físico.
- **Exportación/restauración:** se comprobó que la exportación IA genera el nombre anual y omite la propiedad `cover`. Se validó y restauró una copia completa válida desde un `File` temporal y se rechazó una copia inválida. El navegador integrado no registró una descarga efectiva, ni se probó el diálogo del selector de archivos.
- **Hallazgos adicionales:** al abrir el alta se detectó que el HTML no tenía el selector de mes requerido por `renderMonthOptions()`; se añadieron mes, año y valoración al nuevo bloque común. En la primera prueba el campo personalizado quedó abierto al reiniciar el formulario; ahora se cierra al limpiar. Se ejecutó `#limpiar-pruebas` y se verificó que la base aislada quedó con 0 lecturas; no se tocó `lda-lecturas-v1`.

## 6. Formulario móvil, nombres visibles y portada

**Fase:** Construcción · solicitada el 23-12-2026  
**Resultado real:** El formulario pasa a una columna en móvil, abarca el contenedor tras elegir tipo y usa controles de 16 px o más; se conservaron las dos columnas en escritorio. Los nombres visibles son Ficción/No ficción/Cómic y la categoría conjunta Libros; la asignación interna de tipos no cambia. La portada PNG se integró en el CSS de `index.html` como data URI; Inicio recorta la mitad superior en tema claro y la inferior en oscuro. Se actualizaron `AGENTS.md` y `README.md`. Pruebas y límites se detallan abajo.

**Prompt de desarrollo (un solo mensaje)**

> La marca […] indica que se ha omitido una alusión a otro proyecto. Se conserva el resto del mensaje.

```text
Continúa en BUILD en el proyecto LDA existente. Lee AGENTS.md, PROMPTS.md e index.html. Revisa la imagen local referencias/portada-lda.png. Autorizo los tres ajustes siguientes en este orden. Resume el plan brevemente, implementa cada cambio y pruébalo antes de continuar. Respeta las demás funciones y el diseño editorial. No sustituyas el proyecto por otro […].

1. Formulario de lectura en móvil
Reproduce el problema al añadir, editar y duplicar. Los campos se ven pequeños y arrinconados a la izquierda. Revisa el diálogo y sus contenedores intermedios, incluidos los que se muestran tras elegir el tipo. Comprueba si alguno ocupa solo la primera columna de una cuadrícula. Haz que el formulario aproveche todo el ancho útil.
- En móvil, diálogo centrado de casi todo el ancho, con 16 px de espacio interior, una sola columna, etiquetas encima de cada control y separación vertical cómoda.
- Usa box-sizing: border-box, min-width: 0 y width: 100% donde corresponda. En cuadrículas, los bloques que contienen el formulario completo deben abarcar todas las columnas. Evita anchos fijos y controles comprimidos.
- Texto de campos de al menos 16 px y objetivos táctiles de al menos 44 px. Permite desplazamiento vertical para alcanzar todos los campos y guardar con el teclado abierto. Respeta las áreas seguras del iPhone.
- Comprueba título, personas y países, géneros, portada, opinión y botones. Mantén el formulario centrado en ordenador con dos columnas solo si caben bien. Conserva la pregunta inicial «¿Qué has leído?» y los campos condicionales.

2. Nombres visibles
- En la pregunta inicial usa «Ficción», «No ficción» y «Cómic».
- Muestra «Libros» como categoría conjunta de ficción y no ficción. Mantén «Cómics» como segunda categoría. Aplica estos textos en Inicio, objetivos, filtros, fichas, cronología, estados vacíos, etiquetas accesibles y estadísticas de ¡LDA!
- En el desglose de Libros distingue Ficción y No ficción. Muestra «Clase de obra» solo para No ficción. Conserva las opciones de ensayo, biografía, divulgación, manual, guía y las demás existentes.
- Centraliza las etiquetas. Conserva exactamente los valores internos libro, referencia y comic, las claves de objetivos, los registros, el nombre de IndexedDB y los formatos de copia y exportación. No hagas un reemplazo global de palabras ni migres datos.

3. Portada aprobada
- Solo en Inicio, coloca la ilustración debajo de la cabecera y antes de los objetivos. Conserva el título con LDA en negrita, guion y Lecturas del Año en cursiva de peso normal. No repitas el título ni añadas adornos pixelados en el resto de la interfaz.
- Usa la imagen entregada tal cual. Es una sola lámina de 1386 × 1135 px con dos escenas apiladas. La mitad superior es el día (modo claro) y la inferior la noche (modo oscuro). Muestra una sola escena y actualízala al cambiar el tema. No la redibujes.
- Para conservar un único index.html autónomo, inserta el PNG una sola vez como data URI mediante un pequeño script local temporal. No pegues la cadena base64 en el chat ni en PROMPTS.md. No se necesitan librerías externas. El archivo referencias/portada-lda.png es solo un recurso de preparación.
- Ejemplo de presentación mediante CSS para un elemento decorativo con aria-hidden="true". Ajusta el selector al tema real del proyecto. El recorte de 3 px en la unión evita que aparezca una línea del otro modo.

.portada-lda {
  width: 100%;
  max-width: 760px;
  margin: 0 auto 1.25rem;
  aspect-ratio: 1386 / 564;
  background-size: 100% auto;
  background-repeat: no-repeat;
  background-position: center bottom;
  border-radius: 12px;
}
:root[data-tema="claro"] .portada-lda {
  background-position: center top;
}

Declara background-image una sola vez. No uses un fondo abreviado que reinicie el tamaño o la posición. Verifica el resultado en ambos temas sin deformar la imagen.

Pruebas y cierre
- Usa datos de prueba aislados. No borres ni reinicies la base de datos habitual. Comprueba a 360, 390, 768 y 1440 px si dispones de navegador. Revisa la anchura real de los campos al abrir las tres opciones y que no haya desbordamiento lateral.
- Verifica que una lectura antigua de tipo referencia aparece como No ficción, cuenta en Libros y conserva sus datos al editar. Comprueba que siguen funcionando el selector de año, objetivos, ¡LDA!, copia de seguridad y exportación.
- Comprueba el HTML sin acceso a la carpeta referencias, cambia de tema y recarga. Verifica que la portada solo aparece en Inicio y nunca muestra las dos escenas juntas.
- Actualiza AGENTS.md y README.md con los cambios visibles aprobados. Registra este prompt y los resultados reales en PROMPTS.md.
- No ejecutes comandos de Git, no hagas commit ni push y no publiques nada. Indica qué has cambiado, qué has probado y qué falta por comprobar. Detente.
```

### Verificación de este paso

- **Formulario:** en marcos Chromium de 360, 390, 768 y 1440 px se abrieron los tres tipos. No hubo overflow horizontal. A 360 y 390 px, `#reading-fields` midió 284 y 314 px respectivamente y usó una sola columna; a 768/1440 px ocupó el ancho interior y usó dos columnas. Se observaron etiquetas de título, autoría/país, género, portada, opinión y botones; inputs/selects tienen font-size 16 px y altura mínima 44 px. Se midió también un duplicado en un marco de 360 px: 284 px de formulario, una columna, nota y opinión vacías y nombre conservado.
- **Nombres/datos antiguos:** se guardó una lectura temporal con `type: referencia`, se vio «No ficción» en Libros y en su ficha; la edición conservó autora, país y «Ensayo». El análisis mostró el tipo No ficción y el apartado «Clase de obra · No ficción». No se cambió código de persistencia, claves ni validación de formatos.
- **Portada:** la imagen incrustada decodificó como 1386 × 1135. En Inicio el CSS seleccionó `50% 0%` en claro y `50% 100%` en oscuro; la sección de portada es única y queda oculta con el resto de Inicio al cambiar de vista. La URL de fondo es un data URI en una declaración CSS, sin archivo externo. La sesión probó ambos temas, pero no el teclado ni un iPhone real.
- **Pendiente:** aunque se probó `index.review-test.html` sin pedir recursos de `referencias/`, no se verificó en un directorio físicamente aislado del recurso; no se probó recarga del tema en dispositivo, teclado abierto, toque físico, ni descargas reales/restauración con selector de archivos. Se debe revisar visualmente en iPhone a 360/390 px.
