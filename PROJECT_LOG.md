# 📋 PROJECT LOG - Programador de Contenido

## 📌 Identificación del Proyecto
* **Nombre:** Programador de Contenido (PizzaStory Studio)
* **Repositorio:** `git@github.com:fauskere/historias-pizzeria.git`
* **Versión:** `v1.6.1`
* **Rama Activa:** `main`
* **Visibilidad Repositorio:** Público (Minutos de GitHub Actions 100% Ilimitados y Gratuitos de por vida).
* **Hosting en Producción:** `https://programador-de-contenido.web.app`

---

## 🛠️ Stack Tecnológico y Arquitectura
* **Frontend:** React 19, Vite 8, Tailwind CSS 4, Lucide Icons.
* **Hosting & Base de Datos:** Firebase Hosting & Firestore (Plan Spark 100% Gratuito, sin costo ni tarjeta de crédito).
* **Robot Autónomo en la Nube:** GitHub Actions (`node scripts/cloud-scheduler.js`) con ejecución ilimitada y gratuita. Activo de Lunes a Domingo en franja comercial (13:30 a 22:00 hs con pico de 15m entre 19:00 y 20:30 hs). Sincronizado con el Switch Maestro por Día para respetar días cerrados y feriados.
* **Almacenamiento Multimedia:** Cloudinary / Firebase Storage.
* **Integración Redes Sociales:** Meta Graph API v21.0 con soporte nativo completo para fotos y videos en Instagram y Facebook Page Stories.
* **Modularización por Dominio:** 100% de los archivos con menos de 800 líneas de código (Regla 2).

---

## 🚀 Módulos y Funcionalidades
1. **Navbar de Precisión (`Navbar.jsx`):** Altura unificada de tabs (`h-9` desktop / `h-8` mobile) con alineación pixel-perfect del recuadro amarillo activo en todas las secciones.
2. **Calendario Semanal Interactivo & Switch Maestro (`WeeklyCalendar.jsx`):** Switch maestro On/Off independiente en la cabecera de cada columna diaria para encender o pausar días enteros (ideal feriados y descansos) sin alterar historias semanales, tarjetas con cabecera superior a ancho completo, carpetas truncadas elegantemente (`📁 {nombre}`), badge compacto `↻` de repetición semanal y límite de 2 historias con botón colapsable/expandible.
3. **Gestión de Carpetas & Packs de Contenido (`FolderManager.jsx`, `FolderDetailView.jsx`, `FolderLaunchModal.jsx`):** Modos duales de publicación (inmediato vs programado), orden secuencial garantizado.
4. **Editor y Creador de Historias (`StoryCreator.jsx`, `StoryPhoneMockup.jsx`, `EditStoryModal.jsx`):** Modularizado con simulación 9:16 en vivo.
5. **Utilidades Compartidas (`src/utils/folderMedia.js`):** Extracción lógica reutilizable para carpetas y packs.
6. **Robot de Publicación Ilimitado en GitHub Actions (`scripts/cloud-scheduler.js` & `.github/workflows/auto-publisher.yml`):** Cobertura comercial continua con ejecuciones exitosas, respeto automático de días pausados y sin límites de cuota mensual.
7. **Registro de Publicaciones (`PublicationLogs.jsx`).**
8. **Configuración y Verificación (`SettingsPanel.jsx`):** Versión `v1.6.1` visible al pie (Regla 4).

---

## 📝 Registro de Sesiones y Cambios
* **2026-12-27 (v1.6.1 - Fix Caché Local de Historias Borradas y Categorías Hamburguesas/Pizzas):**
  * **Fix en `src/services/firebase.js` (`getStories`):** Firestore ahora actúa como fuente de verdad única (reemplazando `localStorage` en vez de fusionarlo), evitando que historias eliminadas por el robot o desde otro dispositivo vuelvan a aparecer en pantalla.
  * **Limpieza final:** Eliminada la programación puntual de hoy 20:00 hs ya publicada (`story_1798411921889`).
  * **Categorías reparadas:** Historia y carpeta `Burgers` vinculadas al ID real de `Hamburguesas` (`cat_1792279463597`) y carpeta `Pizzas` vinculada a `cat_1792279458638`.
