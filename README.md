<h1 align="center">3105 — Parrot Security Edition</h1>

<p align="center">
  <strong>Centro de utilidades, gestor de contenedores, parches, temas y personalización avanzada para iOS (sin Jailbreak).</strong><br>
  Desarrollado y mantenido por <a href="https://proxyos.xyz"><strong>Parrot Security</strong></a>
</p>

<p align="center">
  <a href="https://github.com/edsonpepe/3105/releases/latest"><img alt="Estado" src="https://img.shields.io/badge/estado-DISPONIBLE-16A34A?style=flat-square"></a>
  <a href="https://github.com/edsonpepe/3105/releases/latest"><img alt="Versión" src="https://img.shields.io/badge/release-v2.1--r2-E6753A?style=flat-square"></a>
  <img alt="iOS" src="https://img.shields.io/badge/iOS-15.0%20–%2027.3%20RC%2B-111827?style=flat-square">
  <img alt="Motor" src="https://img.shields.io/badge/motor-hotd0g%20%2B%20worse__query-E6753A?style=flat-square">
  <img alt="Idioma" src="https://img.shields.io/badge/idioma-Español%20%7C%20EN%20%7C%20VI%20%7C%20中文-2563EB?style=flat-square">
</p>

<p align="center">
  <a href="https://github.com/edsonpepe/3105/releases/latest"><strong>Descargar IPA (v2.1)</strong></a> ·
  <a href="#para-qué-sirve-3105">¿Para qué sirve?</a> ·
  <a href="#mejoras-de-la-versión-21">Mejoras v2.1</a> ·
  <a href="#disponibilidad-y-versiones-de-ios-compatibles">Versiones compatibles</a> ·
  <a href="#instalación">Instalación</a> ·
  <a href="CHANGELOG.md">Historial de cambios</a> ·
  <a href="https://proxyos.xyz">Sitio oficial</a>
</p>

---

