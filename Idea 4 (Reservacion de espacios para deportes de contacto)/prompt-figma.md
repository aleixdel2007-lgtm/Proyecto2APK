# Prompt para Figma Make / First Draft

> Pega el bloque de abajo tal cual. Después usa los prompts de refinamiento
> (al final del archivo) para ajustar pantalla por pantalla.

---

## PROMPT PRINCIPAL

Diseña el prototipo de una **app móvil Android** llamada **Ronda**, de reserva de espacios para deportes de contacto. Marco de 393 × 852 px (Pixel). Tema oscuro. Español de España.

### Concepto

Los rings, los tatamis y las jaulas están dentro de clubes privados que no publican nada. Si quieres una hora de tatami para hacer rondas con dos amigos, tienes que llamar por teléfono, que te digan que ya está cogido, o plantarte allí y encontrarte una clase. Ronda dice **qué sala está libre, a qué hora y cuánto cuesta**, y la reservas por horas.

Tres decisiones que mandan sobre todo el diseño:

- **La hora es la unidad de todo.** Las reservas son de una hora en punto. Toda la app gira alrededor de una rejilla de franjas horarias, no de un calendario de días.
- **La disponibilidad es la información principal**, al mismo nivel que la distancia. Cada tarjeta y cada fila de lista dicen si la sala tiene horas libres hoy; la pantalla de Inicio arranca con «Libre ahora».
- **Solo valora quien ya ha entrenado allí.** Hace falta una reserva pasada en esa sala. Quien no la tiene ve el motivo escrito, no un botón apagado sin explicación.

Hay **dos roles**: usuario y administrador. El administrador, además de lo que puede hacer cualquiera, gestiona las categorías, elimina valoraciones y censura comentarios. Sus acciones son las únicas en rojo.

La app está en **tres idiomas** (catalán, castellano e inglés), elegibles en Configuración. El idioma cambia solo los textos propios de la app; los nombres de las salas, los clubes y las valoraciones se quedan como se escribieron.

### Sistema de color (úsalos exactamente, créalos como variables de Figma)

- Fondo: `#050A0B`
- Superficie: `#0E1618` · Superficie elevada: `#152123` · Superficie 3: `#1D2C2F`
- Borde: `#27393D` · Borde suave: `#1C2A2D`
- Texto: `#EFF7F8` · Texto secundario: `#A8BFC3` · Texto atenuado: `#74898D`
- **Cian primario: `#06B6D4`** · Cian brillante: `#3DE0F0` · Cian profundo: `#0B4A57` · Cian tinte: `#06B6D4` al 14 % de opacidad, y una segunda variante al 28 %
- Dorado `#FFC247` — **solo** para las estrellas
- Blanco `#FFFFFF` — **solo** para el punto de «tu ubicación» en el mapa
- Rojo `#E5484D` — **solo** para eliminar, censurar y anular, y para la franja de administrador

Cian y negro son los protagonistas. Ningún otro color decorativo. Si una pantalla no tiene nada que borrar, no aparece ni un píxel de rojo.

### Tipografía y forma

- Una sola familia sans-serif (Inter o similar). Títulos de pantalla 17,5 px peso 680; títulos de ficha 23 px peso 720; ambos con tracking ligeramente negativo. Cuerpo 13,5 px. Metadatos 11-12 px. Cifras grandes (nota media, puntos, precios, horas) con tracking −0,02 em y **cifras tabulares**, que en una rejilla de horas se nota.
- Radios: tarjetas 16 px, botones y campos 14 px, franjas horarias y chips de día 12 px, FAB 19 px, chips y avatares circulares, marco del móvil 38 px.
- Margen lateral de 18 px en todas las pantallas.

### Componentes (créalos como componentes reutilizables con variantes)