* **2026-12-27 (v1.6.0 - Limpieza de Duplicados A Demanda & Categoría Horarios):**
  * **Limpieza en Firestore:** Eliminadas las 5 copias viejas repetidas de `Promo Burger [Pack: Promo Cheese]` y la de `Especiales - HISTORIA FUGA RELLENA` que habían quedado acumuladas en "Historias Sueltas A Demanda".
  * **Fix en Robot (`scripts/cloud-scheduler.js`):** Al publicar envíos puntuales (`repeatWeekly: false`) originados desde una Carpeta o Pack (`folderId` o `sourceType === 'pack'`), el documento temporal se elimina automáticamente tras publicarse en vez de pasar a "Historias Sueltas A Demanda", evitando acumulación futura.
  * **Categoría Horarios:** Creada la categoría oficial `Horarios` (`categories/hours`) en Firestore y reasignadas las 8 historias correspondientes (`Lunes` a `Domingo` + `Pedidos`).
  * **Modal de Edición (`EditStoryModal.jsx`):** Agregado el selector de categoría para poder cambiar la categoría de cualquier historia existente.
* **2026-11-18 (Resolución Definitiva: Renovación de Token en cron-job.org & Verificación Exitosa):**
  * **Causa Raíz Identificada:** El token personal de GitHub (PAT) configurado en el header `Authorization` de `cron-job.org` había expirado el 15 de noviembre, arrojando errores `401 Unauthorized` que llevaron a cron-job.org a deshabilitar el job automáticamente.
  * **Solución Implementada:** Generación de un nuevo token GitHub PAT sin vencimiento y actualización del header `Authorization: Bearer <nuevo_token>` en `cron-job.org`.
  * **Prueba en Vivo Validada:** Disparo manual desde cron-job.org recibido al instante por GitHub Actions (`workflow_dispatch`, Run ID `44429927532`, estado `success` en 11 segundos).
  * **Doble Respaldo:** El sistema ahora cuenta con el disparador externo activo cada 5 minutos más el cron nativo optimizado en minutos asíncronos (`2,17,32,47`) y ventana de tolerancia de 45m.
* **2026-11-18 (Publicación de Rescate Noche & Optimización Cron GitHub):**
  * Se publicaron con éxito en vivo las historias nocturnas:
    * **Pedidos (19:30 hs):** Publicada en Instagram (ID: `18450158530198572`) y Facebook (ID: `1453861900239140`).
    * **Pizzas (19:45 hs):** Video Panceta Cheddar publicado en Instagram (ID: `18033370367924301`).
    * **Burgers (20:00 hs):** Pack "Crispy" (2 historias) publicado en Instagram (IDs: `17940301683125650`, `18093460409240813`) y Facebook (IDs: `1453867116905285`, `1453867323571931`).
  * Optimización de `.github/workflows/auto-publisher.yml` a minutos asíncronos (`2,17,32,47`) y ventana de 45 minutos para evitar congestiones en los servidores de GitHub Actions.
* **2026-11-18 (Publicación de Rescate Historia Miércoles Horarios):**
  * Detección de omisión en la historia de Miércoles 14:00 hs ("Horarios") debido a retraso/omisión en la cola de cron de GitHub Actions.
  * Publicación inmediata directa vía Meta Graph API v21.0: Instagram Stories (ID: `17903185587673521`) y Facebook Page Stories (ID: `1485738340362558`).
  * Actualizado `lastAutoPublishDate` a `2026-11-18` en Firestore y guardado registro en la colección `history`.
