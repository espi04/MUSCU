# THE BRAVE STAY ON — MUSCU V0.3

PWA offline-first para musculación. Servir todos los archivos de esta carpeta juntos por HTTPS (GitHub Pages) o localhost. No publicar copias personales. Exportar JSON antes de actualizar. Conserva clave IndexedDB `stay-on-v1` y esquema v1. Para actualizar, conservar el mismo origen y ruta de publicación.

## V0.3
- Cronómetro ascendente automático tras completar una serie. Cuatro zonas (0–1, 1–2, 2–3, 3+ min); aviso por vibración configurable a los 3 min. Parar registra el descanso de la serie que lo inició; si no se pulsa Parar antes de la serie siguiente, se guarda el intervalo entre marcas (incluye el tiempo de ejecución) y empieza otro. La vibración depende del navegador y del estado de la pantalla. El último descanso no se inventa al finalizar. Los cronómetros de cuenta atrás antiguos se reinician al actualizar; el historial no cambia.
- Progreso de sesión por series completadas/planificadas; selector lateral y un ejercicio expandido a la vez. Pulsar el seleccionado lo minimiza.
- Logo aprobado, icono circular e icono adaptable Android. Resumen animado al guardar; respeta la preferencia del dispositivo de movimiento reducido.
- Anatomía esquemática: directo naranja, indirecto rayado naranja/marrón, no trabajado gris; mapa también en ficha de ejercicio. Fotos personales locales siguen disponibles.
- Historial e importación/exportación JSON/CSV conservados.

## Actualización
Tras publicar todos los archivos juntos, abrir la PWA con conexión, esperar la actualización del service worker y volver a abrir. El icono del lanzador puede tardar en actualizarse según Android. Si hace falta reinstalar, exportar antes; **no borrar datos del sitio**.

## Hoja de ruta
V1.0: estabilidad, completar fotos/anatomía según necesidad. V1.5: récords/objetivos. V2.0: animales, XP y desafíos opcionales. Futuro: Galaxy Watch (Wear OS), IA opcional. 