1. **Barra de estado** Android de 30 px: hora 19:12, cobertura, wifi, batería.
2. **Franja de rol**: tira de 22 px bajo la barra de estado, fondo rojo al 13 %, punto rojo y el texto «Estás viendo la app como administrador» en mayúsculas de 10,5 px. Solo visible con el rol de administrador.
3. **Navegación inferior** de 5 pestañas: Inicio, Explorar, Reservas, Rankings, Perfil. La activa lleva el icono sobre una píldora de cian tinte y la etiqueta en blanco.
4. **FAB** cuadrado redondeado de 58 px, esquina inferior derecha, degradado cian brillante → cian profundo, icono «+». Publica una sala nueva.
5. **Chip de día** de 52 px de ancho para el selector de fechas: día de la semana abreviado arriba en 9,5 px, número del día en 17 px peso 730, y debajo en cian el recuento de horas libres («4 libres»). Variantes **en reposo**, **seleccionado** (relleno cian pleno) y **sin horas** (el recuento en gris y la palabra «completo»).
6. **Franja horaria**: botón de la rejilla, con la hora en punto («19:00») y debajo una etiqueta de 9,5 px en mayúsculas. Crea **cuatro variantes**: **libre** (superficie con borde suave, etiqueta «Libre» en cian, y al pasar por encima borde cian y fondo de cian tinte), **ocupada** (superficie elevada, **borde discontinuo**, todo en gris atenuado), **tu reserva** (relleno cian pleno, texto blanco, etiqueta «Tu reserva») y **pasada** (al 35 % de opacidad). La rejilla es de **tres columnas** con 8 px de separación.
7. **Leyenda de la rejilla**: tres parejas de cuadradito de 11 px y etiqueta de 10,5 px — libre, ocupado y tu reserva — en una sola fila bajo la rejilla.
8. **Etiqueta de precio**: cifra en 16 px peso 730 en cian brillante y, pegado detrás, «/h» en 10,5 px atenuado. Variante pequeña para las filas de lista.
9. **Valoración en estrellas**: 5 estrellas doradas con **relleno parcial por degradado** (debe poder mostrar 4,7 estrellas). Variantes de 11, 13 y 32 px.
10. **Tarjeta de sala horizontal** (184 px de ancho): foto arriba de 100 px con la insignia de disponibilidad sobre ella, nombre de la sala a dos líneas, la hora libre en cian, el club en atenuado y, al pie, «distancia · precio/h».
11. **Fila de lista de sala**: miniatura cuadrada de 58 px, nombre, estrellas + nota (o «Sin valoraciones»), línea de «club · distancia», **precio en cian a la derecha** y chevron.
12. **Insignia de disponibilidad**: píldora de 10,5 px. Variantes **«Libre ahora»** (relleno cian pleno con un punto blanco que late), **«4 horas libres hoy»** (cian tinte), **«Hoy ya no queda ninguna hora libre»** (gris) y una versión translúcida oscura para ponerla encima de las fotos.
13. **Fila de reserva**: a la izquierda, una columna de 54 px con la hora en 15 px peso 730 y debajo «jue 4» en mayúsculas atenuadas, separada por una línea vertical de 1 px; a la derecha, el nombre de la sala y «club · precio · Mañana». Variante **pasada** al 72 % de opacidad. Debajo de cada fila, una tira de botoncitos de píldora: en las próximas «Anular la reserva» (rojo) y «Elegir la hora»; en las pasadas «Valorar» o «Editar» + «Ya valorada».
14. **Resumen de reserva**: lista de filas clave-valor separadas por líneas de 1 px (Sala, Club, Cuándo, Duración, Precio por hora) y una última fila **Total** con el importe en 17 px peso 730 en cian brillante.
15. **Equipamiento**: fila de píldoras que se ajustan en varias líneas, cada una con un check cian y su etiqueta (Vestuarios, Duchas, Taquillas, Parking, Material incluido, Climatizada). Variante **ausente**: la misma píldora con una × gris, el texto atenuado y al 55 % de opacidad. Se muestran **las seis siempre**, para que se vea también lo que no hay.
16. **Tarjeta de valoración**: avatar circular con iniciales, nombre, antigüedad («hace 2 días»), la etiqueta «Ha entrenado aquí», estrellas a la derecha, texto del comentario y acciones. Crea tres variantes: **normal**, **propia** (acciones Editar y Borrar mi valoración) y **censurada** (el comentario sustituido por «Comentario eliminado por moderación» en cursiva atenuada, con una línea roja de 2 px a la izquierda, y las estrellas intactas).
17. **Botón primario**: ancho completo, degradado cian, sombra cian difusa. Variantes secundario (gris), contorno, **destructivo** (fondo rojo al 13 %, borde y texto rojos) y desactivado (gris, sin sombra).
18. **Campo de texto**: etiqueta encima de 12 px, caja de superficie con borde suave y radio 14 px. Variantes en reposo, **con foco** (borde cian y halo de cian tinte), **de contraseña** (botón de ojo a la derecha), **con error** (borde rojo y mensaje debajo) y **área de texto** con contador «0/600» alineado a la derecha.
19. **Casilla de verificación**: cuadrado de 19 px, radio 6 px, borde sutil en reposo y relleno cian pleno con check blanco al marcarla.
20. **Fila de opción con radio**: nombre a la izquierda y subtítulo atenuado debajo, círculo de 21 px a la derecha; al estar activa, borde cian con punto cian centrado. Varias filas apiladas dentro de una tarjeta, separadas por una línea de 1 px.
21. **Hoja inferior**: panel que sube desde abajo con asa de 38 × 4 px, radio superior de 24 px y fondo oscurecido detrás. Variantes de **acciones** (filas con icono, título y subtítulo, las destructivas en rojo, y filas desactivadas al 42 %), de **filtros**, de **orden**, de **confirmación de reserva** (con el resumen del componente 14) y de **confirmación destructiva** (título, explicación y dos botones).
22. **Segmentos**: dos o tres botones dentro de una cápsula de 12 px de radio; el activo con relleno cian pleno. Para Día / Mes / Año y para Próximas / Pasadas.
23. **Desglose de valoración**: nota grande a la izquierda con sus estrellas y el nº de valoraciones; a la derecha, cinco barras de 5 a 1 estrellas con relleno en degradado cian y el número de votos al final.
24. **Pin del mapa**: lágrima cian de 30 × 38 px con borde blanco y una píldora blanca encima que muestra el **precio por hora**. Variante atenuada al 45 % para las salas sin horas libres hoy.
25. **Tu ubicación**: punto **blanco** de 14 px con borde del color del fondo y halo blanco translúcido de 44 px.
26. **Aviso informativo**: caja de borde discontinuo con icono cian a la izquierda, 11,8 px de texto. Para las explicaciones dentro de la app.
27. **Estado vacío**: círculo de 64 px en cian tinte con icono, título de 15 px, párrafo atenuado centrado y, opcionalmente, un botón pequeño debajo.

