# Prompt para Figma Make / First Draft

> Pega el bloque de abajo tal cual. Después usa los prompts de refinamiento
> (al final del archivo) para ajustar pantalla por pantalla.
> El prototipo navegable de referencia está en `prototipo.html`, en esta misma carpeta.

---

## PROMPT PRINCIPAL

Diseña el prototipo de una **app móvil Android** llamada **Tirada**, para reservar mesas en ludotecas, tiendas de juegos y asociaciones de rol y de juegos de mesa. Marco de 393 × 852 px (Pixel). Tema oscuro. Español de España.

### Concepto

Las ludotecas, las tiendas con zona de juego y las asociaciones tienen mesas, pero casi ninguna dice si están libres. Para jugar el sábado hay que escribir por Instagram, esperar respuesta o presentarse y encontrar el local lleno por un torneo. Y a una partida de rol le hacen falta de 3 a 6 personas: muchas campañas se caen porque no se completa la mesa. Tirada dice **qué mesa está libre, para cuántos jugadores, en qué turno y a qué precio**, deja reservarla y, si faltan jugadores, **abrir las plazas libres** para que se apunte gente.

Tres decisiones que mandan sobre todo el diseño:

- **El turno es la unidad de tiempo.** Una partida no dura una hora. Hay tres turnos al día: **mañana (10:00–14:00), tarde (16:00–20:00) y noche (20:00–00:00)**, y cada mesa abre en los que quiera.
- **Las plazas son información principal.** Cada mesa tiene un mínimo y un máximo de jugadores, y el primer filtro de Explorar es «¿cuántos sois?».
- **Reservar y buscar jugadores son la misma acción.** Al reservar hay un interruptor «Abrir plazas libres». En Inicio aparecen las «Partidas que buscan jugadores».

Hay **dos roles**: usuario y administrador. El administrador, además de lo que puede hacer cualquiera, gestiona las categorías, elimina valoraciones y censura comentarios. Sus acciones son las únicas en rojo.

La app está en **tres idiomas** (catalán, castellano e inglés). El idioma solo cambia los textos de la interfaz: los nombres de las mesas, los locales, las categorías y las valoraciones se quedan como se escribieron.

### Sistema de color (créalos como variables de Figma)

- Fondo: `#09080F`
- Superficie: `#13111C` · Superficie elevada: `#1A1726` · Superficie 3: `#231F31`
- Borde: `#332D44` · Borde suave: `#25213A`
- Texto: `#F3F1FA` · Texto secundario: `#BDB6D2` · Texto atenuado: `#8A83A0`
- **Violeta primario: `#8B5CF6`** · Violeta brillante: `#B197FF` · Violeta profundo: `#3B1F7A` · Tinte violeta: `#8B5CF6` al 14 % y al 28 %
- Dorado `#FFC247`: **solo** para las estrellas
- Blanco `#FFFFFF`: **solo** para el punto de «tu ubicación» en el mapa
- Rojo `#E5484D`: **solo** para eliminar, censurar, anular y salir, para la franja de administrador y para los errores
- Ámbar `#FFD689` al 12 %: **solo** para la franja de «Sin conexión»

Violeta y negro son los protagonistas. No hay ningún otro color decorativo.

Crea además un **modo de alto contraste**: fondo `#000`, texto `#FFF`, texto secundario `#F0ECFF`, atenuado `#D2CBE8`, bordes `#8C84A8`. Todos los pares texto/fondo cumplen **WCAG AA** (4,5:1) en el modo normal y **AAA** (7:1) en el de alto contraste.

### Tipografía y forma

- Una sola familia sans-serif (Inter o similar). Títulos de pantalla 17,5 px peso 680; títulos de ficha 23 px peso 720; cuerpo 13,5 px; metadatos 11-12 px. Cifras con **dígitos tabulares**.
- Variante **«Letra para dislexia»**: Atkinson Hyperlegible (o Verdana), con un 2,5 % de espacio entre letras e interlineado de 1,8.
- Tres escalas de texto: **Normal (100 %), Grande (115 %) y Muy grande (130 %)**. Todo escala en proporción, los botones también.
- Radios: tarjetas 16 px, botones y campos 14 px, turnos 14 px, FAB 19 px, chips y avatares circulares.
- Margen lateral de 18 px. **Zonas táctiles de 48 × 48 dp como mínimo** en todos los elementos pulsables.

