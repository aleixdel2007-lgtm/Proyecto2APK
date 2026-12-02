# Prompt para Figma Make / First Draft

> Pega el bloque de abajo tal cual. Después usa los prompts de refinamiento
> (al final del archivo) para ajustar pantalla por pantalla.

---

## PROMPT PRINCIPAL

Diseña el prototipo de una **app móvil Android** llamada **Rastre**, de geocaching. Marco de 393 × 852 px (Pixel). Tema oscuro. Español de España.

### Concepto

El geocaching es una gincana al aire libre. Alguien esconde un recipiente con una **libreta de papel** dentro y lo publica en la app con sus **coordenadas GPS** y una **pista**. Los demás lo ven en el mapa, van hasta allí y lo buscan a mano —el GPS solo deja a 5-10 metros, así que la pista es imprescindible—, y cuando lo encuentran **firman el papel** y registran el hallazgo en la app. La firma en papel es la prueba real; el registro digital es lo que ven los demás.

Dos decisiones que mandan sobre todo el diseño:

- **Registrar un hallazgo y valorar son el mismo gesto.** Un solo botón, «He encontrado este escondite», que pide estrellas de 1 a 5 (obligatorio) y un comentario (opcional). No hay dos acciones separadas.
- **La distancia es la información principal**, no un dato secundario. Aparece en cada tarjeta, en cada fila de lista y en la ficha. El orden por cercanía es el orden por defecto de toda la app.

Hay **dos roles**: usuario y administrador. El administrador, además de lo que puede hacer cualquiera, gestiona las categorías, elimina valoraciones y censura comentarios. Sus acciones son las únicas en rojo.

La app está en **tres idiomas** (catalán, castellano e inglés), elegibles en Configuración. El idioma cambia solo los textos propios de la app; los nombres de los escondites, las pistas y los registros se quedan como se escribieron.

### Sistema de color (úsalos exactamente, créalos como variables de Figma)

- Fondo: `#06090A`
- Superficie: `#101614` · Superficie elevada: `#18211D` · Superficie 3: `#212C26`
- Borde: `#2A362F` · Borde suave: `#1E2822`
- Texto: `#F2F7F3` · Texto secundario: `#AFC0B4` · Texto atenuado: `#78887E`
- **Verde primario: `#16A34A`** · Verde brillante: `#2EE06A` · Verde profundo: `#0A5C2B` · Verde tinte: `#16A34A` al 14 % de opacidad
- Dorado `#FFC247` — **solo** para las estrellas
- Azul `#4C8DFF` — **solo** para el punto de «tu ubicación» en el mapa
- Rojo `#E5484D` — **solo** para eliminar y censurar, y para la franja de administrador

Verde y negro son los protagonistas. Ningún otro color decorativo. Si una pantalla no tiene nada que borrar, no aparece ni un píxel de rojo.

### Tipografía y forma

- Una sola familia sans-serif (Inter o similar). Títulos de pantalla 17,5 px peso 680; títulos de ficha 23 px peso 720; ambos con tracking ligeramente negativo. Cuerpo 13,5 px. Metadatos 11-12 px. Cifras grandes (nota media, puntos) con tracking −0,03 em y cifras tabulares.
- Radios: tarjetas 16 px, botones y campos 14 px, FAB 19 px, chips y avatares circulares, marco del móvil 38 px.
- Margen lateral de 18 px en todas las pantallas.

### Componentes (créalos como componentes reutilizables con variantes)

