# Tirada · Plan en 3 sprints para Trello

3 sprints de 1 semana, 3 personas. Cubre los 30 RF, los 17 RN y lo que añade la idea (marcado con **+**).

## El equipo

Cada persona tiene un área. Así, los cambios de una no pisan los archivos de otra.

| Persona | Área | Paquetes que toca |
|---|---|---|
| **A · Datos** | Firebase, repositorios, cuentas, roles, reglas y errores | `data/`, `di/`, `util/` |
| **B · Mesas** | Publicar, explorar, filtrar, ficha, mapa, juego y rankings | `ui/screens/mesas`, `explorar`, `juego` |
| **C · App** | Tema, navegación, componentes, categorías, valoraciones, reservas, perfil y accesibilidad | `ui/theme`, `navigation`, `components`, el resto de `screens` |

Cada sprint suma unos **13 puntos por persona**. Los puntos son orientativos: 1 = una hora, 2 = medio día, 3 = un día, 5 = dos días.

---

## Cómo montar el tablero

**Listas**, de izquierda a derecha: `Backlog` · `Sprint 1` · `Sprint 2` · `Sprint 3` · `En curso` · `En revisión` · `Hecho`

**Etiquetas**:
- Área: 🟦 Datos · 🟩 Mesas · 🟪 App
- Tipo: 🟥 RF · 🟧 RN · 🟨 + (añadido) · ⬛ Bloqueada

**Cada tarjeta lleva**:
- Título con su código, por ejemplo `A4 · Login, registro y recuperar contraseña`.
- La persona como miembro.
- En la descripción, los RF/RN y el criterio de «hecho».
- Un checklist con los pasos.
- La fecha límite: el viernes del sprint.

**Reglas de movimiento**:
- Nadie tiene más de **2 tarjetas en «En curso»** a la vez.
- Para pasar de «En revisión» a «Hecho», otra persona prueba la tarjeta en el móvil o el emulador.

**Hecho quiere decir** que:
- compila,
- funciona en 360 y en 412 dp,
- los textos están en `strings.xml` (es/ca/en),
- tiene KDoc en clases y métodos públicos,
- los errores se muestran al usuario (no solo se registran en el log),
- está integrado en `main` con una pull request revisada.

---

## Sprint 1 · Base y cuentas

**Objetivo:** la app arranca, permite iniciar sesión, crear categorías y publicar una mesa con foto y GPS.

### A · Datos
| Tarjeta | Requisitos | Pts | Checklist |
|---|---|---|---|
| **A1** Proyecto Firebase | RN14, RN15 | 2 | Crear proyecto · activar Auth (correo) · Firestore · Storage · `google-services.json` · reglas iniciales |
| **A2** Modelo y repositorios | RN09, RN08 | 3 | `data class` Mesa, Categoria, Reserva, Valoracion, Partida, Usuario, Puntuacion · interfaces de repositorio · `Result<T>` |
| **A3** Estructura y Hilt | RN10 | 2 | Paquetes `data/domain/ui/di/util` · módulos Hilt · repositorios falsos para que B y C trabajen sin esperar |
| **A4** Login, registro y recuperar contraseña | RF01, RF02, RF03 | 5 | AuthRepository · 3 pantallas con ViewModel · validar correo y contraseña · errores claros · documento `usuarios/{uid}` al registrarse |
| **A5** Datos de prueba | — | 1 | Script o botón de debug: 6 categorías (una vacía), 12 mesas, 10 usuarios |

### B · Mesas
| Tarjeta | Requisitos | Pts | Checklist |
|---|---|---|---|
| **B1** Formulario Crear mesa | RF10, RN12 | 5 | Título, descripción corta, categoría, plazas, precio, turnos · validar cada campo · recortar espacios · autor y fecha automáticos |
| **B2** Imagen a Storage | RF10, RN14 | 3 | Elegir foto (galería/cámara) · comprimir · subir a Storage · guardar la URL en Firestore |
| **B3** Ubicación GPS | RF10 | 3 | Pedir permiso · lectura automática · entrada manual con lat/long validadas · mensaje si se deniega |
| **B4** Explorar: lista básica | RF11 | 2 | Tarjeta con imagen, título y botón «Ver» · esqueleto de carga |

