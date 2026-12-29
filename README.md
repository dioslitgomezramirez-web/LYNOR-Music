# LYNOR Music

App de música de Dioslit, mantenida por Muse. Estilo original LYNOR, estándares de acabado tipo Apple, sin Material You.

## Cómo funciona hoy
- GitHub Pages sirve archivos estáticos: no ejecuta servidor, base de datos ni cuentas.
- Catálogo, portadas y fragmentos de audio: API pública de iTunes desde el navegador.
- Letras sincronizadas: LRCLIB desde el navegador, con ajuste local del fragmento.
- Inteligencia en el dispositivo: recientes, gustos, recomendaciones, sugerencias y corrección de búsqueda se calculan localmente. Nada de eso sale del teléfono.
- Favoritos, historial, sesión y ajustes viven en el almacenamiento local del navegador.

## Límite honesto del servidor
Sin crear cuentas ni pagar no hay backend propio posible en GitHub Pages: no hay sincronización entre dispositivos, cuentas, listas públicas editables ni notificaciones. La arquitectura está preparada con una capa de datos local y APIs públicas; si algún día se acepta una cuenta gratuita de backend, se conecta sin reescribir la interfaz.

## Mantenimiento
Cada cambio se publica en este repositorio y GitHub Pages lo sirve en https://dioslitgomezramirez-web.github.io/LYNOR-Music/