1. **Barra de estado** Android de 30 px: hora 21:45, cobertura, wifi, batería.
2. **Franja de rol**: tira de 22 px bajo la barra de estado, fondo rojo al 13 %, punto rojo y el texto «Estás viendo la app como administrador» en mayúsculas de 10,5 px. Solo visible con el rol de administrador.
3. **Navegación inferior** de 5 pestañas: Inicio, Explorar, Mapa, Rankings, Perfil. La activa lleva el icono sobre una píldora de verde tinte y la etiqueta en blanco.
4. **FAB** cuadrado redondeado de 58 px, esquina inferior derecha, degradado verde brillante → verde profundo, icono «+». Crea un escondite nuevo.
5. **Valoración en estrellas**: 5 estrellas doradas con **relleno parcial por degradado** (debe poder mostrar 4,3 estrellas). Variantes de 11, 13 y 36 px.
6. **Tarjeta de escondite horizontal** (172 px de ancho): foto arriba de 98 px, título a dos líneas, estrellas + nota, y debajo «categoría · distancia». Variante con insignia verde «Encontrado» sobre la foto.
7. **Fila de lista de escondite**: miniatura cuadrada de 66 px, título, estrellas + nota + nº de valoraciones, línea de «categoría · dificultad · tamaño», **distancia en verde a la derecha** y chevron. Variante con número de posición a la izquierda.
8. **Chip de filtro**: borde sutil en reposo, relleno verde pleno cuando está activo. Variante «activo con ×» para poder quitar el filtro desde la propia lista.
9. **Tarjeta de registro**: avatar circular con iniciales, nombre, antigüedad («hace 2 días»), insignia «Libreta firmada», estrellas a la derecha, texto del comentario y acciones. Crea tres variantes: **normal**, **propia** (acciones Editar y Borrar mi registro) y **censurada** (el comentario sustituido por «Comentario eliminado por moderación» en cursiva atenuada, con una línea roja de 2 px a la izquierda, y las estrellas intactas).
10. **Botón primario**: ancho completo, degradado verde, sombra verde difusa. Variantes secundario (gris), contorno, **destructivo** (fondo rojo al 13 %, borde y texto rojos) y desactivado (gris, sin sombra).
11. **Campo de texto**: etiqueta encima de 12 px, caja de superficie con borde suave y radio 14 px. Variantes en reposo, **con foco** (borde verde y halo de verde tinte al 14 %), **de contraseña** (botón de ojo a la derecha), **con error** (borde rojo y mensaje debajo) y **área de texto** con contador «0/500» alineado a la derecha.
12. **Casilla de verificación**: cuadrado de 19 px, radio 6 px, borde sutil en reposo y relleno verde pleno con check blanco al marcarla.
13. **Fila de opción con radio**: nombre a la izquierda y subtítulo atenuado debajo, círculo de 21 px a la derecha; al estar activa, borde verde con punto verde centrado. Varias filas apiladas dentro de una tarjeta, separadas por una línea de 1 px.
14. **Hoja inferior**: panel que sube desde abajo con asa de 38 × 4 px, radio superior de 24 px y fondo oscurecido detrás. Variantes de **acciones** (lista de filas con icono, título y subtítulo, las destructivas en rojo, y filas desactivadas al 42 % de opacidad), de **filtros**, de **orden** y de **confirmación** (título, explicación y dos botones).
15. **Segmentos**: tres botones dentro de una cápsula de 12 px de radio; el activo con relleno verde pleno. Para Día / Mes / Año.
16. **Desglose de valoración**: nota grande a la izquierda con sus estrellas y el nº de valoraciones; a la derecha, cinco barras de 5 a 1 estrellas con relleno en degradado verde y, al final de cada una, el porcentaje y el número de votos.
17. **Pin del mapa**: lágrima verde de 26 × 34 px con borde verde brillante y una píldora blanca encima que muestra la nota. Variante atenuada al 50 % para los ya encontrados.
18. **Tu ubicación**: punto azul de 14 px con borde blanco y halo azul translúcido de 44 px.
19. **Aviso informativo**: caja de borde discontinuo con icono verde a la izquierda, 11,8 px de texto. Para las explicaciones dentro de la app.
20. **Estado vacío**: círculo de 64 px en verde tinte con icono, título de 15 px y párrafo atenuado centrado.

### Pantallas (crea las 16, en este orden)

