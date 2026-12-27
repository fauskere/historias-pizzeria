# Sesión: 2026-12-27 - Limpieza de Duplicados A Demanda y Categoría Horarios (v1.6.0)

## 1. Problema Detectado
- En "Historias Sueltas A Demanda" aparecían 5 copias repetidas de `Promo Burger [Pack: Promo Cheese]` (y 1 de `Especiales - HISTORIA FUGA RELLENA`).
- **Causa:** Cada vez que se programaba un pack/foto de carpeta para un día puntual (`repeatWeekly: false`), el robot (`scripts/cloud-scheduler.js`) al publicarla vaciaba sus `days` y la dejaba en Firestore, haciendo que apareciera en "Historias Sueltas A Demanda".
- Además, la colección `categories` en Firestore no tenía la categoría `Horarios`, por lo que al crear/editar historias diarias (`Lunes`, `Martes`, `Domingo`, `Pedidos`) quedaban asignadas a `Especiales`.

## 2. Cambios Realizados
1. **Firestore:**
   - Eliminados los 6 documentos duplicados viejos sin días (`story_1794172093724`, `story_1796682220944`, `story_1797029072575`, `story_1797195781350`, `story_1797628210537`, `story_1795304423700`), preservando intacta la programación activa de hoy domingo (`story_1798411921889`).
   - Creada la categoría `categories/hours` con nombre `Horarios`.
   - Reasignadas las 8 historias (`Lunes`, `Martes`, `Miercoles`, `Jueves`, `Viernes`, `Sabado`, `Domingo` y `Pedidos`) a la categoría `Horarios` (`hours`, color `#00E096`).
2. **Robot (`scripts/cloud-scheduler.js`):**
   - `markStoryPublished` ahora elimina automáticamente el documento temporal cuando es un envío puntual (`repeatWeekly === false`) proveniente de una carpeta o pack (`folderId` presente o `sourceType === 'pack'`).
3. **Interfaz (`EditStoryModal.jsx`, `StoryCreator.jsx`, `SettingsPanel.jsx`, `package.json`):**
   - Agregado selector de categoría en `EditStoryModal.jsx`.
   - Color verde `#00E096` para la categoría `Horarios`.
   - Versión actualizada a `v1.6.0` y desplegada en Firebase Hosting.
