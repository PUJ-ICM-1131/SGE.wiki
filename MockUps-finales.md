# Mockups de la app implementada — SGE Finca

Mockups de las pantallas **tal como quedaron implementadas** en la app Android (Jetpack Compose + Material 3), después de integrar las ramas de modelo de datos (#23), roles y permisos (#28), sincronización offline (#32) y dashboard de inicio (#33), junto con chat, potreros, mapa unificado y alertas. A diferencia de [[Mockups UI|Mockups-UI]], que muestra los prototipos de Stitch, aquí cada pantalla refleja el código actual de `main`. Cada una está trazada al caso de uso que materializa, según [casos_de_uso.md](https://github.com/PUJ-ICM-1131/SGE/blob/main/docs/3-casos-uso-uml/casos_de_uso.md).

> Los datos de los mockups (finca *La Esperanza*, *Carlos Gómez*, montos, código de invitación) son ilustrativos y no corresponden a la finca real.

---

## Matriz de trazabilidad Mockup → Caso de uso

| Mockup | Caso(s) de uso | Issue | Qué cubre |
|---|---|---|---|
| Inicio · propietario | UC-03, UC-05 | #33, #32 | Balance del mes, ingresos/egresos, recientes, banner de sincronización |
| Inicio · finca sin movimientos | UC-03 | #33 | Estado vacío del dashboard |
| Inicio · trabajador | UC-05, UC-14 | #28, #33 | Vista sin balance (permiso `VIEW_BALANCE` desactivado) |
| Iniciar sesión | UC-07 | — | Correo, contraseña y enlace a registro |
| Configurar finca | UC-13, UC-14 | #28 | Crear finca o unirse con código de invitación |
| Unirse a una finca | UC-13, UC-14 | #28 | Ingreso del código y alcance del rol trabajador |
| Historial de transacciones | UC-05 | #33 | Filtros por tipo y periodo, resumen y lista agrupada por día |
| Nueva transacción | UC-01, UC-02, UC-04 | #23 | Tipo, monto, categoría, fecha y nota |
| Detalle de transacción | UC-05, UC-06 | #28 | Datos completos y acceso a edición (solo propietario) |
| Reportes y balance | UC-03, UC-12 | #27 | Balance por periodo y gráfico (pendiente) |
| Mapa | UC-21, UC-15, UC-20 | #71–#74 | Potreros, animales, ficha del animal, inspección |
| Menú Más | — | #28 | Accesos según permisos y cierre de sesión |
| Gestión de trabajadores | UC-14 | #28 | Código de invitación y permiso para ver balance |
| Chat con trabajador | UC-14 | #67 | Mensajes entre propietario y trabajador |
| Notificaciones / recordatorios | UC-19 | #29 | Vencidos, próximos y completados |

---

## Inicio (dashboard)

### UC-03 / UC-05 — Pantalla de inicio por rol y estado

| Propietario con datos | Finca sin movimientos | Trabajador |
|:---:|:---:|:---:|
| <img src="https://github.com/user-attachments/assets/397e98bd-8747-438d-816d-7aa7dce900e7" alt="home-propietario" width="240"> | <img src="https://github.com/user-attachments/assets/f41e45d6-2e10-4149-b8fe-8d74cfc32b15" alt="home-vacio" width="240"> | <img src="https://github.com/user-attachments/assets/f5bd6660-da3f-4d74-ad51-ad670efe46ed" alt="home-trabajador" width="240"> |
| **Balance del mes** con totales de ingresos y egresos y su número de movimientos (UC-03). Las 5 transacciones más recientes enlazan al historial (UC-05). El banner ámbar avisa de registros pendientes de sincronizar (RNF-07, #32). | Sin transacciones el balance queda en $0 y la lista invita a registrar la primera con el botón **+**. | El trabajador no ve el balance: el permiso `VIEW_BALANCE` lo otorga el propietario (#28). Al tocar una transacción se abre el **detalle**, no la edición. |

---

## Acceso y finca

### UC-07 / UC-13 / UC-14 — Sesión, creación de finca e invitación

| Iniciar sesión | Configurar finca | Unirse a una finca |
|:---:|:---:|:---:|
| <img src="https://github.com/user-attachments/assets/bc5082e0-137d-4732-9136-79d5dff4d246" alt="login" width="240"> | <img src="https://github.com/user-attachments/assets/c5ee6340-6f17-4063-b788-7e6fe884d575" alt="configurar-finca" width="240"> | <img src="https://github.com/user-attachments/assets/f57b9f7c-0fc2-456f-9682-a3b5c5cc43e5" alt="unirse-finca" width="240"> |
| Autenticación con Firebase Auth (UC-07). Si el usuario no tiene cuenta, el enlace lleva al registro (UC-13). | Después del registro el usuario **crea su finca** y queda como propietario, o **se une** con un código de invitación (UC-13). | El trabajador ingresa el código que le dio el propietario. Las reglas de Firestore validan el código y crean su membresía con rol `WORKER` (UC-14). |

---

## Transacciones y reportes

### UC-01 / UC-02 / UC-05 / UC-06 — Registro, historial y detalle

| Historial | Nueva transacción | Detalle |
|:---:|:---:|:---:|
| <img src="https://github.com/user-attachments/assets/a2c1decc-bd5a-4645-b0c1-1ef0c459c803" alt="historial" width="240"> | <img src="https://github.com/user-attachments/assets/1cb84bbc-b691-4d99-bbc9-c955fbdc14e6" alt="nueva-transaccion" width="240"> | <img src="https://github.com/user-attachments/assets/b8168c1a-d2c6-49bc-933d-97401c985c03" alt="detalle-transaccion" width="240"> |
| Filtros por tipo (*Todos / Ingresos / Egresos*), periodo (*Semana / Mes / Año / Todo / Personalizado*) y categoría. Muestra un resumen del periodo y la lista agrupada por día (UC-05). | Selector **Ingreso / Egreso** (UC-01 / UC-02), monto en COP, categoría activa (UC-04), fecha y nota opcional. Se guarda primero en Room como `PENDING` y se sincroniza después (#32). | Muestra categoría, fecha, quién lo registró y la nota. El lápiz de edición (UC-06) solo aparece para el propietario. |

### UC-03 / UC-12 — Reportes y balance

<img src="https://github.com/user-attachments/assets/61fc0e99-1016-4308-89a9-1155920d2988" alt="reportes" width="260" align="right">

- **UC-03:** balance, ingresos y egresos con selector *Semana / Mes / Año*.
- **UC-12:** espacio reservado para el gráfico de balance.

> ⚠️ Esta pantalla todavía es un placeholder: muestra $0 y no tiene gráfico. Queda pendiente para el issue **#27**.

<br clear="right">

---

## Mapa, menú y equipo

### UC-21 / UC-15 / UC-20 — Mapa unificado

<img src="https://github.com/user-attachments/assets/c8538c32-409e-4b1f-a90b-3a51f66d3310" alt="mapa" width="260" align="right">

- **UC-21:** potreros dibujados como polígonos y animales en su última ubicación. Al tocar uno se abre su ficha (*Lola · En reposo*, coordenadas, raza y edad).
- **UC-15:** el botón **Iniciar inspección** comienza el recorrido con GPS.
- **UC-20:** el botón **+ Animal** registra un animal nuevo con su ubicación.
- La barra superior da acceso a la lista, la medición de área, el historial de recorridos (UC-17) y el cambio de proveedor de mapa.

<br clear="right">

### Menú Más y gestión de trabajadores

| Menú Más | Gestión de trabajadores |
|:---:|:---:|
| <img src="https://github.com/user-attachments/assets/c1404446-5fa4-4aed-b5ed-1c20f83063d9" alt="menu-mas" width="240"> | <img src="https://github.com/user-attachments/assets/eea8b996-0c9a-4e05-84ff-2170454757f8" alt="trabajadores" width="240"> |
| Accesos a Categorías (UC-04), Trabajadores (UC-14), Mensajes, Contactos (UC-18), Recordatorios (UC-19), Reportes (UC-03) y Configuración. Las opciones visibles dependen de los permisos del rol (#28). | Código de invitación con las acciones **Copiar** y **Regenerar**. Lista de trabajadores con su estado, fecha de ingreso, acceso al chat y el interruptor **Ver balance y reportes** (UC-14). |

### Chat y notificaciones

| Chat con trabajador | Notificaciones / recordatorios |
|:---:|:---:|
| <img src="https://github.com/user-attachments/assets/b5274ea8-54e4-48f1-9e8f-1858903ca51a" alt="chat" width="240"> | <img src="https://github.com/user-attachments/assets/5f94d37e-20d1-437e-8f03-d7a4e726fd7e" alt="notificaciones" width="240"> |
| Conversación entre el propietario y un trabajador (#67). Los mensajes propios aparecen a la derecha en verde. | Recordatorios agrupados en **Vencidos**, **Próximos** y **Completados**, con fecha, hora y estado (UC-19). Se pueden marcar como hechos o eliminar. |

---

## Pantallas sin mockup (pendientes)

| Pantalla | Caso de uso | Estado |
|---|---|---|
| Gestionar categorías | UC-04 | Pendiente (rama `feat/25` sin integrar) |
| Contactos | UC-18 | Pendiente (#20) |
| Configuración / perfil | — | Pendiente |
| Gráficos de reportes y exportación PDF | UC-08, UC-12 | Pendiente (#27) |
| Foto de anotación + OCR | UC-09, UC-10, UC-11 | Pendiente |

---

## Paleta usada en la app

| Color | Valor | Uso |
|---|---|---|
| Verde primario | `#2E7D32` | Botones principales, enlaces, títulos de acceso |
| Verde tarjeta | `#60AD5E` | Tarjeta de balance y código de invitación |
| Verde ingreso | `#4CAF50` | Montos de ingreso |
| Rojo egreso | `#E53935` | Montos de egreso y acciones destructivas |
| Ámbar | `#FFAD42` | Banner de sincronización, chips e ítem activo de la barra inferior |

> Observaciones para la siguiente iteración: el verde del monto sobre la tarjeta verde tiene **poco contraste**, y algunos componentes todavía muestran los tonos lila por defecto de Material 3 porque el tema solo define verde, ámbar y rojo.