### Pantallas (crea las 18, en este orden)

**1 · Inicio** — Saludo «Buenas tardes, Aleix» con la ubicación debajo («Gràcia, Barcelona») y un pin cian. Buscador en forma de píldora. Tres tarjetas de estadística en fila (Entrenos, Esta semana, Salas mías). Tarjeta destacada **«Tu próxima reserva»** con degradado cian: la hora grande, el nombre de la sala, el club y un botón «Ver la sala»; crea también su variante vacía, «No tienes ninguna hora reservada», con el botón «Buscar una sala». Sección **«Libre ahora»** con carrusel horizontal de tarjetas de sala, cada una con la hora libre más próxima. Fila de chips con los tipos de sala y un enlace «Ver todo» a la pantalla 9. Sección «Cerca de ti» como lista vertical de 4 filas, con enlace «Ver mapa». Tarjeta de degradado cian «Quién entrena más» con un botón a los rankings. Al pie, un aviso sobre dónde se guardan las fotos.

**2 · Explorar y filtrar** — Título «Explorar» y botón de filtros en la barra superior, con un **punto cian** encima cuando hay filtros puestos. Buscador con botón de borrar y el aviso de que admite los comodines `*` y `?` y que **busca también por nombre de club**. Fila con el recuento («13 salas») y un chip de orden que abre la hoja de orden. Debajo, los chips de los filtros activos, cada uno con una × para quitarlo, y un chip «Quitar filtros». Lista de filas de sala. Crea también el **estado vacío**: «Ninguna sala coincide».