### Componentes (reutilizables, con variantes)

1. **Barra de estado** Android de 30 px.
2. **Franja de rol**: 22 px, fondo rojo al 13 %, «Estás viendo la app como administrador». Solo con el rol de administrador.
3. **Franja «Sin conexión»**: 22 px, fondo ámbar al 12 %, icono de wifi tachado, «Sin conexión · no se guardará nada».
4. **Navegación inferior (Bottom Navigation)** con 5 pestañas: **Inicio, Explorar, Reservas, Jugar, Perfil**. La activa lleva el icono sobre una píldora de tinte violeta.
5. **FAB** de 58 px, degradado violeta brillante → violeta profundo, icono «+». Publica una mesa nueva.
6. **Fila de mesa** (RF11): miniatura de 58 px, **título**, estrellas + nota, «local · distancia» y, a la derecha, las plazas («3–6») y un **botón explícito «Ver ›»** en píldora de tinte violeta. El botón «Ver» es el que pide el enunciado para ampliar la información.
7. **Tarjeta de mesa horizontal** (184 px): foto con la insignia de disponibilidad encima, título, turno libre en violeta, local, «distancia · precio».
8. **Insignia de disponibilidad**: «Noche · libre» (violeta con punto que late), «2 turnos libres hoy» (tinte) y «Hoy ya no queda ningún turno libre» (gris). Versión translúcida para ir sobre fotos.
9. **Botón de turno**: fila de ancho completo con un icono (sol, puesta de sol, luna), nombre del turno, horario y estado a la derecha. Variantes **libre**, **elegido** (borde violeta y tinte), **ocupado** (borde discontinuo y gris), **tu reserva** (relleno violeta), **ya ha pasado** (35 % de opacidad) y **no abre**.
10. **Chip de día** de 52 px: día de la semana, número y «2 libres» o «completo».
11. **Contador de jugadores**: botones − y + de 44 px y el número grande en medio, con «Esta mesa admite de 2 a 8» debajo. El − y el + se desactivan en los límites.
12. **Interruptor** con título y subtítulo.
13. **Etiqueta de precio**: cifra en violeta brillante y «/persona» o «/mesa» detrás. «Gratis» si es 0.
14. **Valoración en estrellas** con relleno parcial (4,7) en 11, 13 y 34 px.
15. **Tarjeta de valoración**: avatar, nombre, «hace 3 días», etiqueta **«Ha jugado aquí»** cuando corresponde, estrellas y texto. Variantes **normal**, **propia** (Editar) y **censurada** («Comentario eliminado por moderación» en cursiva con una línea roja a la izquierda; las estrellas se quedan).
16. **Desglose de valoración**: nota grande y cinco barras de 5 a 1.
17. **Fila de partida abierta**: hora y día a la izquierda, juego en negrita, mesa y local, y en violeta «3 plazas libres · Para novatos · Yasmina Haddad».
18. **Plazas de la partida**: avatares de los apuntados y círculos discontinuos con «+» por cada plaza libre.
19. **Pin del mapa** con píldora «3–6 · 4 €» y variante atenuada. **Tu ubicación**: punto blanco con halo.
20. **Campo de texto** con variantes en reposo, con foco, **con error** (borde rojo y mensaje debajo con `role=alert`), contraseña con ojo y área de texto con contador.
21. **Botón primario** (degradado violeta), secundario, contorno, **destructivo**, desactivado y **cargando** (spinner + «Guardando…»).
22. **Esqueleto de carga** para filas de lista (RN06).
23. **Aviso de error** (RN08): caja roja translúcida con el mensaje y botón «Reintentar».
24. **Toast** de confirmación (check) y de error (icono de exclamación en rojo).
25. **Hoja inferior** de filtros, orden, acciones, confirmación y confirmación destructiva.
26. **Aviso informativo** de borde discontinuo y **estado vacío** (círculo de 64 px, título, texto y botón).
27. **Anillo de cuenta atrás** de 64 px para el juego: el arco se vacía en 20 s y se vuelve rojo en los últimos 5.
28. **Opción del quiz**: botón de ancho completo con la letra (A–D) en un cuadrado. Variantes **acierto** (borde verde) y **fallo** (borde rojo).
29. **Selector de tamaño de pantalla** (solo de la maqueta): Pequeño 360 × 740, Medio 393 × 852, Grande 412 × 915.

