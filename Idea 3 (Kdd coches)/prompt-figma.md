# Prompt para Figma Make / First Draft

> Pega el bloque de abajo tal cual. Después usa los prompts de refinamiento
> (al final del archivo) para ajustar pantalla por pantalla.

---

## PROMPT PRINCIPAL

Diseña el prototipo de una **app móvil Android** llamada **Ralentí**, de quedadas de coches. Marco de 393 × 852 px (Pixel). Tema oscuro. Español de España.

### Concepto

Las quedadas de coches se publican desparramadas por grupos de Instagram, canales de Telegram y foros, y te enteras el lunes de lo que pasó el sábado. Ralentí las publica en un solo sitio, **la gente se apunta**, y después quedan las fotos y las valoraciones de los que fueron.

Tres decisiones que mandan sobre todo el diseño:

- **Una quedada es un evento único con su fecha.** No es un sitio que esté siempre ahí: pasa un día concreto a una hora concreta, y después ya no vuelve.
- **El tiempo lo cambia todo.** Una quedada pasa por tres estados y la app se comporta distinto en cada uno: **próxima** (se apunta y se desapunta, no se valora), **hoy** (insignia violeta con un punto que late, aún se puede apuntar) y **pasada** (ya no se apunta nadie, se abren las fotos y las valoraciones).
- **Solo valora quien estaba apuntado.** Quien no fue ve el motivo escrito, no un botón apagado sin explicación.

Hay **dos roles**: usuario y administrador. El administrador, además de lo que puede hacer cualquiera, gestiona las categorías, elimina valoraciones y censura comentarios. Sus acciones son las únicas en rojo.

La app está en **tres idiomas** (catalán, castellano e inglés), elegibles en Configuración. El idioma cambia solo los textos propios de la app; los nombres de las quedadas, los lugares y las valoraciones se quedan como se escribieron.

### Sistema de color (úsalos exactamente, créalos como variables de Figma)

- Fondo: `#08070C`
- Superficie: `#13111A` · Superficie elevada: `#1B1826` · Superficie 3: `#252133`
- Borde: `#322C44` · Borde suave: `#241F30`
- Texto: `#F5F3F9` · Texto secundario: `#B6B0C6` · Texto atenuado: `#817A94`
- **Violeta primario: `#8B5CF6`** · Violeta brillante: `#B08CFF` · Violeta profundo: `#4A1D96` · Violeta tinte: `#8B5CF6` al 15 % de opacidad, y una segunda variante al 28 %
- Dorado `#FFC247` — **solo** para las estrellas
- Azul `#4C8DFF` — **solo** para el punto de «tu ubicación» en el mapa
- Rojo `#E5484D` — **solo** para eliminar, censurar y desapuntarse, y para la franja de administrador

Violeta y negro son los protagonistas, con un negro ligeramente azulado que recuerda a un párking de noche. Ningún otro color decorativo. Si una pantalla no tiene nada que borrar, no aparece ni un píxel de rojo.

### Tipografía y forma

- Una sola familia sans-serif (Inter o similar). Títulos de pantalla 17,5 px peso 680; títulos de ficha 23 px peso 720; ambos con tracking ligeramente negativo. Cuerpo 13,5 px. Metadatos 11-12 px. Cifras grandes (nota media, puntos, cuenta atrás) con tracking −0,03 em y cifras tabulares.
- Radios: tarjetas 16 px, botones y campos 14 px, chips de fecha 12 px, FAB 19 px, chips y avatares circulares, marco del móvil 38 px.
- Margen lateral de 18 px en todas las pantallas.

### Componentes (créalos como componentes reutilizables con variantes)

