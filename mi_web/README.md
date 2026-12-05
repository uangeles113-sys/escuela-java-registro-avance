# Sistema de Mantenimiento Preventivo de Equipos

Proyecto individual de **Programación Web** y **Planificación y Modelado** (UES Jiquipilco).

## Operación principal
- **Pantalla:** `evento.html` (formulario `#form-programacion` con validación en `js/validacion.js` y estilos en `css/estilos.css`)
- **Operación:** Programar un servicio de mantenimiento preventivo periódico y preparar/enviar la orden de trabajo (`POST /api/mantenimientos/programar`)

## Cómo abrir la pantalla
1. Abre `index.html` o `evento.html` directamente en tu navegador (Google Chrome o Microsoft Edge).
2. Para probar el envío HTTP completo de Web U4.2, inicia el servidor local en `http://localhost:3000`.

## Estado del servidor
- Al abrir el proyecto sin servidor backend activo, el estado es **C** (sin servidor/ruta iniciada en esa comprobación).
- Al levantar el servidor HTTP local de pruebas, responde a `POST /api/mantenimientos/programar` con los códigos previstos (`201`, `400`, `404` y `409`).