**3 · Mapa y radio** — Mapa oscuro a pantalla completa con manzanas, calles, dos parques en verde muy apagado y una lámina de agua. Pines cian con su píldora de precio, los que no tienen horas libres hoy atenuados. Tu ubicación como punto **blanco** con halo, y alrededor un **círculo de radio con borde discontinuo cian** y relleno cian al 7 %. Arriba a la izquierda, un botón circular translúcido de volver; a la derecha, tres (capas, filtro, centrar). Píldora central arriba con el radio activo, pulsable, que cicla entre 1 km, 5 km, 20 km y todo. Panel inferior deslizable con asa, título «5 salas · 5 km» y carrusel de tarjetas.

**4 · Ficha de la sala** — Cabecera de foto a sangre de 252 px con degradado oscuro encima; botones circulares translúcidos de atrás, guardar, compartir y, solo para el autor o el administrador, uno de más acciones. Sobre la foto, insignias (categoría / insignia de disponibilidad), el nombre de la sala en 23 px y debajo «club · a 1,2 km de ti». Debajo de la foto, una fila con la **etiqueta de precio grande a la izquierda** y las estrellas con la nota a la derecha. Botón primario **«Reservar una hora»**. Cuadrícula de cuatro datos (aforo, horario, publicada por, fecha de publicación). Fila de **equipamiento** con las seis píldoras, presentes y ausentes. Descripción. Sección **«Horas libres hoy»** con una tira de hasta seis franjas horarias pulsables y un enlace «Ver los 14 días» que lleva a la pantalla 5; crea también su variante «Hoy ya no queda ninguna hora libre», con el botón «Mirar mañana». Sección «Dónde está» con un mini mapa de 142 px donde se ven el pin y tu punto blanco unidos por una línea discontinua, y una píldora con la distancia; debajo, una fila pulsable «Abrir en Google Maps» con la dirección y las coordenadas. Tarjeta de desglose de valoración. Sección «Lo que dicen los que han entrenado aquí» con tres tarjetas de valoración, **de más reciente a más antigua**, una de ellas censurada. Crea tres variantes del bloque de valorar: el botón **«Valorar la sala»**, el botón «Editar mi valoración» si ya la has escrito, y un **aviso de borde discontinuo** —no un botón apagado— con el texto «Para valorar esta sala tienes que haber entrenado en ella. Reserva una hora y podrás contar qué tal». Crea también el estado vacío «Todavía nadie la ha valorado».

**5 · Reservar una hora** — **La pantalla más importante de la app.** Barra superior con flecha atrás, título «Reservar» y subtítulo con el nombre de la sala. Tarjeta compacta de la sala con la etiqueta de precio y el horario. **Selector de día**: fila horizontal deslizable de 14 chips de día, el de hoy marcado «Hoy» y el seleccionado en cian pleno. Debajo, el día elegido escrito entero («jueves, 4 de diciembre») y el recuento de horas libres. **Rejilla de franjas horarias** de tres columnas con todas las horas de apertura de la sala, cada una en su estado (libre / ocupada / tu reserva / pasada). Leyenda debajo. Al pie, un aviso: «Las reservas son de una hora en punto. Puedes anularlas hasta dos horas antes». Crea **tres estados de la pantalla**: un día con horas libres, un día **completo** (todas ocupadas, con el aviso «Este día está completo. Prueba otro») y **hoy a última hora** (la mayoría de las franjas en estado pasado). Diseña además la **hoja de confirmación de reserva**: título «¿Reservar las 19:00?», el resumen de reserva completo con el total, y los botones «Confirmar la reserva» y «Cancelar». Y la **hoja de anular** para una franja que ya es tuya: «¿Anular tu reserva de las 19:00?» con el botón destructivo «Anular la reserva».