### Pantallas (crea las 20, en este orden)

**1 · Inicio**: «Hola, Aleix» y «Gràcia, Barcelona». Buscador. Tres estadísticas (Partidas jugadas, Mesas publicadas, Récord en el quiz). Tarjeta **«Tu próxima partida»** en degradado violeta, con su estado vacío. Carrusel **«Libres hoy»**. Lista **«Partidas que buscan jugadores»**. Chips de categorías. **«Cerca de ti»** con 4 filas de mesa. Tarjeta **«¿Qué mesa es?»** con botón «Jugar». Aviso sobre Firebase Storage.

**2 · Explorar** (RF11–RF18): buscador con el aviso de los comodines `*` y `?` (busca en el título y en el local). Chips **«Sois 2 · 3 · 4 · 5 · 6 · 8»**. Recuento y chip de orden. Chips de los filtros activos con ×. Lista de filas de mesa con el botón «Ver». **Hoja de filtros**: categoría, **distancia mínima y máxima en km** (con el error «La distancia mínima no puede ser mayor que la máxima») y rangos rápidos, **estrellas** («4 ★ o más»), interruptor «Solo con turnos libres hoy». **Hoja de orden**: más cerca (por defecto), más lejos, mejor valoradas, peor valoradas, creadas más recientemente, más baratas. Estado de carga con esqueletos y estado vacío.

**3 · Mapa y radio**: mapa oscuro, pines con plazas y precio, tu punto blanco, círculo de radio discontinuo, píldora que cicla 1 / 5 / 20 km / todas, y panel inferior con el carrusel.

**4 · Ficha de la mesa** (RF19, RF21, RF23–RF25): foto a sangre, categoría y disponibilidad, título, «local · a 267 m de ti». Precio y nota. Botón **«Reservar esta mesa»**. Cuadrícula de datos: **plazas, turnos, publicada por (autor) y fecha de creación**. Descripción. Equipamiento (pantalla de máster, tapete con cuadrícula, luz regulable, enchufes, se puede comer, insonorizada), presente o ausente. **Turnos de hoy**. Partidas abiertas en esta mesa. **Mini mapa con marcador** y distancia, y «Abrir en Google Maps» con las coordenadas. Desglose de valoración, botón «Valorar la mesa» y lista **de la más reciente a la más antigua**. Con el rol de administrador, en cada valoración ajena: **«Censurar el comentario»** y **«Eliminar la valoración»**. Para el autor o el administrador: menú con «Editar la mesa» y «Eliminar la mesa», con confirmación.

**5 · Reservar**: tarjeta de la mesa. **1 · Elige el día** (14 chips). **2 · Elige el turno** (tres botones de turno y leyenda). **3 · ¿Cuántos sois?** (contador). Tarjeta con el interruptor **«Abrir plazas libres»**: al activarlo aparecen «¿A qué vais a jugar?» y el nivel (Para novatos / Para todos / Con experiencia); si ya llenáis la mesa, el interruptor se desactiva y explica por qué. Resumen con el **total** (precio × jugadores, o precio por mesa). Botón desactivado con el texto «Elige un turno para seguir» hasta que haya turno. Hoja de confirmación y hoja de anular.

**6 · Mis reservas**: segmentos Próximas / Pasadas con número. Filas con «Organizas tú» o «Te has apuntado». En las próximas, «Anular la reserva» o «Salir de la partida»; en las pasadas, «Valorar» o «Ya valorada + Editar». Dos estados vacíos.

**7 · Partida abierta**: tarjeta con el nivel, el juego, día y turno, mesa y local. «Jugadores · 4 de 6», el organizador y las plazas. Botón **«Apuntarme»**, **«Salir de la partida»** (si ya estás), «La partida está completa» (desactivado) o «Anular la reserva» (si es tuya). Aviso de que se paga en el local.

**8 · Valorar** (RF20): cualquier usuario puede valorar cualquier mesa de 1 a 5, con comentario opcional (0/600). Si has jugado allí, aviso de que saldrá la etiqueta «Ha jugado aquí». Botón desactivado con «Elige de 1 a 5 estrellas» hasta que haya estrellas. Variante de edición con «Borrar mi valoración».