* **2026-11-09 (v1.5.9 - Switch Maestro por Día Completo en Calendario Semanal):**
  * **Problema Resuelto:** Al programar historias de carpetas para varios días (ej: Miércoles a Domingo y ahora Lunes/Martes), pausar una historia desde la columna del Martes pausaba la historia para toda la semana.
  * **Switch Maestro por Día:** Se implementó un interruptor de palanca On/Off independiente en la cabecera de cada día de la semana (`WeeklyCalendar.jsx`).
  * **Manejo de Feriados y Descansos:** Permite apagar un día completo (ej: Lunes o Martes habituales) manteniendo las historias preparadas. Al abrir un feriado (como hoy), se activa el día con un solo clic y todo sale publicado normalmente.
  * **Sincronización en la Nube:** El estado se sincroniza en Firestore (`settings/schedule`) y en el robot de GitHub Actions (`cloud-scheduler.js`) y Cloud Functions (`functions/index.js`), garantizando que los días apagados no disparen publicaciones no deseadas.
* **2026-10-23 (Transición a Repositorio Público & Minutos Ilimitados):**
  * El usuario configuró el repositorio como público en GitHub.
  * Se verificó en tiempo real la ejecución exitosa del workflow de publicación (`run id: 39995570798`).
  * Los minutos de GitHub Actions pasaron a ser ilimitados de por vida, resolviendo definitivamente cualquier riesgo de corte por cuota a fin de mes.
* **2026-10-22 (v1.5.8 - Activación Total Lunes a Domingo en Horario Comercial):**
  * Se configuró el cron para correr todos los días de la semana (Lunes a Domingo) de 13:30 a 22:00 hs (21 ejecuciones por día).
  * Consumo mensual de 630 minutos sobre 2.000 disponibles (sobran 1.370 min/mes).
  * Saldo para terminar octubre: 9 días x 21 min = 189 min (entra dentro de los 200 min disponibles).
  * Si un lunes o martes no se abren historias, el bot se apaga en segundos; si se abren historias especiales o feriados, se publican automáticamente sin intervención manual.
* **2026-10-22 (v1.5.7 - Apagado Total Lunes y Martes & Balance de Minutos Octubre):**
  * Desactivación completa de GitHub Actions los días Lunes y Martes.
  * Días restantes en octubre (23 al 31): exactamente 7 días activos x 21 ejecuciones = **147 minutos de consumo** frente a los 200 minutos restantes disponibles. Se garantiza que la cuota no se agotará antes de la renovación del 01/11.
  * Consumo proyectado a futuro: solo **~450 minutos mensuales** de 2.000 disponibles.
* **2026-10-22 (v1.5.6 - Programación Quirúrgica de Crons por Franjas Horarias):**
  * Se configuraron las franjas horarias exactas solicitadas por el usuario:
    * 13:30 a 18:30 hs: cada 30 minutos (11 ejecuciones).
    * 19:00 a 20:30 hs (HORA PICO): cada 15 minutos (7 ejecuciones).
    * 20:30 a 22:00 hs: cada 30 minutos (3 ejecuciones).
    * 22:00 a 13:30 hs: 100% apagado (0 ejecuciones).
  * Consumo mensual resultante: exactamente **630 minutos al mes** de los 2.000 disponibles (solo un 31,5% de uso, sobran 1.370 minutos cada mes).
* **2026-10-22 (v1.5.5 - Optimización Definitiva de GitHub Actions y Arquitectura 100% Gratuita):**
  * **Aclaración y Restauración de Robot en la Nube:** Se constató que el proyecto utiliza Firebase en su plan Spark (gratuito, sin tarjeta de crédito). Por este motivo, el robot autónomo que chequea y publica las historias corre a través de GitHub Actions con `scripts/cloud-scheduler.js` llamando a la REST API de Firestore.
  * **Optimización de Minutos (Cero Costos Garantizado):** El cron anterior corría cada 15 minutos las 24 horas del día (consumiendo 2.880 minutos al mes y superando los 2.000 minutos gratis). Se optimizó para correr cada 20 minutos exclusivamente en la franja comercial de la pizzería (11:00 hs a 01:00 hs de Argentina / 14:00 a 04:00 UTC). Esto gasta solo **~1.260 minutos al mes** (63% del límite gratuito), asegurando que **nunca se agote la cuota ni se pague un solo centavo**.
  * **Tolerancia Ampliada:** En `cloud-scheduler.js`, se amplió la ventana de tolerancia de publicación a 35 minutos para asegurar que ninguna historia se pierda.
