# Traxión Predictive Ops Center 🚛⚙️

**Hackathon DEV.F 2026** **Equipo:** 3bytes  

### 👩‍💻 Integrantes
* Ally Vazquez
* Yakelin Herrada
* Shaytin Zapata

---

## 📌 Descripción del Proyecto
El **Traxión Predictive Ops Center** es un sistema inteligente diseñado para gerentes y coordinadores de flota. Su objetivo principal es resolver la transición de un mantenimiento **reactivo** a uno **preventivo basado en riesgo**. 

A través de un agente conversacional con IA llamado **Traxionini**, el sistema analiza variables operativas de las unidades, evalúa el riesgo mecánico, clasifica la prioridad de mantenimiento, calcula proyecciones financieras (costos de inactividad vs. ahorros potenciales) y emite recomendaciones ejecutivas claras.

---

## 🚀 Flujo del Prototipo y Experiencia de Usuario

### Paso 0: Registro Inicial
El flujo comienza con una interfaz dividida (formulario / branding oficial).
* **Campos obligatorios:** Conductor Asignado, Email Corporativo, ID Económico de la Unidad.
* **Contexto clave:** Tipo de Mantenimiento (Preventivo, Correctivo o Predictivo Avanzado) y Observaciones Previas.
* Al hacer clic en "ACTIVAR EVALUACIÓN PREDICTIVA", el sistema valida los datos y despliega el dashboard conversacional.

### Paso 1: Inicialización del Agente IA (Traxionini)
El chatbot no pide datos repetidos. Lee el formulario, saluda al conductor por su nombre, confirma el ID de la unidad y adapta su contexto al tipo de mantenimiento seleccionado. El panel muestra un velocímetro estático, una llanta rotatoria y un camión indicador que reaccionará al nivel de riesgo.

### Paso 2: Flujo Conversacional Dinámico
El sistema no usa un guion fijo; hace *match* exacto con el tipo de mantenimiento solicitado:
* **Preventivo:** Evalúa inspección de rutina, desgaste general, meses/kilómetros y hábitos de conducción.
* **Correctivo:** Se enfoca en la falla actual, impacto operativo, inmovilización, meses/kilómetros y urgencia.
* **Predictivo Avanzado:** Analiza alertas previas, telemetría, variaciones de desempeño, anomalías térmicas/vibracionales y meses/kilómetros.
* *Nota:* El sistema exige estrictamente los datos de tiempo y kilometraje; si el usuario no los proporciona, el bot detiene la evaluación hasta obtenerlos.

### Paso 3: Análisis y Cálculo de Riesgo
Con la información completa, el algoritmo procesa el riesgo mecánico bajo reglas de negocio estrictas:
* **Riesgo ALTO:** Fallas críticas, unidad inmovilizada, o supera los 6 meses / 5000 km. *(Costo de inactividad: $85,000 MXN)*
* **Riesgo MEDIO:** Alertas moderadas, hábitos agresivos, o supera los 3 meses / 3000 km. *(Costo de inactividad: $15,000 MXN)*
* **Riesgo BAJO:** Operación óptima y dentro de parámetros. *(Costo de inactividad: $0 MXN)*
* Se calcula el **Ahorro Potencial** restando el costo del mantenimiento preventivo correspondiente al costo esperado de inactividad.

### Paso 4: Dictamen y Actualización Visual
El bot emite la **Recomendación Ejecutiva** (ej. "Programar revisión en 30 días" o "Intervención en máximo 24 horas"). 
En tiempo real:
* El camión se posiciona en el velocímetro apuntando al nivel de riesgo.
* La llanta cambia su velocidad de giro (más rápida si hay más riesgo).
* Se actualiza la Ficha Descriptiva Inferior con todos los datos y proyecciones financieras.
* Se activa una alerta sonora si el riesgo es Crítico.

### Paso 5: Operaciones Finales (Botones)
Al concluir el análisis, se habilitan las acciones ejecutivas:
1. **Agendar Cita:** Abre un modal funcional para seleccionar fecha, hora y el Hub/Taller de Traxión correspondiente.
2. **Generar Reporte PDF:** Crea y descarga un reporte ejecutivo de una sola hoja. Consolida los datos del formulario, la conversación dinámica con la IA, el cálculo de costos y los detalles de la cita. *(Incluye un sistema de advertencia si se intenta generar el reporte sin haber agendado cita).*
3. **Volver al Inicio:** Limpia las variables y reinicia el sistema para una nueva evaluación.

---

## 🛠️ Tecnologías Utilizadas
* **Frontend:** HTML5, CSS3 (Responsivo / Mobile First), Vanilla JavaScript.
* **Librerías:** FontAwesome (Iconos), html2pdf.js (Generación de reportes ejecutivos).
* **Lógica:** Motor de reglas matemáticas, manipulación del DOM, y manipulación del `AudioContext` nativo del navegador.

> *Proyecto desarrollado para el Hackathon DEV.F 2026. ¡Vamos con todo!* 🚀