# Idea 5 · Reserva de mesas en espacios de juegos de rol y de mesa

> Nombre provisional: **Tirada**. App Android, mismo enunciado que las ideas 1-4.
> Es hermana de la idea 4 (Ronda): las dos reservan un espacio por franjas en un
> local que no publica su disponibilidad. Cambia **qué** se reserva (una mesa, no
> una sala), **cuánto dura** (una tarde, no una hora) y, sobre todo, **con quién**.

---

## 1. El problema

Las ludotecas, las tiendas de juegos con zona de juego, los bares de juegos de mesa
y las asociaciones de rol tienen mesas, pero casi ninguno deja ver si están libres.
Para jugar el sábado por la tarde hay que escribir por Instagram o WhatsApp, esperar
respuesta, o presentarse y encontrar el local lleno por un torneo de Magic.

Y hay un segundo problema que la idea 4 no tenía: **faltan jugadores**. Al boxeo se
va con un compañero; a una partida de rol hacen falta de 3 a 6 personas, y una de
las razones por las que se cae una campaña es que no se completa la mesa.

## 2. La idea en una frase

Tirada dice **qué mesa está libre, en qué local, a qué hora, para cuántos jugadores
y a qué precio**, te deja reservarla, y si te faltan jugadores te deja **abrir las
plazas libres** para que se apunte gente.

## 3. Qué cambia respecto a la idea 4

| | Idea 4 · Ronda | Idea 5 · Tirada |
|---|---|---|
| Qué se reserva | Una sala (ring, tatami, jaula) | Una **mesa** dentro de un local |
| Unidad de tiempo | 1 hora en punto | **Turnos**: mañana, tarde, noche (3-4 h), o bloques de 1 h encadenables |
| Capacidad | Aforo de la sala, informativo | **Plazas** de la mesa: es un filtro principal («mesa para 5») |
| Precio | Por hora y por sala | Por **persona** (entrada a la ludoteca) o por **mesa y turno**; el local elige |
| Con quién | Con tus amigos | Con tus amigos **o con desconocidos**: partidas abiertas |
| Qué hay en el local | Equipamiento (duchas, taquillas…) | **Ludoteca**: catálogo de juegos del local, y equipamiento de mesa |
| Recurrencia | Puntual | Las campañas de rol son **semanales**: reserva repetida |
| Ranking | Sesiones entrenadas | Partidas jugadas / horas de juego |

## 4. Conceptos (modelo de datos)

- **Local** — ludoteca, tienda o asociación. Nombre, dirección, GPS, horario,
  fotos, valoración media. Agrupa mesas.
- **Mesa** — el elemento que se publica y se reserva (equivale a la «sala» de la
  idea 4). Nombre («Mesa del dragón», «Mesa 3»), local, **categoría**, plazas mín. y
  máx., medidas, precio y modelo de precio, equipamiento, fotos.
- **Categoría de mesa** (la gestiona el administrador):
  - Mesa de rol (pantalla de máster, tapete con cuadrícula, iluminación regulable)
  - Mesa de juegos de mesa (estándar)
  - Mesa de wargame (180 × 120, con escenografía)
  - Mesa de cartas / torneo (Magic, Pokémon, Lorcana)
  - Sala privada (insonorizada, para campañas o grupos grandes)
  - Mesa de miniaturas / pintura — **sin mesas**, para ver la regla de que solo se
    elimina una categoría vacía
- **Reserva** — mesa, día, turno (o franjas), quién reserva, nº de jugadores, juego
  previsto (opcional). Estados: próxima, pasada, anulada.
- **Partida abierta** — una reserva con plazas libres publicadas: juego, sistema
  (D&D 5e, La llamada de Cthulhu, Catan…), nivel («para novatos», «veteranos»),
  plazas que faltan. Otros usuarios se **apuntan**; el creador puede aceptar o no.
- **Juego de la ludoteca** — título, nº de jugadores, duración, dificultad. Sirve
  para buscar «dónde puedo jugar a Gloomhaven» y para pedir que te lo guarden.