1. **Barra de estado** Android de 30 px: hora 21:45, cobertura, wifi, batería.
2. **Franja de rol**: tira de 22 px bajo la barra de estado, fondo rojo al 13 %, punto rojo y el texto «Estás viendo la app como administrador» en mayúsculas de 10,5 px. Solo visible con el rol de administrador.
3. **Navegación inferior** de 5 pestañas: Inicio, Explorar, Mapa, Rankings, Perfil. La activa lleva el icono sobre una píldora de violeta tinte y la etiqueta en blanco.
4. **FAB** cuadrado redondeado de 58 px, esquina inferior derecha, degradado violeta brillante → violeta profundo, icono «+». Publica una quedada nueva.
5. **Insignia de estado temporal**: píldora de 10,5 px. Tres variantes obligatorias — **«En 3 días»** (violeta tinte), **«Hoy»** (relleno violeta pleno con un **punto blanco de 6 px que late** en una animación de 1,4 s) y **«Hace 2 semanas»** (gris, superficie 3). Es el componente que más se repite en toda la app.
6. **Chip de fecha** de 46 px de ancho: número del día en 17 px peso 730 y debajo el mes abreviado en mayúsculas de 9,5 px. Variantes en reposo, **hoy** (relleno violeta pleno) y **pasada** (al 50 % de opacidad).
7. **Barra de aforo**: una línea con «18 apuntados» en negrita a la izquierda y «de 40 plazas» atenuado a la derecha, y debajo una barra de 7 px con relleno en degradado violeta. Variante **completa**, con el relleno en degradado rojo y la etiqueta «Aforo completo».
8. **Pila de avatares**: hasta cuatro avatares circulares de 30 px solapados −9 px, cada uno con un borde de 2 px del color del fondo, y al final una burbuja gris «+14». Para la lista de apuntados.
9. **Valoración en estrellas**: 5 estrellas doradas con **relleno parcial por degradado** (debe poder mostrar 4,3 estrellas). Variantes de 11, 13 y 36 px.
10. **Tarjeta de quedada horizontal** (178 px de ancho): foto arriba de 98 px con la insignia de estado temporal encima, título a dos líneas, la fecha y la hora en violeta, y al pie «categoría · distancia». Variante **pasada**, con la foto al 70 % de opacidad y las estrellas en lugar de la fecha.
11. **Fila de lista de quedada**: miniatura cuadrada de 66 px, título, la línea de fecha y hora, «lugar · distancia», y a la derecha la insignia de estado temporal arriba y el chevron abajo. Variantes **próxima** (con los apuntados) y **pasada** (con las estrellas y el nº de valoraciones).
12. **Chip de filtro**: borde sutil en reposo, relleno violeta pleno cuando está activo. Variantes «activo con ×» para quitarlo desde la lista y **desactivado** al 42 % de opacidad, que hace falta para los filtros de estrellas en Próximas.
13. **Galería del evento**: cuadrícula de tres columnas de fotos cuadradas con 5 px de separación, cada una con el nombre de quien la subió en una píldora translúcida abajo a la izquierda. Última celda: recuadro de borde discontinuo con un «+» para añadir. Variante **vacía**: «Todavía no hay fotos de esta quedada».
14. **Tarjeta de valoración**: avatar circular con iniciales, nombre, antigüedad («hace 2 días»), la etiqueta «Estaba apuntado», estrellas a la derecha, texto del comentario y acciones. Crea tres variantes: **normal**, **propia** (acciones Editar y Borrar mi valoración) y **censurada** (el comentario sustituido por «Comentario eliminado por moderación» en cursiva atenuada, con una línea roja de 2 px a la izquierda, y las estrellas intactas).
15. **Botón primario**: ancho completo, degradado violeta, sombra violeta difusa. Variantes secundario (gris), contorno, **destructivo** (fondo rojo al 13 %, borde y texto rojos) y desactivado (gris, sin sombra).
16. **Campo de texto**: etiqueta encima de 12 px, caja de superficie con borde suave y radio 14 px. Variantes en reposo, **con foco** (borde violeta y halo de violeta tinte), **de contraseña** (botón de ojo a la derecha), **con error** (borde rojo y mensaje debajo) y **área de texto** con contador «0/600» alineado a la derecha.
17. **Casilla de verificación**: cuadrado de 19 px, radio 6 px, borde sutil en reposo y relleno violeta pleno con check blanco al marcarla.
18. **Fila de opción con radio**: nombre a la izquierda y subtítulo atenuado debajo, círculo de 21 px a la derecha; al estar activa, borde violeta con punto violeta centrado. Varias filas apiladas dentro de una tarjeta, separadas por una línea de 1 px.
19. **Hoja inferior**: panel que sube desde abajo con asa de 38 × 4 px, radio superior de 24 px y fondo oscurecido detrás. Variantes de **acciones** (filas con icono, título y subtítulo, las destructivas en rojo, y filas desactivadas al 42 %), de **filtros**, de **orden**, de **lista de apuntados** y de **confirmación** (título, explicación y dos botones).
20. **Segmentos**: dos o tres botones dentro de una cápsula de 12 px de radio; el activo con relleno violeta pleno. Para Próximas / Pasadas y para Día / Mes / Año.
21. **Desglose de valoración**: nota grande a la izquierda con sus estrellas y el nº de valoraciones; a la derecha, cinco barras de 5 a 1 estrellas con relleno en degradado violeta y el número de votos al final.
22. **Pin del mapa**: lágrima violeta de 26 × 34 px con borde violeta brillante y una píldora blanca encima con la fecha corta («4 dic»). Variante atenuada al 50 % para las pasadas.
23. **Tu ubicación**: punto azul de 14 px con borde blanco y halo azul translúcido de 44 px.
24. **Aviso informativo**: caja de borde discontinuo con icono violeta a la izquierda, 11,8 px de texto. Para las explicaciones dentro de la app.
25. **Estado vacío**: círculo de 64 px en violeta tinte con icono, título de 15 px, párrafo atenuado centrado y, opcionalmente, un botón pequeño debajo.