**1 · Inicio** — Saludo «Buenas noches, Aleix» con la ubicación debajo («Gràcia, Barcelona») y un pin verde. Buscador en forma de píldora. Tres tarjetas de estadística en fila (Hallazgos, Escondidos, Este mes). Fila de chips con los tipos de escondite y un enlace «Ver todo» a la pantalla 7. Sección «Cerca de ti» con carrusel horizontal de tarjetas y enlace «Ver mapa». Tarjeta de degradado verde «Quién encuentra más» con un botón a los rankings. Sección «Últimos publicados» como lista vertical de 4 filas. Al pie, un aviso sobre dónde se guardan las fotos.

**2 · Explorar y filtrar** — Título «Explorar» y botón de filtros en la barra superior. Buscador con botón de borrar. Aviso de que admite los comodines `*` y `?`. Fila con el recuento («11 escondites») y un chip de orden que abre la hoja de orden. Debajo, los chips de los filtros activos, cada uno con una × para quitarlo, y un chip «Quitar filtros». Lista de filas de escondite. Crea también el **estado vacío**: «Ningún escondite coincide».

**3 · Mapa y radio** — Mapa oscuro a pantalla completa con manzanas, calles, dos parques en verde muy apagado y una lámina de agua. Pines verdes con su píldora de nota. Tu ubicación como punto azul con halo, y alrededor un **círculo de radio con borde discontinuo verde** y relleno verde al 7 %. Arriba a la derecha, tres botones circulares translúcidos (capas, filtro, centrar). Panel inferior deslizable con asa, título «3 escondites · 500 m» y carrusel de tarjetas.

**4 · Ficha del escondite** — Cabecera de foto a sangre de 252 px con degradado oscuro encima; botones circulares translúcidos de atrás, guardar, compartir y, solo para el autor o el administrador, uno de más acciones. Sobre la foto, insignias (categoría / tamaño / «Encontrado»), el título en 23 px y debajo «autor · a 254 m de ti». Botón primario «He encontrado este escondite» (o «Editar mi registro» si ya lo has registrado). Tarjeta de desglose de valoración. Cuadrícula de cuatro datos (dificultad, terreno, autor, fecha de creación). Descripción. **Tarjeta de pista con la pista tapada** y un botón «Mostrar la pista»; en reposo muestra «Te la tapamos para que no se te escape sin querer». Sección «Dónde está» con un mini mapa de 142 px donde se ven el pin y tu punto azul unidos por una línea discontinua, y una píldora con la distancia; debajo, una fila pulsable «Abrir en Google Maps» con las coordenadas. Sección «Registros de la comunidad» con tres tarjetas de registro, **ordenadas de más reciente a más antigua**, una de ellas con el comentario censurado. Crea también el estado vacío «Todavía nadie lo ha encontrado».

**5 · Registrar hallazgo** — Barra superior con «X» y título «Tu registro». Tarjeta compacta del escondite con un botón para cambiarlo. Pregunta centrada «¿Qué tal el escondite?» y 5 estrellas grandes de 36 px seleccionables, con la etiqueta debajo (Muy malo / Malo / Normal / Bueno / Excelente) y «Pulsa una estrella» mientras no haya ninguna. Casilla **«He firmado la libreta»**, marcada por defecto, con la aclaración de que la firma en papel es la prueba real. Área de texto opcional con contador 0/500. Bloque de fotos con recuadro de borde discontinuo «Añadir». Botón primario «Publicar registro», **desactivado hasta que haya estrellas**; crea también la variante activada.