**6 · Mis reservas** — Barra superior con título «Mis reservas». Segmentos **Próximas / Pasadas** con el número en cada uno. En Próximas, filas de reserva ordenadas de la más cercana en el tiempo a la más lejana, con la etiqueta del día («Hoy», «Mañana», «En 3 días») y el botón rojo de anular; la primera con un aviso encima, «Tu siguiente hora es hoy a las 19:00». En Pasadas, las mismas filas atenuadas y ordenadas de la más reciente a la más antigua, con el botón «Valorar» o, si ya la valoraste, la etiqueta «Ya valorada» y el botón «Editar». Crea los **dos estados vacíos**: «No tienes ninguna hora reservada» con el botón «Buscar una sala», y «Todavía no has entrenado en ninguna sala».

**7 · Valorar la sala** — Barra superior con «X» y título «Tu valoración». Tarjeta compacta de la sala y, debajo, un aviso con la fecha de la última vez que entrenaste allí: «Entrenaste aquí el 28/11/2026». Pregunta centrada «¿Qué tal la sala?» y 5 estrellas grandes de 32 px seleccionables, con la etiqueta debajo (Muy mala / Mala / Normal / Buena / Excelente) y «Pulsa una estrella» mientras no haya ninguna. Área de texto opcional con contador 0/600 y el texto de ayuda «Cuenta lo que le serviría a quien se lo esté pensando: el estado del material, si hace calor, si había gente de más». Botón primario «Publicar la valoración», **desactivado hasta que haya estrellas**; crea también la variante activada y la de edición, esta con un botón destructivo «Borrar mi valoración» debajo.

**8 · Crear / editar sala** — Barra superior con flecha atrás y título «Nueva sala». Recuadro de añadir foto de 132 px y el aviso de que la foto se sube a Firebase Storage. Campos de nombre de la sala («Ring principal, Tatami gran…») y de **club** («El club o el polideportivo donde está»), los dos obligatorios. Área de texto de descripción. Fila de chips para elegir la categoría. **Dos campos en una fila: precio por hora (con el icono del euro) y aforo (con el icono de personas)**, los dos marcados con un «+» cian de añadido, y debajo el texto «El precio es por hora y por la sala entera, no por persona». Campo de **horario** con dos cajas, de y a, también marcado con «+», y debajo la frase «Abre de 08:00 a 22:00» calculada con lo que haya escrito. Campo de dirección. Bloque **«Posición GPS»** con dos filas de opción: **Automática** («la lee del GPS del móvil, ahora mismo») y **Manual** («escribes latitud y longitud a mano»). Crea los **dos estados**: con Automática, un botón «Leer el GPS ahora» y, una vez leído, las coordenadas y «precisión ±7 m»; con Manual, dos campos de latitud y longitud, y la variante con error «La latitud va de −90 a 90». Fila de chips de **equipamiento**, también con «+». En la variante de **edición**, el aviso «Quien la publicó y la fecha de publicación no se pueden cambiar». Crea además las variantes de error de precio («El precio no puede ser negativo»), de aforo («El aforo tiene que ser de al menos una persona») y de horario («La hora de cierre tiene que ser posterior a la de apertura»).

**9 · Categorías** — Barra superior con flecha atrás, título «Categorías» y, **solo para el administrador**, un botón «+». Buscador con el aviso de que admite `*` y `?` y que los resultados salen ordenados por nombre. Lista de filas con la imagen de la categoría, el nombre y «3 salas»; con el rol de administrador, un botón de tres puntos a la derecha de cada fila. Crea dos variantes de la pantalla: la del administrador y la del usuario normal, esta con un aviso de que solo el administrador puede crear, modificar y eliminar categorías. Crea también el estado vacío «Ninguna categoría coincide».

