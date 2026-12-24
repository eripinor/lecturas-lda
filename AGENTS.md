# LDA - Lecturas del Año

Instrucciones para OpenCode. Limita los cambios al proyecto LDA.

LDA es un diario personal de lecturas terminadas. Debe permitir registrar una lectura rápidamente desde el móvil, consultar el año por meses y exportar datos para analizarlos con una IA externa.

## Cómo trabajar

- Responde en español, con explicaciones breves y comprensibles para una estudiante de programación.
- Este archivo describe el producto completo. Trabaja únicamente en la función del prompt actual. Prioriza soluciones sencillas y conserva la funcionalidad existente.
- En **Plan**, revisa el estado del proyecto y la referencia visual si está disponible. Indica qué cambiarías, qué archivos tocarías y cómo lo probarías. No modifiques archivos. Espera la aprobación del plan antes de construir.
- En **Build**, implementa solo el paso aprobado, conserva los cambios previos y prueba el resultado. Si el prompt autoriza expresamente el cierre completo, usa el plan ya aprobado, trabaja por bloques con pruebas entre ellos y continúa sin pedir confirmación por cada bloque. Si hay un obstáculo, completa lo independiente y documenta el límite.
- **No ejecutes git commit ni git push sin una petición expresa de Erika para cada acción.** Aprobar un plan no autoriza ninguna de las dos. No publiques, crees ramas ni abras pull requests por iniciativa propia.
- No borres datos ni sobrescribas trabajo ajeno. No subas a GitHub lecturas personales, copias de seguridad ni portadas de la usuaria.

## Archivos y tecnología

- `index.html` contiene todo el HTML, CSS y JavaScript. Usa código sencillo, funciones cortas y comentarios en español donde expliquen decisiones útiles. Sin frameworks, librerías, servidor de aplicación, API externas ni proceso de compilación.
- `AGENTS.md` contiene las reglas del proyecto. No las cambies sin petición expresa.
- `PROMPTS.md` recoge en orden los prompts reales de desarrollo, su fase y el resultado. Distingue lo solicitado de lo implementado. No inventes prompts ni pruebas.
- `README.md` explica el caso de uso, las pantallas, el almacenamiento, las copias, las pruebas y los límites. El objetivo es registrar las lecturas al terminarlas para evitar reconstruir el año en diciembre. No atribuyas a la usuaria un método anterior sin confirmación.
- Compatible con GitHub Pages bajo la ruta del repositorio. Usa rutas relativas. El funcionamiento básico debe ser local y sin conexión una vez cargada la página. No prometas una recarga sin red si no se ha probado.

## Interfaz

Todo en español. Biblioteca vacía al estrenar la aplicación. Modo oscuro inicial y modo claro opcional. Recuerda la preferencia. Prioriza el móvil y adapta la interfaz al ordenador.

### Dirección visual aprobada · editorial contemporánea

- Reserva el pixel art para la portada de Inicio. Conserva los controles, la tipografía y las barras de progreso del diseño editorial.
- Mantén una interfaz editorial contemporánea, minimalista, elegante y sobria, con Inter y alternativas del sistema, separadores finos, márgenes equilibrados, bordes ligeramente redondeados, iconos lineales y barras de progreso continuas. Sin degradados ni sombras excesivas.
- Modo oscuro inicial: fondo `#091F1C`, superficies `#102E28`, texto `#FCF5E6`, acentos `#C3DFB2`. Modo claro: fondo `#F7F3E9`, superficies `#FFFDF6`, texto `#153D2D`, acentos `#225440`. Conserva preferencia de tema en IndexedDB.
- El título principal exacto es «LDA - Lecturas del Año»: «LDA» en negrita y «Lecturas del Año» en cursiva y peso normal. Prioriza el móvil, la barra inferior fija, el área segura del iPhone, foco visible, contraste y controles de al menos 44 × 44 px.
- Sitúa la portada entre la cabecera y los objetivos. Conserva el PNG integrado en el CSS de `index.html`. Muestra solo la escena de día en modo claro y solo la de noche en modo oscuro. Mantén las proporciones y evita repetir el título.

### Navegación inferior

