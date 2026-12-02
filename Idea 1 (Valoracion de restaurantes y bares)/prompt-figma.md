# Prompt para Figma Make / First Draft

> Pega el bloque de abajo tal cual. Después usa los prompts de refinamiento
> (al final del archivo) para ajustar pantalla por pantalla.

---

## PROMPT PRINCIPAL

Diseña el prototipo de una **app móvil Android** llamada **Reseña**, para valorar restaurantes y bares. Marco de 393 × 852 px (Pixel). Tema oscuro. Español de España.

### Concepto
Los usuarios valoran locales con estrellas, comentario y fotos. **No escriben el nombre del local: lo eligen de un buscador** alimentado por Google Places, así cada local es único y no se duplica. Cada local acumula las valoraciones de todos los usuarios y enlaza a Google Maps.

La app está en **tres idiomas** (catalán, castellano e inglés), elegibles en Configuración. El idioma cambia solo los textos propios de la app; las reseñas y los datos de los locales se quedan como se escribieron.

### Sistema de color (úsalos exactamente, créalos como variables de Figma)
- Fondo: `#08080A`
- Superficie: `#131318` · Superficie elevada: `#1C1C23` · Superficie 3: `#26262F`
- Borde: `#2E2E38` · Borde suave: `#232329`
- Texto: `#F6F6F8` · Texto secundario: `#B4B4C0` · Texto atenuado: `#7E7E8C`
- **Rojo primario: `#E11D2E`** · Rojo brillante: `#FF3B4E` · Rojo profundo: `#8C0E1B` · Rojo tinte: `#E11D2E` al 12% de opacidad
- Dorado `#FFC247` — **solo** para las estrellas
- Azul `#4C8DFF` — **solo** para el punto de "tu ubicación" en el mapa

Rojo y negro son los protagonistas. Ningún otro color decorativo.

### Tipografía y forma
- Una sola familia sans-serif (Inter o similar). Títulos 18–23 px peso 650–720 con tracking ligeramente negativo; cuerpo 13,5 px; metadatos 11–12 px.
- Radios: tarjetas 16 px, botones 14 px, chips y avatares circulares, marco del móvil 38 px.
- Margen lateral de 18 px en todas las pantallas.

### Componentes (créalos como componentes reutilizables con variantes)
1. **Barra de estado** Android: hora 21:45, cobertura, wifi, batería.
2. **Navegación inferior** de 5 pestañas: Inicio, Buscar, Mapa, Rankings, Perfil. El activo lleva el icono sobre una píldora de rojo tinte y la etiqueta en blanco.
3. **FAB** cuadrado redondeado de 58 px, esquina inferior derecha, degradado rojo brillante → rojo profundo, icono «+».
4. **Valoración en estrellas**: 5 estrellas doradas con relleno parcial (debe poder mostrar 4,3 estrellas).
5. **Tarjeta de local horizontal** (172 px de ancho): foto arriba, nombre, estrellas + nota + nº de valoraciones, tipo de cocina y distancia.
6. **Fila de lista de local**: miniatura cuadrada de 66 px, nombre, estrellas, nº de valoraciones, cocina · precio · distancia, chevron a la derecha. Variante con número de ranking a la izquierda.
7. **Chip de filtro**: borde sutil en reposo, relleno rojo pleno cuando está activo.
8. **Tarjeta de reseña**: avatar circular con iniciales, nombre, antigüedad, estrellas a la derecha, texto, miniaturas de fotos, etiquetas en rojo tinte, acciones «Útil» y «Reportar».
9. **Botón primario**: ancho completo, degradado rojo, sombra roja difusa. Variantes secundario (gris) y contorno.
10. **Campo de texto**: etiqueta encima en 12 px, caja de superficie con borde suave y radio 14 px, marcador de posición atenuado. Variantes en reposo, con foco (borde rojo y halo de rojo tinte al 12 %) y de contraseña, esta última con un botón de ojo a la derecha para mostrarla.
11. **Casilla de verificación**: cuadrado de 19 px, radio 6 px, borde sutil en reposo y relleno rojo pleno con check blanco al marcarla.
12. **Fila de opción con radio**: nombre a la izquierda y subtítulo atenuado debajo, círculo de 21 px a la derecha; al estar activa, borde rojo con punto rojo centrado. Varias filas apiladas dentro de una tarjeta, separadas por una línea de 1 px.