**6 · Crear / editar escondite** — Barra superior con flecha atrás y título «Nuevo escondite». Recuadro de añadir foto con la advertencia «Una foto de la zona, nunca del escondite abierto» y el aviso de que la foto se sube a Firebase Storage. Campos de título y descripción corta. Fila de chips para elegir la categoría. Campo de pista con icono de bombilla. Bloque **«Posición GPS»** con dos filas de opción: **Automática** («la lee del GPS del móvil, ahora mismo») y **Manual** («escribes latitud y longitud a mano»). Crea los **dos estados**: con Automática, un botón «Leer el GPS ahora» y, una vez leído, una tarjeta con las coordenadas y «precisión ±5 m»; con Manual, dos campos de latitud y longitud, y la variante con error «La latitud va de −90 a 90». Chips de tamaño (Nano, Micro, Pequeño, Normal) y dos campos numéricos de dificultad y terreno. En la variante de **edición**, una cuadrícula con el autor y la fecha de creación en gris y el aviso «El autor y la fecha de creación no se pueden cambiar».

**7 · Categorías** — Barra superior con flecha atrás, título «Categorías», subtítulo con el recuento y, **solo para el administrador**, un botón «+». Buscador con el aviso de que admite `*` y `?` y que los resultados salen ordenados por nombre. Lista de filas con la imagen de la categoría, el nombre y «4 escondites». Crea dos variantes de la pantalla: la del administrador y la del usuario normal, esta con un aviso de que solo el administrador puede crear, modificar y eliminar categorías. Crea también el estado vacío «Ninguna categoría coincide».

**8 · Ficha de categoría** — Cabecera de imagen a sangre de 208 px con el nombre y una insignia con el nº de escondites; para el administrador, el botón de más acciones. Debajo, la descripción completa y la lista de los escondites de esa categoría, ordenados por cercanía. Diseña además la **hoja de acciones del administrador** con dos filas: «Editar categoría» y «Eliminar categoría»; esta última **desactivada** cuando la categoría tiene escondites, con el subtítulo «Tradicional tiene 4 escondites. Muévelos o elimínalos antes».

**9 · Crear / editar categoría** — Barra superior con flecha atrás. Vista previa de la imagen de 132 px y, debajo, una cuadrícula de cuatro miniaturas para elegirla, la seleccionada con borde verde. Campos de nombre y descripción, los dos obligatorios. Botón primario desactivado hasta que ambos estén rellenos.

**10 · Rankings** — Barra superior con título «Rankings» y subtítulo «Mejores de hoy». Segmentos Día / Mes / Año. Aviso de que los puntos de un usuario son los escondites que ha encontrado en el periodo, con una sola entrada por autor y empates resueltos por nombre. **Podio de tres**: el primero más alto y con borde verde, medallas circulares numeradas (dorada, plateada, bronce) solapando la tarjeta, avatar con iniciales en el centro, y debajo el nombre y «3 hallazgos». Después, lista de filas de ranking: posición, avatar, nombre, «último, hace 2 h» y el número de hallazgos en verde a la derecha; la fila propia con fondo de verde tinte y la etiqueta «· Tú». Al pie, una tarjeta con «Estás 8º en este ranking». Crea también el estado vacío «Todavía no hay puntuaciones».

**11 · Mi perfil** — Barra superior con título y engranaje que lleva a Configuración. Avatar circular de 62 px con iniciales, nombre, fecha de alta e insignia verde «Nivel 4 · Buen ojo»; con el rol de administrador, una segunda insignia roja «Administrador». Tres tarjetas de estadística (Hallazgos, Escondidos, Media que doy). Tarjeta de progreso con degradado verde: «2 hallazgos para el nivel 5», contador 10/12 y barra de progreso. Botón secundario «Editar perfil». Segmentos **«Mis registros» / «Mis escondites»** con sus dos listas y sus dos estados vacíos. Abajo, separador fino y botón de contorno «Cerrar sesión».

**12 · Editar perfil** — Barra superior con flecha atrás. Avatar grande con un botón «Cambiar» al lado. Campos de nombre («Así te verán los demás en tus registros») y correo («Es el que usas para entrar»), con sus variantes de error. Área de texto «Sobre ti», opcional. Fila pulsable «Cambiar la contraseña · Te enviamos un enlace al correo» que lleva a la pantalla 15. Botón primario «Guardar cambios».