> [!IMPORTANT]
> **Repositorio oficial de distribución y comunicados (sin código fuente):** Este repositorio contiene únicamente la documentación pública, el estado de disponibilidad de versiones y las descargas oficiales (`.ipa`) en la sección **[Releases](https://github.com/edsonpepe/3105/releases)**.

## Estado actual de disponibilidad

| Canal / Versión | Estado | Acción requerida |
| --- | --- | --- |
| **3105 `v2.1` (Actualización de rendimiento)** | **DISPONIBLE Y ACTIVA** | [Descargar `3105-unsigned.ipa` (Último Release)](https://github.com/edsonpepe/3105/releases/latest) |
| Versiones `<= 2.0` | **NO DISPONIBLES (Descontinuadas)** | Actualizar obligatoriamente a **`v2.1`** |

*3105 cuenta con verificación remota de versión activa con **proxyos.xyz**. Cuando una versión anterior pasa a estado **No disponible**, la aplicación se cierra de forma automática para asegurar que todos los usuarios utilicen siempre la última compilación oficial estable.*

---

## ¿Para qué sirve 3105?

**3105** es una herramienta integral para dispositivos iPhone y iPad que permite gestionar archivos de aplicaciones, aplicar modificaciones portables y personalizar funciones del sistema **sin necesidad de jailbreak**:

1. **Editor de capacidades del sistema (MobileGestalt):**
   Permite consultar y ajustar capacidades avanzadas del dispositivo de manera controlada con respaldo previo.
2. **Explorador completo de aplicaciones, contenedores y App Groups:**
   Navega por los datos de tus aplicaciones instaladas con soporte para pestañas múltiples, favoritos, búsqueda rápida, vista previa de texto/imágenes, editor de archivos `.plist`, compresión/extracción `.zip`, importación, exportación y reemplazo seguro de archivos.
3. **Gestor de parches portables (`.3105`) y Mercado de repositorios:**
   Añade fuentes de paquetes, descarga e instala modificaciones listas para usar o crea tus propios proyectos `.3105` con restauración limpia de los archivos originales en un toque y protección opcional con contraseña.
4. **Personalización visual (PosterBoard y Dialer):**
   Instala fondos animados y colecciones `.tendies` para la pantalla de bloqueo (`PosterBoard`, iOS 16+) y temas `.3105pass` para el teclado telefónico, con registro de recuperación para restablecer valores originales.
5. **Limpiador seguro de almacenamiento por aplicación:**
   Analiza y libera espacio eliminando únicamente archivos temporales (`Library/Caches` y `tmp`) sin tocar tus documentos, cuentas ni llavero (`Keychain`).

---

## Mejoras de la versión 2.1

- **Nuevo motor híbrido `hotd0g + worse_query`:** acceso unificado, rápido y estable a contenedores de aplicaciones y grupos compartidos desde **iOS 15.0 hasta iOS 27.3 RC+**.
- **Sistema completo en Español por defecto:** toda la aplicación (bienvenida, explorador, parches, repositorios, limpiador, fondos, alertas y ajustes) está traducida al **Español** como idioma principal, manteniendo selector integrado para *Español*, *English*, *Tiếng Việt* y *简体中文*.
- **Compatible con cualquier firma y certificado (`com.parrotsecurity.3105`):** ya **no es obligatorio** usar el identificador `com.apple.mobile.MobileHouseArrest`. Puedes firmar e instalar el IPA con cualquier certificado o herramienta moderna.
- **Resolución avanzada de nombres de apps en iOS 26 y iOS 27:** identificación automática de aplicaciones y rutas incluso en compilaciones recientes donde el catálogo tradicional del sistema está restringido.
- **Carrier automático de iCloud Drive + modo manual en 1 toque:** configuración transparente al iniciar y botón en *Ajustes* para seleccionar un archivo Carrier desde *Archivos* en dispositivos con iOS 27.3+ sin iCloud Drive activo.
- **Soporte completo para iOS 15 y iOS 16 + Kernel Exploit opcional para todo iOS 17 y 18:** interfaz adaptada desde iOS 15.0 y soporte manual sin exclusiones de subversión.
- **Blindaje de seguridad Parrot Security:** protección multicapa de integridad y sincronización directa de estado de versión con `proxyos.xyz`.
- **Inyección acelerada y búsqueda directa por ID de app + caché en Rust:** resolución inmediata del contenedor destino (`LSApplicationProxy`, catálogo del sistema, coalescencia `SingleFlight` y escaneo paralelo ordenado con límites anti-bloqueo), guardada de forma invisible y acotada en Rust para reabrir la IPA al instante y compartir rutas entre distintos parches que apuntan al mismo juego o aplicación.
- **Pantalla inicial de preparación e indexación en vivo:** al iniciar la app, **3105** muestra el progreso real (`2% – 100%`) mientras conecta el motor, lee `LaunchServices` e indexa todas las aplicaciones en tu idioma elegido (*Español*, *English*, *Tiếng Việt* o *简体中文*), con selector directo de Carrier si tu versión de iOS lo requiere.

---

## Disponibilidad y versiones de iOS compatibles

**3105 v2.1** está disponible para **todas las versiones desde iOS 15.0 en adelante**, sin excluir sub-versiones intermedias:

| Sistema | Versiones disponibles | Motor / Modo | Estado |
| --- | --- | --- | --- |
| **iOS 15** | `15.0` – `15.x` (todas) | `hotd0g + worse_query` | Disponible |
| **iOS 16** | `16.0` – `16.x` (todas) | `hotd0g + worse_query` | Disponible |
| **iOS 17** | `17.0` – `17.x` (todo iOS 17) | `hotd0g + worse_query` *(+ Kernel Exploit manual opcional)* | Disponible |
| **iOS 18** | `18.0` – `18.x` (todo iOS 18) | `hotd0g + worse_query` *(+ Kernel Exploit manual opcional)* | Disponible |
| **iOS 26** | `26.0` – `26.x` (todo iOS 26) | `hotd0g + worse_query` | Disponible |
| **iOS 27** | `27.0` – `27.3 RC` y posteriores | `hotd0g + worse_query` (`<= 27.2`) / `hotd0g` (`27.3+`) | Disponible |

---

## Instalación

1. Ve a la sección **[Releases](https://github.com/edsonpepe/3105/releases/latest)** y descarga el archivo **`3105-unsigned.ipa`**.
2. Firma e instala el `.ipa` en tu iPhone o iPad utilizando tu método preferido:
   - **Certificados de desarrollador o empresariales:** `eSign`, `Feather`, `Scarlet`, `GBox`.
   - **Sideload con Apple ID personal:** `SideStore`, `AltStore`, `Sideloadly`.
   - **Instalación directa (dispositivos compatibles):** `TrollStore`.
3. Abre **3105** (se iniciará directamente en **Español** con el modo **Automático** activado).
4. *(Solo en iOS 27.3+)* Mantén activo **iCloud Drive** o abre **Ajustes → Seleccionar archivo Carrier** y elige cualquier archivo dentro de *Archivos / iCloud Drive* una sola vez.

### Verificación del paquete oficial (`v2.1`)

- **Archivo:** `3105-unsigned.ipa`
- **Bundle ID:** `com.parrotsecurity.3105`
- **Versión:** `2.1` (`MinimumOSVersion: 15.0`, `arm64`)
- **Tamaño:** `3,504,430` bytes (`~3.34 MB`)
- **SHA-256:** `17b8ef6ef4c2ce23311432195c2c61af3cd011e6b609aab7a8511915dfbb4993`

---

## Aviso legal y seguridad

**© Parrot Security — [proxyos.xyz](https://proxyos.xyz)**

- Realiza siempre una copia de seguridad de tu dispositivo antes de modificar archivos de contenedores o parámetros del sistema, y utiliza esta herramienta únicamente en dispositivos de tu propiedad.
- **Protección anti-manipulación:** Es ilegal y queda estrictamente prohibido realizar ingeniería inversa, descompilar, desensamblar, interceptar tráfico, inyectar librerías o modificar el sistema de verificación remota y bloqueo obligatorio de versiones verificado con `proxyos.xyz` (DMCA / OMPI).
