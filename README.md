# LDA - *Lecturas del Año*

![Biblioteca de noche con una lámpara encendida, un libro abierto y un gato dormido junto a la ventana](referencias/portada-noche.png)

¿Cuántos libros se han leído este año? ¿Qué guionistas se han repetido más? ¿Qué hizo que una lectura de enero mereciera cuatro estrellas y media?

**LDA** es un diario de lectura pensado para anotar un libro o un cómic desde el móvil justo al terminarlo. Así, al llegar diciembre, se pueden recuperar tanto las cifras del año como las impresiones que dejó cada historia.

[📚 Abrir la aplicación](https://eripinor.github.io/lecturas-lda/)

## El proyecto de clase

Se ha desarrollado esta aplicación con **OpenCode** como parte del bootcamp de Python, análisis de datos e inteligencia artificial de **Upgrade Hub**. El ejercicio de clase ha consistido en crear una herramienta sencilla para resolver una necesidad del día a día.

Se ha elegido el seguimiento de lecturas por una dificultad concreta. Al preparar el resumen anual, resulta fácil recordar un título favorito, pero cuesta más reconstruir en qué mes se leyó, qué números de una colección se terminaron o por qué se les dio una nota determinada.

Para evitar esa reconstrucción, se ha dividido la tarea en dos momentos. Al terminar una lectura se guarda una ficha breve. En cualquier momento del año se pueden consultar las estadísticas o exportar los registros para analizarlos con una herramienta de IA.

## Un recorrido por la aplicación

| Inicio | Libros | Cómics |
| :---: | :---: | :---: |
| [![Inicio con las metas anuales de libros y cómics](referencias/inicio.jpeg)](referencias/inicio.jpeg) | [![Vista de lista en modo claro con Aranmanoth, de Ana María Matute](referencias/libros.jpeg)](referencias/libros.jpeg) | [![Vista de portadas en modo oscuro con Absolute Power](referencias/comics.jpeg)](referencias/comics.jpeg) |

En **Inicio** se han separado los objetivos de libros y cómics. El lápiz permite fijar, modificar o quitar cada meta. También se ha incluido un selector de año y se ha adaptado la ilustración de la biblioteca al tema elegido.

En **Libros** se pueden filtrar las obras de ficción y no ficción y agruparlas por mes, autoría o género. En **Cómics** se han añadido agrupaciones por guionista, artista y colección. Ambas pantallas permiten alternar entre lista y portadas.

### De las fichas al resumen anual

| Año | ¡LDA! |
| :---: | :---: |
| [<img src="referencias/anual.jpeg" width="290" alt="Enero con Aranmanoth y dos números de Hiedra Venenosa">](referencias/anual.jpeg) | [<img src="referencias/lda.jpeg" width="290" alt="Estadísticas de cómics por editorial, idioma, soporte y guionista">](referencias/lda.jpeg) |

En la captura de **Año**, enero suma **tres lecturas y 240 páginas**. Se ha registrado *Aranmanoth*, de Ana María Matute, junto a dos números de *Hiedra Venenosa*. Las dos grapas se han agrupado bajo una misma colección para ahorrar espacio. Cada una conserva su propia ficha y cuenta como una lectura.

Con **¡LDA!** se puede consultar el resumen sin esperar a diciembre. Se han separado las estadísticas de libros y cómics para comparar, dentro de cada grupo, las valoraciones, las páginas, los meses de mayor actividad y el progreso del objetivo. En la captura de cómics, por ejemplo, dos de los tres números tienen guion de G. Willow Wilson.

## Cómo registrar una lectura

1. Pulsa **+ Añadir lectura** y elige **Ficción**, **No ficción** o **Cómic**.
2. Introduce el título, la autoría, el mes y el año de finalización. En no ficción, selecciona también la clase de obra.
3. Puntúa la lectura de 0 a 5, en intervalos de medio punto. El cero es una valoración válida.
4. Si quieres, añade la portada, hasta tres géneros, el idioma, las páginas y una opinión personal.
5. Guarda la ficha. Desde ella podrás editar, duplicar o eliminar el registro.

Para registrar varios números de una serie, utiliza **Duplicar** y cambia la numeración. Se han conservado los datos bibliográficos comunes y se han dejado en blanco la portada, la nota y la opinión para completar cada ejemplar por separado.

## Datos y copias de seguridad

Se ha utilizado **IndexedDB** para guardar las lecturas, las portadas, los objetivos y las preferencias en el navegador. No se necesita una cuenta. Las personas que abran el enlace en sus propios dispositivos tendrán bibliotecas independientes.

**Los datos no se sincronizan entre dispositivos.** En la pantalla **Datos** se han incluido tres opciones.

| Opción | Para qué sirve |
| --- | --- |
| **Exportar año para IA** | Descarga un archivo JSON del año elegido con las lecturas, valoraciones, opiniones y objetivos, sin portadas. LDA no envía el archivo a ningún servicio. |
| **Descargar copia completa** | Guarda todos los años, las portadas, las metas y las preferencias. Es el archivo que necesitas para cambiar de móvil. |
| **Restaurar copia** | Comprueba el archivo y pide confirmación antes de reemplazar los datos del navegador de destino. |

Conviene guardar una copia completa en un lugar privado antes de borrar los datos del navegador o pasar de una dirección local a la web publicada. La exportación para IA no permite restaurar la biblioteca.

## Dificultades y decisiones de diseño

- **Un formulario demasiado estrecho.** En las primeras pruebas desde el móvil, los campos quedaban pequeños y desplazados hacia la izquierda. Se ha reorganizado el formulario en una sola columna para aprovechar el ancho disponible.
- **Preguntas que sobraban.** Al añadir una novela aparecían campos de guion, dibujo y numeración. Se ha colocado «¿Qué has leído?» al principio y se han adaptado los campos a la respuesta.
- **Una colección, varias lecturas.** Se ha separado la agrupación visual del recuento estadístico. Así se pueden mostrar juntas las portadas de una serie sin perder el detalle de cada número.
- **El peso visual del pixel art.** Tras probarlo en toda la interfaz, se ha reservado para la ilustración de Inicio. Se han mantenido los controles y la tipografía más sencillos para facilitar la lectura en pantallas pequeñas.

## Desarrollo y comprobaciones

Se han reunido **HTML, CSS y JavaScript** en un único archivo, `index.html`, sin dependencias externas ni compilación. La portada se ha integrado en el propio HTML. Las imágenes de `referencias/` se han utilizado para ilustrar este documento.

Para probar la aplicación en el ordenador, abre `index.html` en un navegador moderno. También puedes ejecutar `python -m http.server 8000` desde la carpeta del proyecto y abrir [la página local](http://localhost:8000/). Para utilizarla desde el móvil, abre la dirección de la web en el navegador. El proyecto se ha preparado para su publicación en GitHub Pages.

Se han probado las cinco pantallas en Chromium a 360, 390, 768 y 1440 píxeles de ancho. Con datos temporales se han comprobado las valoraciones de 0 y 4,5, la duplicación de cómics, la conservación de los registros tras recargar y la recuperación de cuatro lecturas, una portada y los objetivos desde una copia completa.

### Ajustes pendientes

Se han detectado tres detalles en la versión revisada. En **¡LDA!** el selector de apartados requiere desplazarse manualmente y las barras de **Mejor valoradas** tienen la misma longitud aunque las notas sean distintas. En el formulario, el selector del tipo de lectura queda oculto tras elegir una opción.

## Próximas mejoras

Se han planteado tres ideas para que el diario resulte más útil en el día a día.

- **Acceso desde el móvil.** Preparar una versión instalable desde el navegador, con icono propio y acceso sin conexión.
- **Continuidad entre dispositivos.** Estudiar una sincronización opcional para poder registrar una lectura en el móvil y consultarla después en el ordenador.
- **Resumen anual para compartir.** Crear un carrusel con portadas, lecturas favoritas y gráficos del año, con la posibilidad de dejar fuera las opiniones personales.

## Documentación del proyecto

- [Instrucciones de trabajo para OpenCode](AGENTS.md)
- [Historial de prompts y pruebas](PROMPTS.md)

## Autoría

**Erika Pinel Ortega · *Data Analyst***

- [GitHub](https://github.com/eripinor)
- [LinkedIn](https://www.linkedin.com/in/erika-pinel/)
- [CV online](https://eripinor.github.io/)