### Pantallas (crea las 16, en este orden)

**1 · Inicio** — Saludo «Buenas noches, Aleix» con la ubicación debajo («Gràcia, Barcelona») y un pin violeta. Buscador en forma de píldora. Tres tarjetas de estadística en fila (Asistencias, Publicadas, Este mes). Tarjeta destacada **«Hoy»** con degradado violeta: la hora grande, el título de la quedada, el lugar, la insignia que late y un botón «Ver la quedada»; crea también su variante vacía, «Hoy no hay ninguna quedada». Sección **«Esta semana»** con carrusel horizontal de tarjetas, cada una con su chip de fecha. Fila de chips con los tipos de quedada y un enlace «Ver todo» a la pantalla 7. Sección «Cerca de ti» como lista vertical de 4 filas, con enlace «Ver mapa». Tarjeta de degradado violeta «Quién va a más quedadas» con un botón a los rankings. Sección **«Las últimas que han pasado»** con tres filas en su variante pasada. Al pie, un aviso sobre dónde se guardan las fotos.

**2 · Explorar y filtrar** — Título «Explorar» y botón de filtros en la barra superior, con un **punto violeta** encima cuando hay filtros puestos. **Segmentos Próximas / Pasadas** justo debajo: son dos mundos distintos y el resto de la pantalla cambia con ellos. Buscador con botón de borrar y el aviso de que admite los comodines `*` y `?`. Fila con el recuento («7 quedadas») y un chip de orden que abre la hoja de orden. Debajo, los chips de los filtros activos con su × y un chip «Quitar filtros». Lista de filas de quedada. Crea **las dos variantes de la pantalla**: en **Próximas**, ordenadas por distancia, con los apuntados en cada fila; en **Pasadas**, con las estrellas y el nº de valoraciones. Y el **estado vacío**: «Ninguna quedada coincide».

**3 · Mapa y radio** — Mapa oscuro a pantalla completa con manzanas, calles, dos parques en verde muy apagado y una lámina de agua. Pines violetas con su píldora de fecha, los de las quedadas pasadas atenuados. Tu ubicación como punto azul con halo, y alrededor un **círculo de radio con borde discontinuo violeta** y relleno violeta al 7 %. Arriba a la derecha, tres botones circulares translúcidos (capas, filtro, centrar). Píldora central arriba con el radio activo, pulsable, que cicla entre 1 km, 5 km, 20 km y todo. Panel inferior deslizable con asa, título «4 quedadas · 5 km» y carrusel de tarjetas.

**4 · Ficha de la quedada** — **Crea las tres variantes de esta pantalla: próxima, hoy y pasada.** Es la pantalla donde más se nota el paso del tiempo.