- **Valoración** — de la mesa/local, solo de quien **ha jugado allí** (reserva
  pasada o partida abierta a la que se apuntó). Mismas reglas de moderación.

## 5. Tres decisiones que mandan sobre el diseño

1. **La mesa y las plazas son la información principal.** Cada tarjeta dice para
   cuántos es la mesa y si está libre hoy. El primer filtro de Explorar es «¿cuántos
   sois?».
2. **El turno es la unidad de tiempo.** Una partida de rol no dura una hora. La
   rejilla de la idea 4 se convierte en una rejilla de **turnos por día** (mañana /
   tarde / noche) o de franjas encadenables, y el resumen calcula el total.
3. **Reservar y buscar jugadores son la misma acción.** Al confirmar una reserva hay
   un interruptor «Abrir plazas libres». La pestaña de Inicio muestra, junto a
   «Mesas libres ahora», **«Partidas que buscan jugadores»**.

## 6. Requisitos funcionales (30 de 30)

| RF | Dónde se cumple |
|---|---|
| RF01-RF03 | Iniciar sesión, Crear cuenta y Recuperar contraseña (Firebase Auth) |
| RF04, RF08 | Crear / editar categoría, con nombre, imagen y descripción (solo administrador) |
| RF05-RF07 | Categorías: lista, filtro con `*` y `?` ordenado por nombre, y ficha |
| RF09 | Eliminar una categoría solo si no tiene mesas («Miniatures i pintura» está vacía para poder probarlo) |
| RF10 | Crear mesa: imagen, título, descripción corta, fecha de creación, autor, categoría y GPS automático o manual |
| RF11-RF13 | Explorar: imagen, título y botón «Ver»; filtro por categoría y por nombre |
| RF14-RF15 | Filtro por distancia mínima y máxima y por estrellas |
| RF16-RF18 | Ordenar por valoración (mejor / peor), por distancia (por defecto, la menor) y por fecha de creación |
| RF19 | Ficha: título, imagen, descripción, autor, fecha, mapa con marcador y distancia |
| RF20-RF21 | Valorar de 1 a 5 con comentario opcional; valoración global y lista de la más reciente a la más antigua |
| RF22-RF23 | Editar y eliminar mesa (autor o administrador); autor, fecha y valoraciones no se pueden cambiar |
| RF24-RF25 | Eliminar valoración y censurar comentario (solo administrador) |
| RF26 | Juego «¿Cuánto sabes de juegos?»: preguntas sobre juegos de mesa, rol, cartas, wargames y clásicos; 20 s, 4 opciones, audio, puntuación y top 10 del día; guarda autor, puntos y fecha y hora |
| RF27-RF29 | Rankings de día, mes y año: top 10, sin repetir autor, por puntos y nombre |
| RF30 | Editar perfil |

Decisiones tomadas al aplicarlos:

- **RF20**: «cualquier ítem» quiere decir que puede valorar cualquiera. No se bloquea a quien no ha jugado; las valoraciones de quien sí ha jugado llevan la etiqueta «Ha jugado aquí».
- **RF29**: el texto dice «del mes», pero el título dice «por año». Se ha hecho por año.
- **RF10**: las imágenes van a **Firebase Storage**, y en Firestore se guarda la URL (límite de 1 MiB por documento).

## 7. Requisitos no funcionales (17 de 17)