### C · App
| Tarjeta | Requisitos | Pts | Checklist |
|---|---|---|---|
| **C1** Proyecto Compose y tema | RN16, RN02 | 3 | Material 3 · colores (claro y oscuro) · tipografía · formas · iconos |
| **C2** Navegación | RN17 | 2 | NavHost · Bottom Navigation: Inicio, Explorar, Reservas, Jugar, Perfil |
| **C3** Componentes reutilizables | RN11 | 3 | FilaMesa · Estrellas · CampoTexto con error · BotonTurno · EstadoVacío · Snackbar de error |
| **C4** Categorías | RF04, RF05, RF07, RF08 | 5 | Lista · ficha de categoría con sus mesas · crear/editar con nombre, imagen y descripción · solo admin |

**Revisión del viernes:** una persona nueva se registra, entra, ve las categorías y publica una mesa con foto y ubicación.

---

## Sprint 2 · Explorar, ficha, valorar y reservar

**Objetivo:** buscar mesas con filtros, ver su ficha con mapa, valorarlas y reservar un turno.

### A · Datos
| Tarjeta | Requisitos | Pts | Checklist |
|---|---|---|---|
| **A6** Filtro de categorías y borrado | RF06, RF09 | 3 | Comodines `*` y `?` · orden por nombre · eliminar solo si no tiene mesas, y si no, explicar por qué |
| **A7** Roles y reglas de seguridad | RN15 | 3 | Campo `rol` en el usuario · reglas de Firestore y Storage por rol y autor |
| **A8** Reservas en Firestore | + | 5 | ReservaRepository · ocupación por día y turno · transacción para evitar la doble reserva · anular |
| **A9** Moderación | RF24, RF25 | 2 | Eliminar valoración · censurar comentario (se conservan las estrellas) · solo admin |

### B · Mesas
| Tarjeta | Requisitos | Pts | Checklist |
|---|---|---|---|
| **B5** Filtro por categoría y nombre | RF12, RF13 | 2 | Chips de categoría · búsqueda por nombre |
| **B6** Filtro por distancia y estrellas | RF14, RF15 | 3 | Haversine en `util` · distancia mínima y máxima (avisar si mín > máx) · estrellas mínimas |
| **B7** Ordenar | RF16, RF17, RF18 | 2 | Mejor/peor valorada · más cerca (por defecto) · más nueva |
| **B8** Ficha de la mesa | RF19 | 3 | Imagen, título, descripción, autor, fecha · mapa con marcador · distancia |
| **B9** Editar y eliminar mesa | RF22, RF23 | 3 | Solo autor o admin · autor, fecha y valoraciones no editables · confirmar antes de borrar |

### C · App
| Tarjeta | Requisitos | Pts | Checklist |
|---|---|---|---|
| **C5** Valoraciones | RF20, RF21 | 5 | Estrellas 1-5 · comentario opcional · media global · lista de la más reciente a la más antigua · etiqueta «Ha jugado aquí» |
| **C6** Reservar en 3 pasos | +, RN07, RN04 | 5 | Día → turno → jugadores → resumen con total · deshabilitar turnos ocupados explicando por qué |
| **C7** Pantalla de Inicio | + | 3 | Tu próxima partida · mesas libres hoy · partidas que buscan jugadores |

**Revisión del viernes:** filtrar «mesas de rol a menos de 2 km con 4★ o más», abrir una, valorarla y reservar el sábado por la tarde. Un segundo usuario no puede reservar ese mismo turno.

---

## Sprint 3 · Juego, rankings, partidas y calidad

**Objetivo:** juego y rankings, partidas abiertas, perfil, y la app pasa todos los RN.