**13 · Iniciar sesión** — Sin barra inferior ni FAB: es previa a entrar. Logotipo «Rastre» centrado y grande (34 px, peso 760, la última «e» en verde brillante) con el lema debajo «Esconde algo, deja una pista y mira quién lo encuentra». Campo de correo y campo de contraseña con botón de ojo. Debajo, alineado a la derecha, el enlace **«¿Has olvidado la contraseña?»** que lleva a la pantalla 15. Botón primario «Iniciar sesión», separador con la palabra «o» entre dos líneas finas, y botón de contorno «Crear cuenta» que lleva a la pantalla 14. Al pie, un aviso atenuado de 11 px: «Maqueta sin autenticación real. Nada se envía a ningún servidor».

**14 · Crear cuenta** — Barra superior con flecha atrás y título. Campos de nombre («Como te verán los demás»), correo, contraseña («Mínimo 8 caracteres») con ojo, y repetir contraseña con un aviso en rojo claro debajo cuando no coinciden. Casilla «Acepto los términos de uso y la política de privacidad». Botón primario **desactivado** hasta que los cuatro campos estén completos, las contraseñas coincidan y la casilla esté marcada; crea también la variante activada.

**15 · Recuperar contraseña** — Barra superior con flecha atrás y título. Titular a la izquierda «¿Has olvidado la contraseña?» y el texto «Escribe tu correo y te enviamos un enlace para crear una nueva». Campo de correo y botón primario «Enviar el enlace». Crea **dos estados**: el formulario y la confirmación, esta con un círculo de 64 px en verde tinte con un icono de sobre, el título «Enlace enviado», el texto «Si aleix@rastre.app tiene una cuenta, recibirás el enlace en unos minutos» y un botón secundario «Volver a iniciar sesión».

**16 · Configuración** — Barra superior con flecha atrás y título. Tres secciones. **«Idioma de la app»**, con una tarjeta de tres filas de opción —**Català**, **Castellano** y **English**, cada una con su nombre en su propio idioma y, debajo en atenuado, el nombre traducido al idioma activo—, con Castellano marcada por defecto y un aviso de que solo cambia los textos de la app. **«Rol (solo de la maqueta)»**, con dos filas de opción, Usuario y Administrador, y el aviso de que en la app final el rol viene de la cuenta. **«Categorías»**, con una fila pulsable que lleva a la pantalla 7.

### Roles

Crea las variantes de administrador de las pantallas 4, 7, 8 y 11. Con el rol de administrador aparecen, y **solo entonces**:

- La franja roja bajo la barra de estado.
- En Categorías, el botón «+» y la hoja de acciones con editar y eliminar.
- En la ficha del escondite, en cada tarjeta de registro ajena, dos botones rojos: **«Censurar el comentario»** (borra el texto y deja las estrellas) y **«Eliminar la valoración»** (borra la nota entera y recalcula la media).
- En el perfil, la insignia roja «Administrador».

El autor de un escondite, aunque no sea administrador, puede editarlo y eliminarlo; no puede cambiar el autor, la fecha de creación ni las valoraciones.

### Idiomas

Crea las tres variantes de idioma de los textos de la interfaz (catalán, castellano, inglés) como modos de una colección de variables de Figma llamada `idioma`, y enlaza cada capa de texto de la app a su variable de cadena.

- **Sí cambian:** filtros y chips, etiquetas de la barra inferior, títulos de pantalla y de sección, botones, avisos, estados vacíos, las marcas de tiempo («hace 2 días» / «fa 2 dies» / «2 days ago»), las etiquetas de las estrellas y el separador decimal de las notas (4,3 en catalán y castellano; 4.3 en inglés).
- **No cambian:** nombres de escondite, nombres y descripciones de categoría, pistas, textos de los registros y nombres de usuario. Son contenido, no interfaz.

### Reglas