### Pantallas (crea las 11, en este orden)

**1 · Inicio** — Saludo «Buenas noches, Aleix» con la ubicación debajo («Gràcia, Barcelona») y un icono de pin rojo. Buscador en forma de píldora. Fila de chips de categoría (Todo, Restaurantes, Bares, Abierto ahora, Menú del día, Terraza, Cócteles). Sección «Cerca de ti» con carrusel horizontal de tarjetas de local. Sección «Mejor valorados esta semana» como lista vertical. Al pie, un aviso discreto de atribución a Google Places.

**2 · Buscar y elegir local** — Barra superior con flecha atrás y campo de búsqueda activo. Debajo, un aviso en caja con borde discontinuo: «Elige el local de la lista. Los resultados vienen del autocompletado de Google Places». Lista de resultados usando la fila de lista de local. Incluye también el estado vacío: «Ningún local coincide».

**3 · Ficha del local** — Cabecera de foto a sangre de 252 px con degradado oscuro encima; botones circulares translúcidos de atrás, guardar y compartir; sobre la foto, insignias (Restaurante / rango de precio / «Abierto · cierra a las 23:30»), el nombre en grande y la cocina con la distancia. Debajo, tarjeta de resumen: nota grande a la izquierda (ej. 4,3), estrellas y nº de valoraciones; a la derecha, desglose de 5 a 1 estrellas con barras de progreso en degradado rojo y porcentajes. Botón primario «Valorar este local». Sección «Ubicación» con una fila pulsable «Abrir en Google Maps» y la dirección. Sección «Valoraciones de la comunidad» con 3 tarjetas de reseña.

**4 · Nueva valoración** — Barra superior con «X» y título «Tu valoración». Tarjeta compacta del local elegido con botón para cambiarlo. Pregunta centrada «¿Qué tal ha ido?» y 5 estrellas grandes de 36 px seleccionables, con la etiqueta debajo (Muy malo / Malo / Normal / Bueno / Excelente). Área de texto con marcador de posición «¿Qué pediste? ¿Cómo fue el servicio?» y contador 0/500. Bloque «¿Qué destacarías?» con chips seleccionables. Bloque de fotos con un recuadro de borde discontinuo «Añadir». Botón primario «Publicar valoración», desactivado hasta que haya estrellas.

**5 · Rankings** — Título «Rankings» y chips de filtro (Todos, Restaurantes, Bares, Más valorados, Novedades). Podio de 3 locales: el primero más alto y con borde rojo, medallas circulares numeradas solapando la foto, nombre y nota debajo. Después, lista vertical numerada desde el 4.

**6 · Mapa** — Mapa oscuro a pantalla completa con manzanas, calles y un parque en verde muy apagado. Pines rojos en forma de lágrima, cada uno con una píldora blanca encima que muestra la nota. Tu ubicación como punto azul con halo. Arriba a la derecha, dos botones circulares translúcidos (capas, filtro). Panel inferior deslizable con asa, título «3 locales en el radio de 500 m» y carrusel de tarjetas de local.

**7 · Perfil** — Avatar circular de 62 px con iniciales, nombre, fecha de alta e insignia roja «Nivel 4 · Buen paladar». Tres tarjetas de estadísticas en fila (27 Valoraciones, 63 Fotos, 4,1 Media que doy). Tarjeta de progreso con degradado rojo oscuro: «3 valoraciones para el nivel 5», contador 27/30 y barra de progreso. Lista «Mis valoraciones» con tarjetas de reseña compactas. El engranaje de la barra superior abre la pantalla 11.

**8 · Iniciar sesión** — Sin barra inferior ni FAB: es previa a entrar. Logotipo «Reseña» centrado y grande (34 px, peso 760, la «ñ» en rojo brillante) con el lema debajo «Entra para valorar los sitios donde comes y bebes». Campo de email y campo de contraseña con botón de ojo. Debajo, alineado a la derecha, el enlace **«¿Has olvidado la contraseña?»** que lleva a la pantalla 10. Botón primario «Iniciar sesión», separador con la palabra «o» entre dos líneas finas, y botón de contorno «Crear cuenta» que lleva a la pantalla 9. Al pie, un aviso atenuado de 11 px: «Maqueta sin autenticación real».

