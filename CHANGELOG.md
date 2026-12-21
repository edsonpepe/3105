# Historial de cambios (Changelog) — 3105

Aquí se registran todas las versiones públicas, mejoras y su estado actual de disponibilidad.

---

## [v2.1-r2] — 2026-12-20 · Estado: DISPONIBLE (Último Release)

### Mejoras de esta actualización

- **Pantalla de preparación e indexación al abrir la IPA (4 idiomas):** muestra progreso real (`2% – 100%`) y cada etapa en el idioma elegido (*Español*, *English*, *Tiếng Việt* o *简体中文*) mientras conecta el motor, lee `LaunchServices` e indexa contenedores, con selector directo de Carrier si hace falta.
- **Mini-caché persistente en Rust y rutas compartidas:** almacenamiento oculto (`<= 192 KB` con desalojo LRU en `routes_v1.bin`) que recuerda las rutas resueltas entre reinicios y las comparte al instante entre distintos parches que apuntan a la misma app.
- **Eliminación de esperas de minutos al aplicar parches:** búsqueda directa (`LSApplicationProxy`, catálogo del sistema, `WQLS`), inferencia por `Saved Application State` y `Preferences` para tus parches desde el arranque, coalescencia `SingleFlight`, caché de árboles cubiertos por `hotd0g` (`tree-cache`), prioridad a `worse_query` tras timeouts XPC y límites anti-bloqueo en `pathleak` y respaldo.
- **Registro de tiempos en milisegundos:** medición detallada de arranque e inyección visible en *Logs*.

---

## [v2.1] — 2026-12-20 · Lanzamiento inicial

### Novedades principales

- **Motor híbrido `hotd0g + worse_query`:** soporte completo desde **iOS 15.0 hasta iOS 27.3 RC y posteriores**, con selección automática del método óptimo según la versión de iOS.
- **Aplicación 100% en Español por defecto:** localización integral en *Español*, *English*, *Tiếng Việt* y *简体中文*.
- **Nuevo identificador `com.parrotsecurity.3105` (Parrot Security):** compatibilidad directa con `eSign`, `Feather`, `SideStore`, `AltStore`, `Sideloadly` y `TrollStore` sin requerir `MobileHouseArrest`.
- **Soporte ampliado sin exclusiones:** iOS 15, iOS 16, todo iOS 17, todo iOS 18, iOS 26 y iOS 27 (`27.0 – 27.3 RC+`).
- **Carrier automático y manual:** detección automática en iCloud Drive y selector manual desde *Ajustes* para iOS 27.3+.
- **Seguridad multicapa Parrot Security:** protección de integridad y verificación obligatoria de versión activa con `proxyos.xyz`.

---

## [v2.0 y anteriores] · Estado: NO DISPONIBLE (Descontinuadas)

- Las versiones anteriores a `v2.1` han quedado desactivadas y reemplazadas por la edición oficial de **Parrot Security**. Descarga siempre el último release desde [Releases](https://github.com/edsonpepe/3105/releases/latest).