1. **Inicio**. Dos objetivos anuales independientes y editables, cada uno con barra continua: **Libros** (ficción y no ficción juntas) y **Cómics**. Permite dejarlos sin definir. Usa iconos de lápiz, recuento y porcentaje real. Limita solo la barra al 100 %. Muestra el botón **¡LDA!** y «Añadir lectura».
2. **Libros**. Incluye ficción y no ficción. Permite agrupar por mes, autor o género, o ver sin agrupar.
3. **Cómics**. Permite agrupar por mes, guionista, artista, colección o género, o ver sin agrupar.
4. **Año**. Cronología conjunta de enero a diciembre con totales mensuales de lecturas y páginas. El selector horizontal permite saltar a cualquier mes conservando la vista anual. Sincroniza el mes resaltado con el mes visible al entrar, pulsar y desplazarse. Deja los meses vacíos compactos, sin huecos para colecciones ficticias. Muestra portada, título, autoría y nota. Agrupa las grapas de cada colección dentro de su mes.
5. **Datos**. Exportación anual para IA, copia de seguridad y restauración.

En Libros y Cómics permite filtrar por género y tipo cuando corresponda. Ofrece vista de portadas y listado compacto. Al pulsar una lectura, abre su ficha con acciones para editar, duplicar y eliminar. Confirma la eliminación.

## Formulario y registros

Cada lectura tiene un identificador estable. Todos los campos del formulario se pueden editar. Muestra solo los que correspondan al tipo seleccionado.