Cabecera de foto a sangre de 252 px con degradado oscuro encima; botones circulares translúcidos de atrás, guardar, compartir y, solo para el autor o el administrador, uno de más acciones. Sobre la foto, insignias (categoría / estado temporal), el título en 23 px y debajo «autor · a 1,4 km de ti». Debajo de la foto, un bloque de **cuándo y dónde** con un icono de calendario de 42 px, la fecha completa («sábado, 6 de diciembre»), la hora en violeta y el lugar. Barra de aforo. Pila de avatares de los apuntados, pulsable, que abre la hoja con la lista entera. Cuadrícula de cuatro datos (categoría, aforo, publicada por, fecha de publicación). Descripción. Sección «Dónde es» con un mini mapa de 142 px donde se ven el pin y tu punto azul unidos por una línea discontinua, y una píldora con la distancia; debajo, una fila pulsable «Abrir en Google Maps» con las coordenadas.

Lo que cambia entre las tres variantes:

- **Próxima y hoy:** botón primario **«Apuntarme»** o, si ya estás, botón destructivo «Desapuntarme» con la etiqueta «Estás apuntado» encima; cuando el aforo está completo, el botón desactivado y el aviso «Aforo completo. Si alguien se cae, se libera la plaza». En lugar de la galería y de las valoraciones, **un aviso de borde discontinuo**: «Las fotos y las valoraciones se abren cuando la quedada haya pasado».
- **Pasada:** sin botón de apuntarse. Se abren la **galería del evento** (con el aviso de que las sube quien fue) y la sección de valoraciones, con el desglose y tres tarjetas, una de ellas censurada. El bloque de valorar tiene tres estados: el botón **«Valorar la quedada»**, el botón «Editar mi valoración» si ya la escribiste, y un aviso —no un botón apagado— con el texto «Solo pueden valorar los que estaban apuntados. En esta no estabas». Crea también el estado vacío «Todavía nadie la ha valorado».

**5 · Valorar la quedada** — Barra superior con «X» y título «Tu valoración». Tarjeta compacta de la quedada con la fecha en que se celebró. Pregunta centrada «¿Qué tal la quedada?» y 5 estrellas grandes de 36 px seleccionables, con la etiqueta debajo (Muy mala / Mala / Normal / Buena / Excelente) y «Pulsa una estrella» mientras no haya ninguna. Área de texto opcional con contador 0/600 y el texto de ayuda «Cuenta lo que le serviría a quien se lo esté pensando para la próxima: si había sitio, si se llenó, si el lugar era el que decía». Bloque de fotos con recuadro de borde discontinuo «Añadir». Botón primario «Publicar la valoración», **desactivado hasta que haya estrellas**; crea también la variante activada y la de edición, esta con un botón destructivo «Borrar mi valoración» debajo.

**6 · Crear / editar quedada** — Barra superior con flecha atrás y título «Nueva quedada». Recuadro de añadir foto de 132 px con el texto «El cartel de la quedada» y el aviso de que se sube a Firebase Storage. Campo de título y área de texto de descripción. Fila de chips para elegir la categoría. Bloque **«Cuándo»**, marcado con un «+» violeta de añadido: un selector de fecha —fila horizontal de chips de fecha de los próximos días— y un campo de hora; debajo, la frase «sábado, 6 de diciembre a las 20:00» calculada con lo que haya elegido. Campo de **aforo**, también con «+». Campo de lugar. Bloque **«Posición GPS»** con dos filas de opción: **Automática** («la lee del GPS del móvil, ahora mismo») y **Manual** («escribes latitud y longitud a mano»). Crea los **dos estados**: con Automática, un botón «Leer el GPS ahora» y, una vez leído, las coordenadas y «precisión ±6 m»; con Manual, dos campos de latitud y longitud, y la variante con error «La latitud va de −90 a 90». En la variante de **edición**, el aviso «El autor y la fecha de publicación no se pueden cambiar». Crea además la variante con error en el aforo: «El aforo tiene que ser de al menos una plaza».