**10 · Ficha de categoría** — Cabecera de imagen a sangre de 200 px con el nombre, una insignia con el nº de salas, otra con la nota media de la categoría y otra con «Más barata: 7 €/h»; para el administrador, el botón de más acciones. Debajo, la descripción completa y la lista de las salas de esa categoría ordenadas por cercanía, con un enlace «Ver todo» que abre Explorar con el filtro de esa categoría ya puesto. Diseña además la **hoja de acciones del administrador** con dos filas: «Editar categoría» y «Eliminar categoría»; y la **hoja de aviso** que sale al intentar eliminar una categoría con salas: «Tatami tiene 3 salas. Muévelas o elimínalas antes».

**11 · Crear / editar categoría** — Barra superior con flecha atrás. Recuadro de imagen de 118 px. Campos de nombre y descripción. Aviso de que solo el administrador puede hacerlo. Botón primario, con su variante desactivada.

**12 · Rankings día / mes / año** — Barra superior con título «Rankings» y subtítulo «Quién ha entrenado más hoy». Segmentos Día / Mes / Año. **Podio de tres**: el primero más alto y con borde cian, medallas circulares numeradas (dorada, plateada, bronce) solapando la tarjeta, avatar con iniciales, y debajo el nombre y el número de sesiones. Después, lista de filas de ranking: posición, avatar, nombre, «deporte · última, 28/11» y el número de sesiones en cian a la derecha; la fila propia con fondo de cian tinte y la etiqueta «· Tú», y la primera con un borde cian. Al pie, una tarjeta con «Estás 4º en este ranking» y el aviso de que los puntos son las sesiones entrenadas en el periodo y que **una reserva que todavía no ha llegado no puntúa**. Crea también el estado vacío «Todavía no hay puntuaciones».

**13 · Mi perfil** — Barra superior con título y engranaje que lleva a Configuración. Tarjeta con avatar circular de 62 px con iniciales, nombre, fecha de alta y el deporte en cian. Botón de contorno «Editar perfil». Tres tarjetas de estadística (Entrenos, Salas mías, Media que doy). Tarjeta de progreso con degradado cian: «Nivel 3 · Veterano», «4 entrenos para el nivel 4» y barra de progreso. Segmentos **Próximas / Pasadas / Mías** con sus tres listas —las dos primeras con filas de reserva, la tercera con filas de sala— y sus tres estados vacíos. Abajo, separador fino y filas pulsables de Configuración, Categorías y Rankings, y un botón rojo «Cerrar sesión».

**14 · Editar perfil** — Barra superior con flecha atrás. Avatar grande con un botón «Cambiar» al lado. Campos de nombre («Así te verán los demás en tus valoraciones») y correo («Es el que usas para entrar»), con sus variantes de error. Campo **«Deporte»** con icono de guante («Boxeo, BJJ, muay thai…») y la ayuda «Sale en los rankings, al lado de tu nombre». Área de texto «Sobre ti», opcional. Fila pulsable «Cambiar la contraseña · Te enviamos un enlace al correo» que lleva a la pantalla 17. Botón primario «Guardar cambios».

**15 · Iniciar sesión** — Sin barra inferior ni FAB: es previa a entrar. Logotipo «Ronda» centrado y grande (34 px, peso 760, con la «o» en cian brillante) y el lema debajo: «Encuentra un ring, un tatami o una jaula libre, y resérvala por horas». Campo de correo y campo de contraseña con botón de ojo. Debajo, alineado a la derecha, el enlace **«¿Has olvidado la contraseña?»**. Botón primario «Iniciar sesión», separador con la palabra «o» entre dos líneas finas, y botón secundario «Crear una cuenta». Al pie, un aviso atenuado de 11 px: «Maqueta sin autenticación real. Nada se envía a ningún servidor».

**16 · Crear cuenta** — Barra superior con flecha atrás y título. Campos de nombre («Como te verán los demás»), correo, contraseña («Mínimo 8 caracteres») con ojo, y repetir contraseña con un aviso en rojo claro debajo cuando no coinciden. Casilla «Acepto los términos de uso y la política de privacidad». Botón primario **desactivado** hasta que los cuatro campos estén completos, las contraseñas coincidan y la casilla esté marcada; crea también la variante activada.

