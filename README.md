# STAY ON — V0.1
Diario de musculación local-first, en español, sin dependencias externas.

## Ejecutar
- Vista rápida: abrir `index.html` en un navegador moderno. El almacenamiento de archivos `file://` depende del navegador; no se instala como PWA.
- Prueba local: `python -m http.server 8000` desde esta carpeta. Abrir http://localhost:8000.
- GitHub Pages: subir los archivos de esta carpeta al repositorio, activar Pages desde la rama principal / raíz y abrir la URL HTTPS. En Chrome Android, menú → Instalar aplicación / Añadir a pantalla de inicio. Abrir una vez online y esperar a que el service worker esté activo.
- No subir copias personales JSON/CSV al repositorio público.

## V0.1
43 ejercicios con ficha anatómica textual, material, variantes, técnica y foto local opcional; mapa muscular esquemático; cuatro plantillas editables mediante sesión libre y guardar como rutina; registro de series o bloque, RIR, descanso introducido manualmente, temporizador, duración, notas; historial editable; estadísticas; importación/exportación JSON y CSV. IndexedDB con fallback localStorage. No hay fotos incluidas, servidores, IA, cuentas ni sincronización. La carga de fotos es local.

## Convenciones
Carga en kg totales, por mano, kg extra o banda. Volumen externo solo para ejercicios medidos en repeticiones y kg; dos manos cuando se usan dos pesas, dos lados para ejercicio unilateral. Búlgaras y zancadas usan dos mancuernas. El resto de ejercicios unilaterales por mano se considera una mancuerna. Series directas/indirectas son recuentos, no estimaciones fisiológicas; se pueden contar varias regiones por serie. El temporizador no registra automáticamente el tiempo real de descanso: ese campo es editable. Historial con series pendientes excluidas del análisis. Duración automática aproximada desde inicio a fin; puede editarse. Las fotos y los datos están en las copias JSON.

## Roadmap
- V0.1: prueba de flujos y registro real.
- V0.2–V1.0: ajustar UX, catálogo, fotos con licencia, anatomía, accesibilidad y almacenamiento; validar instalación Android, edición de rutinas y métricas avanzadas.
- V1.5: objetivos y récords ampliados.
- V2.0: gamificación opcional offline (XP, niveles, desafíos, logros, temporadas), una vez aprobada la base.
- V3.0: IA/sincronización opcionales, sin perder funcionamiento offline.