**7 · Categorías** — Barra superior con flecha atrás, título «Categorías» y, **solo para el administrador**, un botón «+». Buscador con el aviso de que admite `*` y `?` y que los resultados salen ordenados por nombre. Lista de filas con la imagen de la categoría, el nombre y «4 quedadas»; con el rol de administrador, un botón de tres puntos a la derecha de cada fila. Crea dos variantes de la pantalla: la del administrador y la del usuario normal, esta con un aviso de que solo el administrador puede crear, modificar y eliminar categorías. Crea también el estado vacío «Ninguna categoría coincide».

**8 · Ficha de categoría** — Cabecera de imagen a sangre de 200 px con el nombre, una insignia con el nº de quedadas y otra con la nota media de las que ya han pasado; para el administrador, el botón de más acciones. Debajo, la descripción completa, la lista de las **próximas** de esa categoría y, más abajo, la de las **pasadas**. Diseña además la **hoja de acciones del administrador** con «Editar categoría» y «Eliminar categoría», y la **hoja de aviso** que sale al intentar eliminar una categoría con quedadas: «Clásicos tiene 4 quedadas. Muévelas o elimínalas antes».

**9 · Crear / editar categoría** — Barra superior con flecha atrás. Recuadro de imagen de 118 px. Campos de nombre y descripción. Aviso de que solo el administrador puede hacerlo. Botón primario, con su variante desactivada.

**10 · Rankings día / mes / año** — Barra superior con título «Rankings» y subtítulo «Quién ha ido a más hoy». Segmentos Día / Mes / Año. **Podio de tres**: el primero más alto y con borde violeta, medallas circulares numeradas (dorada, plateada, bronce) solapando la tarjeta, avatar con iniciales, y debajo el nombre y el número de asistencias. Después, lista de filas de ranking: posición, avatar, nombre, «última, hace 2 h» y el número de asistencias en violeta a la derecha; la fila propia con fondo de violeta tinte y la etiqueta «· Tú», y la primera con un borde violeta. Al pie, una tarjeta con «Estás 5º en este ranking» y el aviso de que los puntos son las quedadas a las que se ha ido en el periodo y que **una quedada que todavía no ha ocurrido no puntúa**. Crea también el estado vacío «Todavía no hay puntuaciones».

**11 · Mi perfil** — Barra superior con título y engranaje que lleva a Configuración. Tarjeta con avatar circular de 62 px con iniciales, nombre y fecha de alta. Botón de contorno «Editar perfil». Tres tarjetas de estadística (Asistencias, Publicadas, Media que doy). Tarjeta de progreso con degradado violeta: «Nivel 4 · Habitual», «2 quedadas para el nivel 5» y barra de progreso. Segmentos **Apuntado / He ido / Publico** con sus tres listas y sus tres estados vacíos. Abajo, separador fino, filas pulsables de Configuración, Categorías y Rankings, y un botón rojo «Cerrar sesión».

**12 · Editar perfil** — Barra superior con flecha atrás. Avatar grande con un botón «Cambiar» al lado. Campos de nombre («Así te verán los demás en tus valoraciones») y correo («Es el que usas para entrar»), con sus variantes de error. Campo **«Tu coche»** («Qué llevas, si te apetece contarlo») y área de texto «Sobre ti», los dos opcionales. Fila pulsable «Cambiar la contraseña · Te enviamos un enlace al correo» que lleva a la pantalla 15. Botón primario «Guardar cambios».

**13 · Iniciar sesión** — Sin barra inferior ni FAB: es previa a entrar. Logotipo «Ralentí» centrado y grande (34 px, peso 760, con la «í» en violeta brillante) y el lema debajo: «Todas las quedadas en un sitio, y no en catorce grupos distintos». Campo de correo y campo de contraseña con botón de ojo. Debajo, alineado a la derecha, el enlace **«¿Has olvidado la contraseña?»**. Botón primario «Iniciar sesión», separador con la palabra «o» entre dos líneas finas, y botón secundario «Crear una cuenta». Al pie, un aviso atenuado de 11 px: «Maqueta sin autenticación real. Nada se envía a ningún servidor».