**9 · Crear / editar mesa** (RF10, RF22, RN12): foto obligatoria, **título**, local, **descripción corta** (10–160 caracteres), **categoría**, mínimo y máximo de jugadores, precio y «se cobra por persona / por mesa», turnos, equipamiento y **posición GPS automática o manual**. En la parte de abajo, **autor y fecha de creación** que no se pueden cambiar. Variante con **todos los errores** a la vez y el toast «Revisa 7 campos marcados en rojo». Errores: «La latitud va de −90 a 90», «El máximo no puede ser menor que el mínimo», «Un precio de 0 a 500 €», «No se ha podido leer el GPS. Revisa el permiso de ubicación o escribe la posición a mano».

**10 · Categorías** (RF05, RF06, RF09): buscador con `*` y `?` y **resultados ordenados por nombre**. Filas con imagen, nombre, nº de mesas y botón «Ver»; para el administrador, botón «+» arriba y menú de tres puntos en cada fila. Aviso para el usuario normal. Hoja «No se puede eliminar: «Taula de rol» tiene 3 mesas».

**11 · Ficha de categoría** (RF07, RF12): imagen, nombre, descripción completa y **lista de sus mesas**, con «Filtrar en Explorar».

**12 · Crear / editar categoría** (RF04, RF08): **imagen, nombre y descripción**, los tres obligatorios, con sus errores («Ya existe una categoría con ese nombre»). Solo administrador.

**13 · Jugar: «¿Qué mesa es?»** (RF26): tres estados. **Inicio**: reglas, botón «Empezar la partida», top 3 de hoy y aviso de que el sonido es opcional. **Partida**: anillo de 20 s, puntos, botón de sonido y de abandonar, foto de una mesa, tres pistas (local, categoría, plazas) y **cuatro opciones**, de las que solo se elige una. **Resultado**: la puntuación grande, «7 aciertos de 9 respuestas», la fecha y hora en que se ha guardado y el **top 10 del día**; variante con el error «No hay conexión. Tu puntuación no se ha guardado todavía» y el botón «Reintentar».

**14 · Rankings** (RF27–RF29): segmentos Día / Mes / Año, podio de tres y lista de 10. **Una sola entrada por persona** (su mejor partida), ordenadas por puntos y, si empatan, por nombre. La fila propia resaltada. Estado vacío.

**15 · Mi perfil**: avatar, nombre, correo y juegos favoritos. «Editar perfil». Estadísticas. «Mis mesas». Filas de Configuración, Categorías y Rankings, y botón rojo «Cerrar sesión».

**16 · Editar perfil** (RF30): foto, nombre, correo, juegos favoritos, «Sobre ti» y «Cambiar la contraseña · Te enviamos un enlace al correo». Variantes de error.

**17 · Iniciar sesión** (RF01): sin barra inferior. Logotipo «Tirada» (la «i» en violeta brillante) y el lema. Correo, contraseña con ojo, «¿Has olvidado la contraseña?», «Iniciar sesión», «o», «Crear una cuenta». Variante con el error **«Correo o contraseña incorrectos»**.

**18 · Crear cuenta** (RF02): nombre, correo, contraseña (8 caracteres como mínimo, con letras y números), repetir la contraseña con el error «Las contraseñas no coinciden», casilla de términos. Botón desactivado hasta que todo sea válido.

**19 · Recuperar contraseña** (RF03): formulario y confirmación «Enlace enviado». El mensaje no dice si el correo existe.

**20 · Configuración**: **Idioma** (Català, Castellano, English). **Accesibilidad**: tamaño de la letra (Normal / Grande / Muy grande), alto contraste, letra para dislexia, botones más grandes y reducir animaciones. **Rol** (solo de la maqueta). **Simulación «Sin conexión»** (solo de la maqueta). Enlace a Categorías.

### Roles

Crea las variantes de administrador de las pantallas 4, 10, 11 y 15. Solo con ese rol aparecen la franja roja, el «+» y el menú de Categorías, los botones de censurar y eliminar valoraciones y el menú de más acciones en cualquier mesa. Quien publicó una mesa, aunque no sea administrador, puede editarla y eliminarla, pero no puede cambiar el autor, la fecha de creación ni las valoraciones.

### Accesibilidad (RN05)