- Al crear, pregunta primero «¿Qué has leído?» con **Ficción**, **No ficción** y **Cómic**. Mantén los valores internos `libro`, `referencia` y `comic`; No ficción conserva los datos y opciones de clase de las referencias existentes. No muestres el resto del formulario hasta seleccionar tipo.
- **Obligatorios**. Título, tipo (Ficción, No ficción o Cómic), autoría (autor o guionista según el tipo), mes y año de finalización y valoración de 0 a 5 en pasos de 0,5. El cero es una nota válida. No preselecciones una puntuación. Muestra la nota como 4,5 ★. Los elementos con `hidden` deben permanecer ocultos incluso si tienen estilos de layout y no pueden bloquear validación.
- **Comunes opcionales**. Hasta tres géneros, soporte (Físico, Digital o Audiolibro), editorial, año de publicación original, páginas, idioma (Español, Catalán, Inglés u Otro), opinión personal y portada subida desde el dispositivo. Si falta la portada, muestra el título.
- **Ficción y no ficción**. Admite varios autores con campos independientes para nombre y país; permite añadir/quitar personas. En No ficción muestra clase de obra (ensayo, biografía, autobiografía y memorias, divulgación, manual, libro de consulta, guía, catálogo de museo o exposición, otros).
- En la interfaz, el conjunto de ficción y no ficción se llama **Libros**; el desglose estadístico distingue **Ficción** y **No ficción**. Muestra «Clase de obra» solo para No ficción. No cambies valores internos, claves de objetivos, nombre de IndexedDB ni formatos de exportación/copias.
- **Cómics**. Separa guionistas y artistas, con filas de personas añadibles/eliminables. Incluye colección o serie y numeración libre como #1 o #3. Un tomo único puede ser #1. No solicites países ni formato de edición.
- Los géneros se eligen en selector accesible y específico por tipo, máximo tres, sin duplicados, como etiquetas eliminables. «+ Añadir otro género» permite crear géneros persistentes para futuras lecturas.
- Al duplicar, abre un formulario sin guardar. Conserva los datos bibliográficos y deja vacías portada, valoración y opinión al abrir. Guarda cualquier opinión nueva que se escriba para el duplicado; nunca alteres la original. Permite cambiar la numeración. Crea un registro nuevo solo al confirmar.
- Cada grapa cuenta por separado. Ordena los números de forma natural (#2 antes de #10). Solapa las portadas horizontalmente dejando la primera completa. Al pulsar «Ver N números», muestra cada ejemplar. En la agrupación por colección reúne los meses del año seleccionado.

### Géneros iniciales

Incluye «Otros» en cada lista.

- **Ficción**. Ciencia ficción, fantasía, terror, misterio, thriller, novela negra, histórica, romántica, contemporánea, aventuras, distopía, realismo mágico, clásicos, humor y sátira, poesía, teatro, drama.
- **No ficción**. Arte y diseño, arquitectura, historia, arqueología, filosofía, ciencia, naturaleza y medioambiente, botánica, tecnología e informática, psicología, política y sociedad, economía, religión y mitología, literatura, salud, viajes y geografía, cultura y patrimonio.
- **Cómic**. Ciencia ficción, fantasía, terror, misterio, thriller, superhéroes, histórico, bélico, aventuras, costumbrista, romance, humor, drama, biográfico, documental, western, distopía.

## Análisis con el botón ¡LDA!

Disponible en cualquier momento. Recalcula tras añadir, editar, borrar, restaurar o cambiar de año. Presenta dos pestañas independientes, **Libros** y **Cómics**. Cada una usa sus propios registros y objetivo. Agrupar visualmente nunca altera los recuentos.

- Conserva el rótulo **¡LDA!**. Comprueba que cada opción del selector lleva al apartado correspondiente y que las barras de las mejores lecturas reflejan la puntuación sobre cinco.
- Muestra tarjetas de total de lecturas, páginas, media de páginas, valoración media, mes con más lecturas y progreso; evolución enero-diciembre, distribución de valoraciones 0–5, cinco mejor valoradas, géneros, editoriales, idiomas, soportes, décadas de publicación y extremos de páginas.
- Para Libros añade autores, países, desglose Ficción/No ficción y clases de obra solo de No ficción. Para cómics añade guionistas, artistas y colecciones.
- Todas las secciones permanecen visibles; si faltan datos muestran «Sin datos disponibles». Añade barras CSS con cantidades numéricas y selector para saltar a secciones. Mantén cierre accesible y desplazamiento vertical móvil.
- Cuenta registros únicos. Cuenta individualmente autores, artistas y géneros múltiples. Excluye páginas ausentes de la media y extremos; incluye una página registrada de cero. Incluye valoraciones de cero en medias y distribuciones. Evita divisiones por cero.

## Persistencia y exportaciones

Guarda lecturas, portadas comprimidas, objetivos por año y preferencias en IndexedDB. Informa si falla el guardado. Los datos pertenecen al navegador y dispositivo actuales. No hay sincronización automática.

- **Exportar para IA**. JSON del año seleccionado con registros, notas, opiniones y objetivos, sin imágenes. No envíes datos a servicios externos.
- **Copia de seguridad**. JSON completo de todos los años, con portadas, objetivos y preferencias. Incluye la versión del formato.
- **Restaurar**. Valida la copia completa antes de escribir. Muestra qué se va a reemplazar y pide confirmación. Restaura en una transacción atómica. Si falla, conserva los datos anteriores. Distingue la exportación para IA de la copia restaurable. Trata el texto importado como texto, nunca como HTML ejecutable.

## Incidencias conocidas

En la versión revisada, el selector de apartados de ¡LDA! no desplaza la vista, las barras de mejores lecturas tienen un valor fijo y el tipo de lectura queda oculto tras elegirlo. Los requisitos anteriores describen el comportamiento deseado. Corrige estas incidencias solo cuando se solicite y actualiza la documentación tras verificarlas.

## Comprobaciones y cierre de cada paso

Prueba lo que corresponda al cambio con datos temporales, sin dejar ejemplos en la biblioteca. Comprueba en móvil y escritorio que no haya desbordamiento horizontal de la página. Verifica los dos temas y la persistencia tras recargar.

Prueba especialmente navegación y cambio de tema a 360 y 390 px con interacción táctil simulada cuando esté disponible, además de 768 y 1440 px. Distingue clic, toque emulado y dispositivo físico. Si no puedes ejecutar una prueba, indica los pasos para reproducirla. No des por solucionado un fallo sin comprobarlo.

Casos clave — nota 0 y 4,5, duplicación sin alterar el original, grapas de una colección en meses distintos, separación de objetivos y estadísticas, cambio de año, exportación sin imágenes y restauración válida e inválida.

Al terminar, indica los archivos modificados, qué funciona, qué probaste y cómo, qué quedó sin verificar y qué falta. Al completar el alcance autorizado, detente.

