# OEE KOSU Tracker — iPhone Edition

Aplicación web estática para registrar piezas buenas por hora y calcular automáticamente OEE y KOSU.

## Funciones
- Captura hora por hora con tarjetas táctiles para iPhone.
- Botones `− / +` para ajustar piezas rápidamente.
- Cálculo inmediato de meta, brecha, KOSU real y OEE por hora.
- Indicadores acumulados del turno.
- Configuración de KOSU estándar, operadores, descansos y meta OEE.
- Historial de turnos, gráficas y exportación CSV.
- Tema claro/oscuro.
- Diseño responsive: en pantallas pequeñas usa tarjetas verticales; en escritorio conserva la tabla.
- PWA básica para instalar desde Safari y caché de archivos de la aplicación.

## Publicar en GitHub Pages
1. Crea un repositorio llamado `oee-kosu-iphone`.
2. Sube **todos los archivos** de esta carpeta a la raíz del repositorio.
3. En GitHub abre **Settings → Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**.
5. Selecciona la rama `main` y la carpeta `/ (root)`, luego guarda.
6. Espera a que GitHub Pages publique la URL.

## Uso en iPhone
1. Abre la URL publicada en Safari.
2. Pulsa Compartir → **Agregar a pantalla de inicio**.
3. Abre la aplicación desde el nuevo icono.

## Fórmulas utilizadas
- Segundos-hombre de la hora = minutos efectivos × 60 × operadores.
- Meta teórica de piezas = segundos-hombre ÷ KOSU estándar.
- KOSU real = segundos-hombre ÷ piezas buenas.
- OEE operativo de esta herramienta = (piezas buenas × KOSU estándar ÷ segundos-hombre) × 100.
- Acumulado = cálculo ponderado sobre el total de segundos-hombre y piezas de las horas capturadas.

**Importante:** los datos e historial se guardan en el almacenamiento local del navegador del dispositivo. No hay sincronización automática entre dispositivos. Exporta CSV y guarda los turnos importantes como respaldo.

## Dependencias externas
La interfaz original utiliza Tailwind CDN, Chart.js CDN y Google Fonts. Para cargar esas dependencias se requiere conexión a internet.