- Usa auto layout en todo y nombra las capas de forma descriptiva.
- Las fotos son marcadores de posición: bloques con degradado verde oscuro y terroso, sin fotos de archivo. Etiqueta cada uno discretamente como «Foto».
- Datos de ejemplo **inventados**, con topónimos genéricos de Barcelona: escondites **El forat del pont vell**, **Sota el banc de pedra**, **La bústia del Park Güell**, **Nano al semàfor**, **L'enigma del rellotge**, **El mirador dels Bunkers**; categorías **Tradicional**, **Multi-etapa**, **Misterio**, **Nano**, **EarthCache**, **Nocturna**; usuarios **Aleix**, **Marta Puig**, **Quim Serra**, **Carla Mir**, **Ingrid Solé**. Ninguna coordenada apunta a un escondite real.
- Distancias coherentes entre pantallas: si el nano del semáforo está a 83 m en el inicio, está a 83 m en el mapa y en su ficha.
- Conecta el prototipo: navegación inferior entre las 5 pestañas, tarjeta o fila de escondite → ficha, «He encontrado este escondite» → registrar hallazgo, FAB → crear escondite, pin del mapa → ficha, chip de categoría → ficha de categoría, engranaje → Configuración, y el flujo de acceso iniciar sesión ↔ crear cuenta ↔ recuperar contraseña.
- Las pantallas 13, 14 y 15 van **sin barra inferior ni FAB**. Las 5 pestañas de la barra inferior no cambian nunca: las categorías, los formularios, el acceso y la configuración se alcanzan por navegación, no por pestaña.
- El FAB no aparece en los formularios, en Categorías, en Rankings ni en Configuración.

### Dos avisos sobre el enunciado

Ponlos como texto visible en el prototipo, dentro de los avisos de borde discontinuo:

1. **Las fotos van a Firebase Storage, no a Firestore.** El enunciado dice «las imágenes se han de almacenar al Firestore», pero Firestore tiene un límite de 1 MiB por documento y una foto de móvil no cabe. Lo correcto es subir el binario a Firebase Storage y guardar en Firestore solo la URL de descarga.
2. **Las puntuaciones de los rankings son hallazgos**, no puntos de un juego. El RF26 pedía un juego de aprendizaje con cuenta atrás y audio; aquí no hay juego, y por eso ese requisito queda sin cubrir. Los rankings del día, del mes y del año cuentan los escondites encontrados en cada periodo.

---

## PROMPTS DE REFINAMIENTO

Úsalos de uno en uno, después del principal:

- `Añade a la ficha del escondite un carrusel de fotos con indicador de puntos en lugar de una sola imagen.`
- `Crea el estado de carga de cada pantalla con placeholders esqueleto.`
- `Añade una pantalla de brújula: flecha grande que apunta al escondite, distancia en metros y precisión del GPS, para los últimos cien metros de la búsqueda.`
- `Diseña la hoja de filtros completa: chips de categoría, dos campos de distancia mínima y máxima, chips de rango rápido, chips de estrellas y los botones Restablecer y Aplicar.`
- `Añade al mapa el selector de radio con cuatro opciones (500 m, 1 km, 3 km, todo) y el recuento de escondites en cada una.`
- `Crea el estado de error de los campos de acceso: borde rojo, icono de aviso y mensaje debajo.`
- `Añade una pantalla de escondites guardados, accesible desde el perfil.`
- `Crea las variantes de modo claro de todos los componentes, manteniendo el verde #16A34A como primario.`
- `Añade a Configuración las secciones de notificaciones, unidades de distancia y cuenta, dejando el idioma como primera sección.`
- `Convierte los colores en variables de Figma agrupadas en color/fondo, color/texto, color/marca y color/peligro.`
- `Añade el juego de aprendizaje que pide el RF26: una pantalla de puzle con cuenta atrás de 20 segundos, control de sonido, pantalla de resultado con la puntuación y su propio ranking del día, separado del de hallazgos.`