- Cada icono sin texto lleva su etiqueta (`contentDescription`) y aparece en el panel de anotaciones.
- Nada depende solo del color: los turnos ocupados también tienen borde discontinuo y texto; los errores, también icono y mensaje.
- Orden de foco lógico de arriba abajo y anillo de foco visible (2,5 px violeta brillante).
- El juego se puede jugar sin sonido, y con «Reducir animaciones» no hay transiciones.

### Idiomas

Crea los tres idiomas como modos de una colección de variables de cadena llamada `idioma`.

- **Sí cambian:** toda la interfaz, los nombres de los turnos (Mañana / Matí / Morning), los niveles, el equipamiento, días, meses, tiempos relativos y el separador decimal (4,7 en catalán y castellano; 4.7 en inglés).
- **No cambian:** nombres de mesa, local y categoría, descripciones, valoraciones y nombres de usuario.
- Las horas, siempre en formato de 24 horas.

### Reglas

- Auto layout en todo y capas con nombres descriptivos. Diseña también las pantallas 1, 4 y 5 a **360 × 740** y **412 × 915** para comprobar que el contenido se adapta (RN03).
- Las fotos son marcadores de posición con degradado oscuro violeta, azul o verde apagado, con la etiqueta «Foto».
- **Datos de ejemplo inventados.** Locales: La Guarida del Drac, Ludoteca Dau Gràcia, Associació Rol i Pa, Tenda Goblin Poblenou, Cafè Meeple Sants, Ludoteca Clot, Casal de Joves Horta, Fortalesa Wargames, El Racó dels Daus. Mesas: Taula del Drac, Taula gran 1, Sala del Màster, Mesa Wargame 180×120, Zona de torneig, Taula de la Cripta, Racó dels Meeples, Taula llarga, Sala insonoritzada, Mesa Skirmish, Taula Commander, Taula de campanya. Categorías: Taula de rol, Jocs de taula, Wargame, Cartes i tornejos, Sala privada y **Miniatures i pintura (sin mesas)**. Usuarios: Aleix, Núria Bosch, Iván Peña, Yasmina Haddad, Said Amrani, Txell Romeu, Marc Vidal, Laia Puig, Pau Serra, Irene Gil, Jordi Mas, Sofía Ruiz. Precios de 0 a 20 €.
- Datos coherentes entre pantallas: misma mesa, mismo precio, distancia y estado de turnos en todas partes.
- Conecta el prototipo: las 5 pestañas, fila o tarjeta → ficha, «Reservar esta mesa» → pantalla 5 → confirmación → Mis reservas, fila de partida → partida abierta, reserva pasada → valorar, FAB → crear mesa, chip de categoría → ficha de categoría, Jugar → partida → resultado → rankings, engranaje → Configuración, y el flujo de acceso.
- Las pantallas 17, 18 y 19 van sin barra inferior ni FAB. El FAB solo aparece en Inicio, Explorar, ficha de mesa, ficha de categoría y perfil.

### Tres avisos sobre el enunciado

Ponlos como texto visible en avisos de borde discontinuo:

1. **Las fotos van a Firebase Storage, no a Firestore.** Firestore tiene un límite de 1 MiB por documento. Se sube el binario a Storage y en Firestore se guarda la URL.
2. **El RF29 tiene una errata**: dice «las 10 mejores del mes», pero su título es «por año». Se ha hecho por año.
3. **Jetpack Compose obliga a usar Kotlin.** El JavaDoc del RN13 se escribe en formato KDoc, que es el mismo, y se genera con Dokka.

---

## PROMPTS DE REFINAMIENTO

- `Añade a Reservar la opción de repetir la reserva cada semana a la misma hora durante 4, 8 o 12 semanas, para campañas de rol.`
- `Diseña una pantalla de local que agrupe todas sus mesas, su ludoteca de juegos, su horario y su nota media.`
- `Añade al perfil una lista de partidas abiertas en las que el usuario busca grupo, con su sistema favorito y nivel.`
- `Crea el estado de carga de cada pantalla con esqueletos, en concreto el de la lista de turnos.`
- `Añade al quiz un segundo modo, «¿A qué juego pertenece?», con la caja de un juego y cuatro títulos.`
- `Diseña las notificaciones push: alguien se ha apuntado a tu partida, te queda 1 hora para tu turno, han anulado una partida a la que te apuntaste.`
- `Crea las variantes de modo claro de todos los componentes, manteniendo el violeta #8B5CF6 como primario.`