### A · Datos
| Tarjeta | Requisitos | Pts | Checklist |
|---|---|---|---|
| **A10** Puntuaciones y top 10 | RF26, RF27, RF28, RF29 | 5 | Guardar autor, puntos, fecha y hora · consultas de día, mes y año · un solo resultado por autor · orden por puntos y nombre |
| **A11** Errores y sin conexión | RN08, RN06 | 3 | `try/catch` en repositorios · mensajes concretos (sin red, GPS, credenciales) · corrutinas fuera del hilo principal |
| **A12** Documentación | RN13 | 3 | KDoc en clases y métodos · generar HTML con Dokka · README con la estructura |
| **A13** Revisión de seguridad y validación | RN12 | 2 | Repasar reglas · validar también en las reglas (longitudes, rangos) |

### B · Mesas
| Tarjeta | Requisitos | Pts | Checklist |
|---|---|---|---|
| **B10** Juego «¿Qué mesa es?» | RF26 | 5 | 20 s por pregunta · 4 opciones · audio de acierto y fallo · puntuación final · top 10 del día |
| **B11** Pantalla de rankings | RF27, RF28, RF29 | 3 | Pestañas día/mes/año · podio · tu posición marcada |
| **B12** Mis reservas | + | 3 | Próximas y pasadas · anular con confirmación · acceso a valorar si ya has jugado |
| **B13** Filtro por jugadores y orden por precio | + | 2 | «¿Cuántos sois?» · ordenar por precio |

### C · App
| Tarjeta | Requisitos | Pts | Checklist |
|---|---|---|---|
| **C8** Partidas abiertas | + | 5 | Abrir plazas al reservar (juego, nivel) · apuntarse · salir · plazas que quedan |
| **C9** Perfil | RF30 | 2 | Ver y editar perfil (nombre, foto, juego favorito) · estadísticas |
| **C10** Idiomas | RN01 | 2 | `values/`, `values-ca/`, `values-en/` · selector en Configuración |
| **C11** Accesibilidad | RN05 | 3 | Tamaño de letra · alto contraste · letra para dislexia · modo oscuro · 48 dp · `contentDescription` · nada que dependa solo del color |
| **C12** Pruebas en tamaños | RN03 | 1 | Revisar todas las pantallas a 360, 393 y 412 dp |

### Los tres juntos (último día)
| Tarjeta | Pts | Checklist |
|---|---|---|
| **T1** Bug bash | — | 1 h cada uno probando pantallas de otra persona · una tarjeta por fallo en `Backlog` con la etiqueta ⬛ |
| **T2** Comprobar requisitos | — | Recorrer RF01-RF30 y RN01-RN17 con el `planteamiento.md` y marcar cada uno |
| **T3** Entrega | — | APK firmado · documentación Dokka · demo de 5 min |

**Revisión del viernes:** demo completa de principio a fin, en dos idiomas, con letra grande.

---

## Dependencias a vigilar

- **Sprint 1:** B y C usan los repositorios falsos de **A3** desde el lunes. No esperan a que Firebase esté listo.
- **C3** (componentes) desbloquea pantallas de B. Conviene que C publique FilaMesa y CampoTexto **el martes**.
- **A8** (reservas) debe estar el miércoles del sprint 2 para que **C6** se pueda probar con datos reales.
- **A10** (puntuaciones) va antes que **B10/B11**. Mientras tanto, B trabaja con una lista falsa.

## Comprobación de cobertura

| Requisitos | Tarjetas |
|---|---|
| RF01-03 | A4 |
| RF04, 05, 07, 08 | C4 |
| RF06, 09 | A6 |
| RF10 | B1, B2, B3 |
| RF11-13 | B4, B5 |
| RF14-18 | B6, B7 |
| RF19 | B8 |
| RF20-21 | C5 |
| RF22-23 | B9 |
| RF24-25 | A9 |
| RF26 | B10, A10 |
| RF27-29 | A10, B11 |
| RF30 | C9 |
| RN01 | C10 |
| RN02 | C1 |
| RN03 | C12 |
| RN04 | C6 y todas las pantallas |
| RN05 | C11 |
| RN06 | A11 |
| RN07 | C6 |
| RN08 | A2, A11 |
| RN09 | A2 |
| RN10 | A3 |
| RN11 | C3 |
| RN12 | B1, A13 |
| RN13 | A12 |
| RN14, RN15 | A1, A7 |
| RN16 | C1 |
| RN17 | C2 |