**14 · Crear cuenta** — Barra superior con flecha atrás y título. Campos de nombre («Como te verán los demás»), correo, contraseña («Mínimo 8 caracteres») con ojo, y repetir contraseña con un aviso en rojo claro debajo cuando no coinciden. Casilla «Acepto los términos de uso y la política de privacidad». Botón primario **desactivado** hasta que los cuatro campos estén completos, las contraseñas coincidan y la casilla esté marcada; crea también la variante activada.

**15 · Recuperar contraseña** — Barra superior con flecha atrás y título. Tarjeta con el titular «¿Has olvidado la contraseña?» y el texto «Escribe tu correo y te enviamos un enlace para crear una nueva». Campo de correo y botón primario «Enviar el enlace». Crea **dos estados**: el formulario y la confirmación, esta con un círculo de 64 px en violeta tinte con un icono de sobre, el título «Enlace enviado» y un botón secundario «Volver a iniciar sesión».

**16 · Configuración** — Barra superior con flecha atrás y título. Tres secciones. **«Idioma de la app»**, con una tarjeta de tres filas de opción —**Català**, **Castellano** y **English**— y un aviso de que solo cambia los textos de la app. **«Rol (solo de la maqueta)»**, con dos filas de opción, Usuario y Administrador, y el aviso de que en la app final el rol viene de la cuenta. **«Categorías»**, con una fila pulsable que lleva a la pantalla 7.

### Roles

Crea las variantes de administrador de las pantallas 4, 7, 8 y 11. Con el rol de administrador aparecen, y **solo entonces**:

- La franja roja bajo la barra de estado.
- En Categorías, el botón «+» y el de tres puntos en cada fila, con su hoja de editar y eliminar.
- En la ficha de la quedada pasada, en cada tarjeta de valoración ajena, dos botones rojos: **«Censurar el comentario»** (borra el texto y deja las estrellas) y **«Eliminar la valoración»** (borra la nota entera y recalcula la media).
- El botón de más acciones en cualquier quedada, no solo en las propias.

El autor de una quedada, aunque no sea administrador, puede editarla y eliminarla; al eliminarla se van también los apuntados, las fotos y las valoraciones, y la hoja de confirmación lo dice. No puede cambiar el autor, la fecha de publicación ni las valoraciones.

### Idiomas

Crea las tres variantes de idioma de los textos de la interfaz (catalán, castellano, inglés) como modos de una colección de variables de Figma llamada `idioma`, y enlaza cada capa de texto de la app a su variable de cadena.

- **Sí cambian:** filtros y chips, etiquetas de la barra inferior, títulos de pantalla y de sección, botones, avisos, estados vacíos, las insignias de estado temporal («En 3 días» / «En 3 dies» / «In 3 days»), los nombres de los días y los meses, las marcas de tiempo, las etiquetas de las estrellas y el separador decimal de las notas (4,3 en catalán y castellano; 4.3 en inglés).
- **No cambian:** títulos de quedada, nombres y descripciones de categoría, lugares, textos de las valoraciones y nombres de usuario. Son contenido, no interfaz.
- Las horas van siempre en formato de 24 horas, en los tres idiomas.

### Reglas