| RN | Cómo se cumple |
|---|---|
| RN01 | `strings.xml` en `values/`, `values-ca/` y `values-en/`; en la maqueta cambia al instante |
| RN02 | Un solo sistema: violeta + negro, una familia tipográfica, iconos de trazo, mismos componentes en todas las pantallas |
| RN03 | Layouts de Compose con pesos y `fillMaxWidth`, sin medidas fijas de pantalla; probado a 360, 393 y 412 dp |
| RN04 | Lo que no se puede hacer se desactiva **y explica por qué** (sin turno, mesa llena, sin estrellas…) |
| RN05 | Tamaño de letra (100/115/130 %), alto contraste, letra para dislexia, zonas táctiles de 48 dp, reducir animaciones, `contentDescription` en todo y nada que dependa solo del color |
| RN06 | Corrutinas y `Flow` en los ViewModels: nada en el hilo principal; esqueletos de carga y botones «Guardando…» |
| RN07 | Reservar en tres pasos (día, turno, confirmar); el resto de acciones, a uno o dos toques |
| RN08 | `try/catch` en el repositorio, resultado `Result<T>` y mensajes concretos (sin red, GPS sin permiso, credenciales incorrectas) |
| RN09 | `data class` para el modelo, interfaces de repositorio, implementaciones con Firebase y ViewModels por pantalla |
| RN10 | Paquetes por capa (abajo) |
| RN11 | Componentes Compose reutilizados (fila de mesa, estrellas, botón de turno, campo con error) y lógica de filtros en un solo sitio |
| RN12 | Validación de cada campo (longitudes, rangos de números, latitud y longitud, correo, contraseña) y limpieza de espacios antes de guardar |
| RN13 | KDoc (mismo formato que JavaDoc) en clases y métodos, generado con Dokka |
| RN14 | Firestore para los datos y Firebase Storage para las imágenes |
| RN15 | Firebase Authentication con correo y contraseña |
| RN16 | Jetpack Compose + Material 3 (obliga a Kotlin) |
| RN17 | Bottom Navigation: Inicio, Explorar, Reservas, Jugar y Perfil |

## 8. Arquitectura en Android

```
com.tirada
├── data
│   ├── model        Mesa, Categoria, Reserva, Valoracion, Partida, Usuario
│   ├── repository   interfaces: MesaRepository, ReservaRepository…
│   └── firebase     implementaciones con Firestore, Storage y Auth
├── domain           casos de uso: FiltrarMesas, CalcularDistancia, RankingTop10…
├── ui
│   ├── components   FilaMesa, Estrellas, BotonTurno, CampoTexto…
│   ├── navigation   NavHost y Bottom Navigation
│   ├── theme        colores, tipografía, escalas de accesibilidad
│   └── screens      una carpeta por pantalla: Screen + ViewModel
├── di               inyección de dependencias (Hilt)
└── util             validadores, Haversine, comodines * y ?
```

Colecciones de Firestore: `usuarios`, `usuarios/{uid}/notificaciones`, `categorias`, `mesas`, `mesas/{id}/valoraciones`, `reservas`, `preguntas` y `puntuaciones`.

## 9. Lo que añade la idea (marcado con + en la maqueta)

- **Reserva por turnos**, con número de jugadores y total calculado.
- **Partidas abiertas**: apuntarse y salir.
- **Mis reservas**, con anulación.
- Filtro por **número de jugadores** y orden por **precio**.
- **Notificaciones**: campana con contador en Inicio, bandeja (`usuarios/{uid}/notificaciones`), aviso push y ajustes por tipo.
  - Recordatorios 24 h y 2 h antes de la reserva con `WorkManager` (en el móvil, sin servidor).
  - Avisos entre usuarios (solicitud para unirse, se apunta, te aceptan, se anula, censura, ranking) con **Firebase Cloud Messaging** y una **Cloud Function** que escucha Firestore (necesita el plan Blaze).
  - El permiso `POST_NOTIFICATIONS` (Android 13+) se pide tras la primera reserva, explicando antes para qué sirve. Cada tipo es un canal de Android.

## 10. Archivos

- `prototipo.html`: maqueta navegable con las 21 pantallas (incluida la de notificaciones), los tres idiomas, los modos de accesibilidad, los tres tamaños de móvil y la simulación de «Sin conexión». A la izquierda, un panel con cada RF y RN que lleva a la pantalla donde se cumple.
- `prompt-figma.md`: prompt para generar el diseño en Figma.