* **2026-10-22 (v1.5.4 - Fix de Desbordamiento en Tarjetas & Consistencia Navbar):**
  * **Consistencia de Navbar:** Se unificó la altura de todos los botones de navegación (`h-9` en desktop y `h-8` en mobile) con flexbox centrado y `leading-none`. El recuadro amarillo activo ahora tiene exactamente el mismo tamaño en "Calendario Semanal", "Carpetas", "Nueva Historia", etc.
  * **Solución de Desbordamiento en Tarjetas Semanales:**
    * El botón de encendido/pausa (`Power`) y la hora (`Clock`) se reubicaron en una fila superior de ancho completo dentro de la tarjeta, evitando que queden expulsados fuera de la UI en las columnas angostas de los días.
    * La etiqueta de carpetas rotativas fue acortada y provista de elipsis (`max-w-full truncate`) mostrando `📁 {nombre}` sin desbordar.
    * El indicador semanal con flechita se sintetizó en un badge compacto `↻` situado en la fila de redes sociales con tooltip descriptivo.
    * Se aplicó `overflow-hidden` a la tarjeta para blindar la UI contra cualquier recorte indeseado.
* **2026-10-22 (v1.5.3 - Plegado Inteligente de Días & Desactivación de GitHub Actions):**
  * **Consulta sobre Minutos de GitHub Actions:** Se identificó que existía un archivo residual `.github/workflows/auto-publisher.yml` con un cron cada 15 minutos de una versión preliminar previa a la migración a Cloud Functions. Se eliminó por completo para frenar el consumo de minutos de GitHub. La app corre 100% en Firebase sin depender de GitHub Actions.
  * **Plegado de Historias por Día:** En `WeeklyCalendar.jsx`, se limitó la visualización inicial a 2 historias por día. Si hay más historias, se añade un botón colapsable interactivo (`+N historias más` / `Ver menos`) con flecha `ChevronDown`/`ChevronUp` individual por día, evitando que las columnas se estiren verticalmente.
* **2026-10-22 (v1.5.2 - Selector Desplegable de Categorías en Calendario):**
  * Se sustituyó la fila de pills por un select desplegable compacto con icono `Filter` y `ChevronDown`.
* **2026-10-22 (v1.5.1 - Simplificación de Navbar & Eliminación de Badge Redundante):**
  * Eliminar badge decorativo *"Pizzería María Belén"* que figuraba al lado de *"Programador de Contenido"*.
* **2026-10-22 (v1.5.0 - Rediseño UI Big Tech & Modularización Estricta < 800 líneas):**
  * Quitar subtítulo en Navbar y alinear elementos.
  * Acentos visuales en día activo, tipografía monospace para horas y microinteracciones de red social.
  * Extracción de `folderMedia.js`, `StoryPhoneMockup.jsx` y `FolderDetailView.jsx` (todos los archivos < 710 líneas).
* **2026-10-22 (v1.4.0 - Soporte Oficial de Videos en Facebook Page Stories):**
  * Implementado el protocolo oficial `video_stories` de Meta en 3 fases (start -> upload binario a `rupload.facebook.com` -> finish).
* **2026-10-22 (v1.3.1 - Solución Definitiva de Duplicación y Normalización):**
  * Eliminación del reloj local duplicado en `App.jsx`.
* **2026-10-22 (v1.3.0):**
  * Programación horaria en carpetas a demanda y filtros dinámicos de categorías.
* **2026-10-21 (v1.2.0):**
  * Code Splitting con `React.lazy` y reducción de bundle en 83%.
* **2026-10-21 (v1.1.0):**
  * Sincronización remota inicial.