**17 · Recuperar contraseña** — Barra superior con flecha atrás y título. Tarjeta con el titular «¿Has olvidado la contraseña?» y el texto «Escribe tu correo y te enviamos un enlace para crear una nueva». Campo de correo y botón primario «Enviar el enlace». Crea **dos estados**: el formulario y la confirmación, esta con un círculo de 64 px en cian tinte con un icono de sobre, el título «Enlace enviado» y un botón secundario «Volver a iniciar sesión».

**18 · Configuración** — Barra superior con flecha atrás y título. Tres secciones. **«Idioma de la app»**, con una tarjeta de tres filas de opción —**Català**, **Castellano** y **English**— y un aviso de que solo cambia los textos de la app. **«Rol (solo de la maqueta)»**, con dos filas de opción, Usuario y Administrador, y el aviso de que en la app final el rol viene de la cuenta. **«Categorías»**, con una fila pulsable que lleva a la pantalla 9.

### Roles

Crea las variantes de administrador de las pantallas 4, 9, 10 y 13. Con el rol de administrador aparecen, y **solo entonces**:

- La franja roja bajo la barra de estado.
- En Categorías, el botón «+» y el de tres puntos en cada fila, con su hoja de editar y eliminar.
- En la ficha de la sala, en cada tarjeta de valoración ajena, dos botones rojos: **«Censurar el comentario»** (borra el texto y deja las estrellas) y **«Eliminar la valoración»** (borra la nota entera y recalcula la media).
- El botón de más acciones en cualquier sala, no solo en las propias.

Quien publicó una sala, aunque no sea administrador, puede editarla y eliminarla; al eliminarla se van también sus reservas, y la hoja de confirmación lo dice. No puede cambiar quién la publicó, la fecha de publicación ni las valoraciones.

### Idiomas

Crea las tres variantes de idioma de los textos de la interfaz (catalán, castellano, inglés) como modos de una colección de variables de Figma llamada `idioma`, y enlaza cada capa de texto de la app a su variable de cadena.

- **Sí cambian:** filtros y chips, etiquetas de la barra inferior, títulos de pantalla y de sección, botones, avisos, estados vacíos, las etiquetas de las franjas horarias (Libre / Lliure / Free), los nombres de los días y los meses, las etiquetas de día («Mañana» / «Demà» / «Tomorrow»), las marcas de tiempo, las etiquetas de las estrellas, los nombres del equipamiento y el separador decimal de las notas (4,7 en catalán y castellano; 4.7 en inglés).
- **No cambian:** nombres de sala y de club, nombres y descripciones de categoría, direcciones, textos de las valoraciones y nombres de usuario. Son contenido, no interfaz.
- Las horas van siempre en formato de 24 horas, en los tres idiomas.

### Reglas

- Usa auto layout en todo y nombra las capas de forma descriptiva.
- Las fotos son marcadores de posición: bloques con degradado oscuro en cian apagado y gris, sin fotos de archivo. Etiqueta cada uno discretamente como «Foto».
- Datos de ejemplo **inventados**. Clubes: **Club Gimnàstic Sant Martí**, **Acadèmia Gràcia BJJ**, **Fight Lab Poblenou**, **Box Clot**, **Centre Esportiu Sants**, **Poliesportiu Verneda**, **Dojo Horta**, **Castelldefels Combat**. Salas: **Ring principal**, **Tatami gran**, **Jaula octàgon**, **Sala de sacs**, **Tatami petit**, **Ring de competició**, **Sala polivalent A**, **Ring a l'aire lliure**. Categorías: **Ring de boxa**, **Tatami**, **Jaula MMA**, **Sala de sacs**, **Sala polivalent** y **Zona d'armes**, esta última **sin ninguna sala**, para que se pueda ver la regla de que solo se elimina una categoría vacía. Usuarios: **Aleix**, **Núria Bosch**, **Iván Peña**, **Yasmina Haddad**, **Said Amrani**, **Txell Romeu**. Precios de 7 a 24 €/h. Ningún club ni sala real detrás.
- Datos coherentes entre pantallas: si el tatami grande cuesta 15 €/h y está a 1,2 km en el inicio, cuesta 15 €/h y está a 1,2 km en el mapa, en Explorar y en su ficha. Y si en la rejilla las 19:00 del jueves salen ocupadas, salen ocupadas en todas las pantallas donde aparezca ese jueves.
- Conecta el prototipo: navegación inferior entre las 5 pestañas, tarjeta o fila de sala → ficha, «Reservar una hora» → pantalla 5, franja libre → hoja de confirmación → Mis reservas, fila de reserva pasada → valorar, FAB → crear sala, pin del mapa → ficha, chip de categoría → ficha de categoría, icono de pin de la barra superior → mapa, engranaje → Configuración, y el flujo de acceso iniciar sesión ↔ crear cuenta ↔ recuperar contraseña.
- Las pantallas 15, 16 y 17 van **sin barra inferior ni FAB**. Las 5 pestañas de la barra inferior no cambian nunca: el mapa, la ficha de la sala, reservar, valorar, las categorías, los formularios, el acceso y la configuración se alcanzan por navegación, no por pestaña.
- El FAB no aparece en los formularios, en reservar, en valorar, en Categorías, en Rankings ni en Configuración.

