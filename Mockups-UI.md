# Mockups de UI — AgroFinca

Prototipos de alta fidelidad diseñados en **Google Stitch** (proyecto *Gestión Ganadera y Financiera*), con el sistema de diseño **Agrotech Fieldwork**. Cada pantalla está trazada al caso de uso que materializa, según [casos_de_uso.md](https://github.com/PUJ-ICM-1131/SGE/blob/main/docs/3-casos-uso-uml/casos_de_uso.md).

> Los datos que aparecen en los mockups (montos, nombres, cantidades de animales) son ilustrativos y no corresponden a la finca real.

---

## Matriz de trazabilidad Mockup → Caso de uso

| Mockup | Caso(s) de uso | Pasos / flujos que cubre |
|---|---|---|
| Registro · Paso 1: Tipo de registro | UC-01, UC-02 | Paso 1: elegir ingreso o egreso |
| Registro · Paso 2: Actividad y concepto | UC-01, UC-02 (usa UC-04) | Pasos 2–3: actividad (Lechería / Ganado / General) y categoría activa |
| Registro · Paso 3: Resumen y confirmación | UC-01, UC-02 | Pasos 4–7: confirmar, validar, persistir y volver |
| Registro rápido en terreno | UC-01, UC-02 | Flujo alt. **1a** (shake → formulario rápido) y **6a** (modo offline, cola local) |
| Balance y comparativa (mensual) | UC-03, UC-08 | Pasos 1–4 (mes actual vs. anterior), flujo alt. **3a** (desglose por actividad), exportar PDF |
| Balance anual (año vs. año) | UC-03, UC-12, UC-08 | Comparación interanual, gráfico de barras mensual, exportar PDF |
| Mapa de animales y potreros | UC-21, UC-16 | UC-21 pasos 2–4 (mapa, pins, detalle), filtro **3b**; UC-16 flujo **1a** (posición de trabajadores) y brújula (magnetómetro) |
| Bitácora de inspecciones | UC-17, UC-20, UC-15 | UC-15 paso 1 (*Nueva inspección con GPS*); fichas con foto y ubicación (UC-20); listado por fecha (UC-17) |

---

## Núcleo financiero

### UC-01 / UC-02 — Registrar ingreso / egreso (flujo guiado en 3 pasos)

| Paso 1 — Tipo | Paso 2 — Actividad y categoría | Paso 3 — Resumen |
|:---:|:---:|:---:|
| <img src="images/mockups/uc01-02-paso1-tipo.png" width="240"> | <img src="images/mockups/uc01-02-paso2-actividad-categoria.png" width="240"> | <img src="images/mockups/uc01-02-paso3-resumen.png" width="240"> |
| El usuario escoge **Ingreso** o **Egreso** (UC-01 paso 1 / UC-02 paso 1). | Selecciona la **línea de operación** y un **concepto** de la lista de categorías activas (UC-04). | El sistema muestra el resumen; **Confirmar y guardar** persiste y sincroniza (pasos 4–7). |

### UC-01 / UC-02 — Registro rápido en terreno (flujos alternativos)

<img src="images/mockups/uc01-02-registro-rapido.png" width="260" align="right">

- **Flujo 1a · Acelerómetro:** es el formulario que abre el gesto *shake*, con los campos mínimos (tipo de evento, cantidad, destino y monto calculado).
- **Flujo 6a · Offline-first (RNF-07):** muestra el indicador *Modo offline activo*, el botón *Sincronizar* y el estado de cada registro (*En cola local* / *Sincronizado*).
- **UC-19 · Notificación push:** el botón *Guardar y notificar al patrón* corresponde al flujo alternativo *Propietario → notificaciones push*.
- La lista *Transacciones de hoy* sirve de vista previa del historial (UC-05).

<br clear="right">

---

## Reportes

### UC-03 — Consultar balance general (mes vs. mes anterior)

<img src="images/mockups/uc03-balance-mensual.png" width="260" align="right">

- **Pasos 2–4:** totales de ingresos, egresos y balance neto, con selector *Mes actual / Mes anterior / Año vs. año* y los dos periodos lado a lado con su variación.
- **Flujo 3a:** *Desglose por actividad* con subtotales de Lechería, Ganado de carne y Gastos de finca.
- **UC-08:** el botón *Descargar reporte PDF* inicia la exportación.

<br clear="right">

### UC-03 + UC-12 — Balance anual y reportes visuales

<img src="images/mockups/uc03-uc12-balance-anual.png" width="260" align="right">

- **UC-03 paso 3:** comparación *año vs. año anterior*.
- **UC-12 paso 2:** gráfico de barras con la evolución mensual de los dos años.
- **UC-12 paso 3:** vista *por actividad*.
- **UC-08:** *Exportar cierre anual en PDF*.

<br clear="right">

---

## Casos de uso sin mockup (pendientes)

| Caso de uso | Prioridad | Estado |
|---|---|---|
| UC-05 Consultar historial | Must | Pendiente (solo hay una vista previa dentro de Registro rápido) |
| UC-06 Editar/eliminar registro | Must | Pendiente |
| UC-07 Iniciar sesión | Must | Pendiente |
| UC-13 Registrarse | Must | Pendiente |
| UC-14 Gestionar trabajadores | Must | Pendiente |
| UC-15 / UC-16 Recorrido activo (mapa con trazado, distancia y tiempo en vivo) | Must | Pendiente (el mapa de animales cubre parte) |
| UC-20 Formulario de registro de animal (cámara + GPS + Nominatim) | Must | Pendiente (la bitácora muestra el resultado, no el formulario) |
| UC-04 Gestionar categorías (pantalla de configuración) | Must | Pendiente |
| UC-18 Gestionar contactos | Should | Pendiente |
| UC-19 Configurar recordatorios | Should | Pendiente |
| UC-09 / UC-10 / UC-11 Foto de anotación + OCR on-device | Could | Pendiente |

---

## Campo: inspecciones y animales geolocalizados

### UC-21 — Consultar mapa de animales (+ UC-16)

<img src="images/mockups/uc21-mapa-animales.png" width="260" align="right">

- **UC-21 pasos 2–3:** mapa de la finca con los animales o lotes en su última ubicación conocida.
- **UC-21 pasos 4–5:** al tocar un elemento se abre una ficha con foto, nombre y notas.
- **UC-21 flujo 3b:** filtros por grupo (*Todos*, *Ganado lechero*…).
- **UC-16 flujo 1a:** el propietario ve la posición en tiempo real de los trabajadores (*Carlos M.*, *Mateo V.*).
- **Magnetómetro:** indicador de orientación (*Norte · GPS ±1.2 m*).

> ⚠️ Los datos de pastura, carga animal y el botón *Mover lote* se salen del alcance. Son ilustrativos y no se implementan.

<br clear="right">

### UC-17 / UC-20 — Bitácora de inspecciones

<img src="images/mockups/uc17-uc20-bitacora-inspecciones.png" width="260" align="right">

- **UC-15 paso 1:** el botón *Nueva inspección con GPS* inicia el recorrido.
- **UC-20:** cada ficha muestra foto, ubicación con nombre de lugar (Nominatim), notas y quién registró.
- **UC-17 pasos 1–2:** registros ordenados del más reciente al más antiguo; **2b** con búsqueda y filtros.

> ⚠️ El contenido de sanidad (diagnóstico, medicación, historial clínico) está **fuera del alcance** (definición §4.2: *sanidad individual*). En la implementación, la ficha solo lleva foto, identificador, notas y ubicación.

<br clear="right">

---

## Sistema de diseño — Agrotech Fieldwork

Los tokens completos (colores, tipografía, radios y espaciado) están en [DESIGN-agrotech-fieldwork.md](images/mockups/DESIGN-agrotech-fieldwork.md).

| Token | Valor | Uso |
|---|---|---|
| `primary` | `#052f0c` | Acciones principales, barra de navegación |
| `primary-container` | `#1e4620` | Botones de confirmación |
| `secondary-container` | `#fe932c` | Egresos, alertas, montos liquidados |
| `tertiary-container` | `#004456` | Estados informativos |
| `surface` | `#f0fdeb` | Fondo general |
| `error` | `#ba1a1a` | Errores de validación (UC-01/02 flujo 5a) |