- Usa auto layout en todo y nombra las capas de forma descriptiva.
- Las fotos son marcadores de posición: bloques con degradado oscuro en violeta apagado y gris, sin fotos de archivo. Etiqueta cada uno discretamente como «Foto».
- Datos de ejemplo **inventados**, con topónimos genéricos de Barcelona. Quedadas: **Dimecres de cafè · Glòries**, **Rodada nocturna al Tibidabo**, **JDM Night · Zona Franca**, **Clàssics al Port Vell**, **V8 i Barbacoa · Castelldefels**, **Cafè i Benzina · Montjuïc**, **Ruta de les Cinc Corbes**, **Nocturna al Fòrum**, **Americans al Drive-in**. Categorías: **Café y coches**, **Clásicos**, **JDM**, **Americanos**, **Ruta** y **Track day**. Usuarios: **Aleix**, **Marta Puig**, **Quim Serra**, **Laia Fontana**, **Bernat Roca**, **Núria Vidal**, **Carla Mir**, **Ingrid Solé**. Ningún club, evento ni marca real detrás.
- **Pon fechas de los tres estados**: al menos una quedada hoy, tres o cuatro próximas y cinco o seis pasadas, para que se vean las tres variantes de ficha y los rankings del día, del mes y del año tengan datos.
- Datos coherentes entre pantallas: si la JDM Night es el 6 de diciembre a las 20:00 y está a 4,2 km en el inicio, es el 6 de diciembre a las 20:00 y está a 4,2 km en el mapa, en Explorar y en su ficha. Y los apuntados de la barra de aforo son los mismos que los de la pila de avatares y los de la hoja de la lista.
- Conecta el prototipo: navegación inferior entre las 5 pestañas, tarjeta o fila de quedada → ficha, «Apuntarme» → la misma ficha con el estado cambiado, «Valorar la quedada» → pantalla 5, FAB → crear quedada, pin del mapa → ficha, chip de categoría → ficha de categoría, engranaje → Configuración, y el flujo de acceso iniciar sesión ↔ crear cuenta ↔ recuperar contraseña.
- Las pantallas 13, 14 y 15 van **sin barra inferior ni FAB**. Las 5 pestañas de la barra inferior no cambian nunca: la ficha, valorar, las categorías, los formularios, el acceso y la configuración se alcanzan por navegación, no por pestaña.
- El FAB no aparece en los formularios, en valorar, en Categorías, en Rankings ni en Configuración.

### Tres avisos sobre el enunciado

Ponlos como texto visible en el prototipo, dentro de los avisos de borde discontinuo:

1. **Las fotos van a Firebase Storage, no a Firestore.** El enunciado dice «las imágenes se han de almacenar al Firestore», pero Firestore tiene un límite de 1 MiB por documento y una foto de móvil no cabe. Lo correcto es subir el binario a Firebase Storage y guardar en Firestore solo la URL de descarga.
2. **Las puntuaciones de los rankings son asistencias**, no puntos de un juego. El RF26 pedía un juego de aprendizaje con cuenta atrás y audio; aquí no hay juego, y por eso ese requisito queda sin cubrir. Los rankings del día, del mes y del año cuentan las quedadas a las que se ha ido en cada periodo.
3. **Filtrar y ordenar por valoración solo funciona en las pasadas.** Una quedada que no ha ocurrido no tiene valoraciones, así que en el segmento Próximas los chips de estrellas y el orden «Mejor valoradas» salen **desactivados con el motivo escrito**, no desaparecen sin explicación. Dibuja ese estado: es la consecuencia directa de que una quedada sea un evento y no un sitio.

---

## PROMPTS DE REFINAMIENTO

Úsalos de uno en uno, después del principal:

- `Añade a la ficha de la quedada una cuenta atrás grande para las que son hoy: horas y minutos que faltan, en cifras tabulares.`
- `Diseña la hoja de filtros completa: segmento de próximas o pasadas, chips de categoría, dos campos de distancia mínima y máxima, chips de rango rápido, chips de estrellas en estado desactivado con su motivo, y los botones Restablecer y Aplicar.`
- `Añade una pantalla de calendario mensual con un punto violeta en los días que tienen quedada y la lista del día seleccionado debajo.`
- `Crea la hoja de la lista de apuntados completa: buscador, filas con avatar, nombre y coche, y la etiqueta del autor en la primera.`
- `Añade un visor de la galería a pantalla completa, con el deslizamiento entre fotos, el nombre de quien la subió y el botón de denunciarla.`
- `Crea el estado de carga de cada pantalla con placeholders esqueleto.`
- `Añade una pantalla de quedadas guardadas, accesible desde el perfil.`
- `Añade al mapa la capa de rutas: las quedadas de categoría Ruta dibujadas como una línea violeta con el punto de salida y el de llegada.`
- `Crea el estado de error de los campos de acceso: borde rojo, icono de aviso y mensaje debajo.`
- `Crea las variantes de modo claro de todos los componentes, manteniendo el violeta #8B5CF6 como primario.`
- `Convierte los colores en variables de Figma agrupadas en color/fondo, color/texto, color/marca y color/peligro.`
- `Añade el juego de aprendizaje que pide el RF26: una pantalla de puzle con cuenta atrás de 20 segundos, control de sonido, pantalla de resultado con la puntuación y su propio ranking del día, separado del de asistencias.`
