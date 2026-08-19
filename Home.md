# 🐮 Sistema de Gestión Económica — Finca Ganadera

**SGE — Sistema de Gestión Económica**

App para que el administrador de una finca ganadera lechera registre ingresos y egresos y consulte su balance financiero desde el celular, reemplazando el cuaderno físico que usa hoy.

---

## 👥 Equipo de Trabajo

* **Samuel Bonilla**
* **Rafael Held**
* **Jonathan Martinez**
* **Juan Diego Funeme**

---

## 📌 Entrega 0 - Presentación propuesta

**PDF:**
[Lean Canvas presentation deck.pdf](https://github.com/user-attachments/files/31202711/Lean.Canvas.presentation.deck.pdf)

---

## 📖 Tabla de Contenidos y Documentos del Repositorio

1. [📂 1. Definición del Proyecto y Requisitos](https://github.com/PUJ-ICM-1131/SGE/tree/main/docs/1-definicion-y-requisitos)
2. [📂 2. Historias de Usuario](https://github.com/PUJ-ICM-1131/SGE/tree/main/docs/2-historias-usuario)
3. [📂 3. Casos de Uso y UML](https://github.com/PUJ-ICM-1131/SGE/tree/main/docs/3-casos-uso-uml)
4. [📂 4. Arquitectura del Sistema](https://github.com/PUJ-ICM-1131/SGE/tree/main/docs/4-arquitectura)
5. [📂 5. Modelo de Datos](https://github.com/PUJ-ICM-1131/SGE/tree/main/docs/5-modelo-datos)
6. [📂 6. Plan Scrum](https://github.com/PUJ-ICM-1131/SGE/tree/main/docs/6-plan-scrum)
7. [📂 7. Cronograma](https://github.com/PUJ-ICM-1131/SGE/tree/main/docs/7-cronograma)
8. [📂 8. Plan de Pruebas](https://github.com/PUJ-ICM-1131/SGE/tree/main/docs/8-plan-pruebas)
9. [📂 9. Documentación Final](https://github.com/PUJ-ICM-1131/SGE/tree/main/docs/9-documentacion-final)

---

## 📌 1. Definición del Proyecto y Requisitos

📁 **Ver archivos en el repositorio:** [docs/1-definicion-y-requisitos](https://github.com/PUJ-ICM-1131/SGE/tree/main/docs/1-definicion-y-requisitos)

Aplicación móvil orientada a digitalizar el control financiero de fincas ganaderas lecheras, permitiendo un registro ágil de ingresos/egresos y visualización del balance en tiempo real.

### 📊 Lean Canvas

*Versión 2 · Inspecciones + animales geolocalizados | OCR on-device + Nominatim*

| 1. Problema | 4. Solución | 3. Propuesta de Valor Única | 9. Ventaja Especial | 2. Segmento de Clientes |
| :--- | :--- | :--- | :--- | :--- |
| **1. Control financiero manual:** En cuadernos de papel; sin totales, ni historial, ni reportes.<br><br>**2. Cero coordinación digital:** Sin sincronización entre propietario y trabajadores.<br><br>**3. Sin registro geolocalizado:** No hay trazabilidad de ganado ni de inspecciones en campo.<br><br>**4. Contactos dispersos:** Información clave no vinculada a la operación.<br><br>*(Alt. existentes: Cuaderno físico, Excel móvil, apps finanzas personales).* | **1. Registro digital:** Ingresos y egresos con categorías lecheras.<br><br>**2. Multi-usuario:** Roles (Propietario/Trabajador) en tiempo real.<br><br>**3. GPS e Inspecciones:** Recorridos en vivo + fotos geolocalizadas.<br><br>**4. Directorio & Alertas:** Contactos y recordatorios recurrentes.<br><br>**5. OCR on-device:** Foto de cuaderno a datos estructurados. | *"Control financiero y operativo de tu finca desde el celular — diseñado para el campo, no para la oficina."*<br><br>• Simple (flujos de 3 pasos).<br>• Offline-first.<br>• Completa (finanzas + campo). | **• Dominio específico:** Categorías financieras validadas con ganaderos colombianos.<br><br>**• OCR gratuito:** Procesamiento en dispositivo (ML Kit) sin costo por uso.<br><br>**• Offline-first:** Caché local con Room para zonas sin cobertura. | **Primario:** Propietarios de fincas ganaderas lecheras pequeñas/medianas (10–100 cabezas en Colombia).<br><br>**Secundario:** Trabajadores de campo que registran operaciones diarias.<br><br>**Early adopters:** Administradores con smartphone que siguen en cuaderno por falta de app adecuada. |

| 8. Métricas Clave | 5. Canales |
| :--- | :--- |
| • Transacciones registradas por semana vs. cuaderno.<br>• Tiempo promedio entre transacción y registro.<br>• Animales registrados con foto y ubicación GPS.<br>• Tasa de adopción de trabajadores por finca. | • Google Play Store.<br>• Cooperativas lecheras y asociaciones ganaderas.<br>• Extensionistas agrícolas (asistencia técnica rural).<br>• Recomendación voz a voz en comunidades rurales. |

| 7. Estructura de Costos | 6. Fuentes de Ingreso |
| :--- | :--- |
| • Desarrollo (Equipo académico).<br>• Firebase (Free tier).<br>• ML Kit OCR (Gratuito on-device).<br>• Google Maps SDK (Free tier).<br>• Nominatim API (Geocoding inverso gratuito). | *(Proyecto académico sin foco comercial)*<br><br>• Modelo freemium (funcionalidades base gratuitas).<br>• Compra in-app para funciones avanzadas (reportes PDF). |

---

## 👤 2. Historias de Usuario

📁 **Ver archivos en el repositorio:** [docs/2-historias-usuario](https://github.com/PUJ-ICM-1131/SGE/tree/main/docs/2-historias-usuario)

Definición de las funcionalidades desde la perspectiva del administrador de la finca (criterios de aceptación y prioridades).

---

## 📐 3. Casos de Uso y UML

📁 **Ver archivos en el repositorio:** [docs/3-casos-uso-uml](https://github.com/PUJ-ICM-1131/SGE/tree/main/docs/3-casos-uso-uml)

Diagramas del sistema que detallan los actores, interacción de módulos y diagramas de clases/secuencia.

---

## 🏗️ 4. Arquitectura del Sistema

📁 **Ver archivos en el repositorio:** [docs/4-arquitectura](https://github.com/PUJ-ICM-1131/SGE/tree/main/docs/4-arquitectura)

Estructura técnica de la aplicación móvil (patrones de diseño, separación en capas y principios SOLID / DIP).

---

## 🗄️ 5. Modelo de Datos

📁 **Ver archivos en el repositorio:** [docs/5-modelo-datos](https://github.com/PUJ-ICM-1131/SGE/tree/main/docs/5-modelo-datos)

Esquema de la base de datos, entidades principales (Transacciones, Ingresos, Egresos, Categorías, etc.) y sus relaciones.

---

## 📅 6. Plan Scrum y Cronograma

📁 **Ver archivos en el repositorio:**
* **Plan Scrum:** [docs/6-plan-scrum](https://github.com/PUJ-ICM-1131/SGE/tree/main/docs/6-plan-scrum)
* **Cronograma:** [docs/7-cronograma](https://github.com/PUJ-ICM-1131/SGE/tree/main/docs/7-cronograma)

Organización de Sprints, backlog del producto y cronograma de entregas del proyecto.

---

## 🧪 7. Plan de Pruebas

📁 **Ver archivos en el repositorio:** [docs/8-plan-pruebas](https://github.com/PUJ-ICM-1131/SGE/tree/main/docs/8-plan-pruebas)

Estrategia de pruebas unitarias, de integración y de interfaz para garantizar la estabilidad del sistema.