### Tres avisos sobre el enunciado

Ponlos como texto visible en el prototipo, dentro de los avisos de borde discontinuo:

1. **Las fotos van a Firebase Storage, no a Firestore.** El enunciado dice «las imágenes se han de almacenar al Firestore», pero Firestore tiene un límite de 1 MiB por documento y una foto de móvil no cabe. Lo correcto es subir el binario a Firebase Storage y guardar en Firestore solo la URL de descarga.
2. **Las puntuaciones de los rankings son sesiones entrenadas**, no puntos de un juego. El RF26 pedía un juego de aprendizaje con cuenta atrás y audio; aquí no hay juego, y por eso ese requisito queda sin cubrir. Los rankings del día, del mes y del año cuentan las horas entrenadas en cada periodo.
3. **La app no cobra.** Se reserva la hora y el precio se muestra para que sepas lo que vas a pagar, pero el pago se hace en el club. No hay pasarela, ni tarjetas, ni facturas: el enunciado no lo pide y añadirlo cambiaría el proyecto entero.

---

## PROMPTS DE REFINAMIENTO

Úsalos de uno en uno, después del principal:

- `Diseña la hoja de filtros completa: chips de categoría, dos campos de distancia mínima y máxima, chips de rango rápido, chips de estrellas, un interruptor de «solo las que tengan horas libres hoy» y los botones Restablecer y Aplicar.`
- `Añade a la pantalla de reservar una vista semanal: siete columnas de días y las horas en filas, con la misma cuadrícula de estados, para ver toda la semana de golpe.`
- `Crea el estado de carga de cada pantalla con placeholders esqueleto, y en concreto el de la rejilla de franjas horarias.`
- `Añade una pantalla de detalle de reserva con el código de la reserva, un QR para enseñar en recepción y el botón de anular.`
- `Añade reservas de más de una hora: que se puedan seleccionar dos o tres franjas seguidas y que el total del resumen se actualice.`
- `Diseña una pantalla de club que agrupe todas sus salas, con su dirección, su horario y su propia nota media.`
- `Añade al mapa el filtro por precio máximo con un deslizador, y que los pines que se salgan del rango se atenúen.`
- `Crea el estado de error de los campos de acceso: borde rojo, icono de aviso y mensaje debajo.`
- `Añade una pantalla de salas guardadas, accesible desde el perfil.`
- `Crea las variantes de modo claro de todos los componentes, manteniendo el cian #06B6D4 como primario.`
- `Convierte los colores en variables de Figma agrupadas en color/fondo, color/texto, color/marca y color/peligro.`
- `Añade el juego de aprendizaje que pide el RF26: una pantalla de puzle con cuenta atrás de 20 segundos, control de sonido, pantalla de resultado con la puntuación y su propio ranking del día, separado del de sesiones entrenadas.`