**9 · Crear cuenta** — Barra superior con flecha atrás y título «Crear cuenta». Campos de nombre («Como te verán los demás»), email, contraseña («Mínimo 8 caracteres») con ojo, y repetir contraseña con un aviso en rojo claro debajo cuando no coinciden. Casilla de verificación «Acepto los términos de uso y la política de privacidad». Botón primario «Crear cuenta» **desactivado** hasta que los cuatro campos estén completos, las contraseñas coincidan y la casilla esté marcada; crea también la variante activada.

**10 · Recuperar contraseña** — Barra superior con flecha atrás y título. Titular a la izquierda «¿Has olvidado la contraseña?» y el texto «Escribe tu email y te enviamos un enlace para crear una nueva». Campo de email y botón primario «Enviar enlace». Crea **dos estados**: el formulario y la confirmación, esta con un círculo de 64 px en rojo tinte con un icono de sobre, el título «Enlace enviado», el texto «Si <email> tiene una cuenta, recibirás el enlace en unos minutos» y un botón secundario «Volver a iniciar sesión».

**11 · Configuración** — Barra superior con flecha atrás y título «Configuración». Una sola sección, «Idioma de la app», con una tarjeta de tres filas de opción: **Català**, **Castellano** y **English**, cada una con su nombre escrito en su propio idioma y, debajo en atenuado, el nombre traducido al idioma activo. Castellano marcada por defecto. Al pie, un aviso con borde discontinuo: «Solo cambia los textos de la app. Las reseñas y los datos de los locales se mantienen en el idioma en que se escribieron».

### Idiomas
Crea las tres variantes de idioma de los textos de la interfaz (catalán, castellano, inglés) como modos de una colección de variables de Figma llamada `idioma`, y enlaza cada capa de texto de la app a su variable de cadena.

- **Sí cambian:** filtros y chips, etiquetas de la barra inferior, títulos de pantalla y de sección, botones, bloque de nivel, avisos, estados vacíos, marcas de tiempo de las reseñas («hace 2 días» / «fa 2 dies» / «2 days ago») y el separador decimal de las notas (4,3 en catalán y castellano; 4.3 en inglés).
- **No cambian:** nombres de local, tipo de cocina, direcciones, nombres de usuario, textos de las reseñas y las etiquetas de cada valoración. Son contenido, no interfaz.

### Reglas
- Usa auto layout en todo y nombra las capas de forma descriptiva.
- Las fotos son marcadores de posición: bloques con degradado oscuro cálido, sin fotos de archivo. Etiqueta cada uno discretamente como «Foto de Places».
- Datos de ejemplo con nombres de locales **ficticios** de Barcelona (Can Ferrer de Gràcia, Bar La Granota, Taverna del Mar, El Celler Fosc, Forn i Brasa). No uses negocios reales.
- Conecta el prototipo: navegación inferior entre las 5 pestañas, tarjeta de local → ficha, «Valorar» → nueva valoración, pin del mapa → ficha, engranaje del perfil → configuración, y el flujo de acceso iniciar sesión ↔ crear cuenta ↔ recuperar contraseña.
- Las pantallas 8, 9 y 10 van **sin barra inferior ni FAB**. Las 5 pestañas de la barra inferior no cambian: las pantallas de acceso y la de configuración se alcanzan por navegación, no por pestaña.

---

## PROMPTS DE REFINAMIENTO

Úsalos de uno en uno, después del principal:

- `Sube el contraste de las barras del desglose de estrellas y añade el número de votos a la derecha de cada porcentaje.`
- `En la ficha del local, añade un carrusel de fotos con indicador de puntos en lugar de una sola imagen.`
- `Añade una pantalla de detalle de una reseña individual, con la foto a pantalla completa y los comentarios de respuesta.`
- `Crea las variantes de modo claro de todos los componentes, manteniendo el rojo #E11D2E como primario.`
- `Añade a la pantalla de iniciar sesión los botones de acceso con Google y con Apple, por encima del separador «o».`
- `Añade a Configuración las secciones de notificaciones, unidades de distancia y cuenta, dejando el idioma como primera sección.`
- `Crea el estado de error de los campos de acceso: borde rojo, icono de aviso y mensaje debajo.`
- `Añade el estado de carga de cada pantalla con placeholders esqueleto.`
- `Convierte los colores en variables de Figma agrupadas en color/fondo, color/texto, color/marca.`
