# Image Grabber

[English](../README.md) | [中文](README_zh.md) | Español | [Deutsch](README_de.md) | [日本語](README_ja.md) | [Français](README_fr.md)

**Image Grabber** es un descargador de imágenes gratuito para Chrome y Edge: escanea cualquier página web y descarga todas sus imágenes en lote con un clic.

> Chrome / Edge / Firefox · Manifest V3 · Sin rastreo · Interfaz de panel lateral / ventana emergente

---

## Funcionalidades

### Funcionalidades gratuitas

| Funcionalidad | Descripción |
|---------|-------------|
| 🔍 **Detección inteligente** | Escanea `<img>` (incluidos `data-src` / carga diferida), `srcset` (elige el mayor candidato), CSS `background-image` (en línea, `::before` y `::after`), `<video poster>`, `<source srcset>`, SVG `<image>` e imágenes dentro de **iframes** y **shadow roots abiertos** |
| 💎 **Detección de originales** | Encuentra originales de mayor resolución expuestos en la página (atributos `data-*` de carga diferida, enlaces de imagen principales, candidatos de `<picture>` / `srcset`) y comprueba sus dimensiones reales antes de usarlos; si no se verifica un original mayor, se usa la imagen mostrada. Se puede desactivar con el interruptor **Original** |
| 🤖 **Recopilación automática** | Recopila imágenes continuamente a medida que la página se carga (MutationObserver + idle callback) |
| 🔃 **Desplazamiento automático** | Interruptor **Desplazar** opcional (en Ajustes): antes de escanear, recorre la página (y cada iframe) hacia abajo para que carguen las imágenes de carga diferida y luego escanea. Se detiene cuando la página deja de crecer, tras 40 pasos o 60 segundos, o en cuanto desplazas, deslizas o pulsas una tecla de paginación. Desactivado por defecto |
| 📋 **Vista de cuadrícula y lista** | Alterna entre miniaturas en cuadrícula y vista de tabla compacta |
| 🔎 **Filtrado y ordenación** | Filtra por dimensiones mínimas y tipo de imagen; ordena por ancho, alto o nombre de archivo |
| 🖱️ **Entrada por clic derecho** | Haz clic derecho en la página → **Capturar las imágenes de esta página** para abrir el panel y escanear la pestaña actual al instante, sin buscar antes el icono de la barra de herramientas |
| 🖼️ **Vista previa en lightbox** | Vista previa a tamaño completo con navegación por teclado (← → Esc), descarga y copia de URL |
| 🔗 **Copiar URLs** | Copia al portapapeles las URLs de las imágenes seleccionadas (o de todas las filtradas) |
| 📥 **Descarga por lotes (máx. 10 por lote)** | Cada imagen se obtiene dentro de la página de la extensión con las cookies y el `Referer` de la página, y se entrega al motor de descargas como blob — las imágenes con protección antienlace o restringidas a sesión iniciada se guardan como el archivo real, no como una página 403. Mantén el panel abierto hasta que termine el lote |
| 📦 **Descarga ZIP** | Empaqueta el lote actual en un único `.zip` — cómodo para galerías, con la misma obtención a prueba de hotlink que un lote normal. Los lotes muy grandes se dividen automáticamente en partes numeradas (300 archivos o 300 MB por parte). Gratis, hasta el límite de 10 imágenes |
| 📊 **Informe de resultados** | Al terminar un lote, un aviso indica cuántos archivos se descargaron y cuántos fallaron |
| 💾 **Estado persistente** | Las listas de imágenes y tus marcas de «eliminado» sobreviven a las recargas de página y a los reinicios del service worker |
| 🔄 **Compatibilidad con SPA** | Detecta navegaciones reales y `pushState` / `replaceState` / `popstate`; las imágenes de la página anterior se borran y la nueva vista se re-escanea automáticamente |

### Funcionalidades Pro (requieren licencia)

| Funcionalidad | Descripción |
|---------|-------------|
| ⭐ **Selección ilimitada** | Sin límite de 10 imágenes — selecciona y descarga tantas como quieras |
| 🎯 **Selección manual** | Haz clic directamente sobre un elemento de la página para capturar su imagen (panel lateral / pestaña independiente) |
| 🔬 **Deduplicación por pHash** | El hash perceptivo detecta imágenes duplicadas/similares aunque tengan URLs distintas y conserva la de mayor resolución de cada grupo |
| 🏷️ **Plantillas de nombre** | Nombra las descargas con variables como `{name}`, `{index}`, `{date}`, `{domain}`, `{width}`, `{height}` y `{ext}` |
| 📄 **Exportación de metadatos** | Exporta las imágenes seleccionadas/filtradas como CSV o JSON, con nombre de archivo, URL, dominio, dimensiones y formato |
| 🔄 **Conversión de formato** | Convierte al descargar a JPG, PNG o WebP. GIF, SVG, AVIF y otros formatos de origen se conservan tal cual en lugar de recodificarse con pérdida |
| 🗜️ **Compresión de imágenes** | Ajusta la calidad y el ancho máximo para reducir el tamaño del archivo. Con formato **Original** y sin redimensionar, se descargan los bytes originales sin tocar |
| 🚀 **Pipeline de descarga avanzada** | Pipeline con un clic: deduplicación pHash (si está activada) → convertir/redimensionar (solo si se define un formato o un ancho máximo) → descargar |

---

## Gratis vs Pro

| | Gratis | Pro |
|---|:---:|:---:|
| Escaneo y visualización de imágenes | ✅ Ilimitado | ✅ Ilimitado |
| Copiar URLs de imágenes | ✅ | ✅ |
| Selección manual | — | ✅ |
| Plantillas de nombre de archivo | — | ✅ |
| Exportación de metadatos CSV / JSON | — | ✅ |
| Límite de descarga por lotes | 10 imágenes por lote | Ilimitado |
| Descarga básica (formato original) | ✅ | ✅ |
| ZIP del lote actual | ✅ | ✅ |
| Descargas con antienlace / sesión | ✅ | ✅ |
| Deduplicación por pHash | — | ✅ |
| Conversión de formato (a JPG / PNG / WebP) | — | ✅ |
| Compresión de imágenes | — | ✅ |
| Pipeline de descarga avanzada | — | ✅ |

---

## Vista previa

<p align="center">
  <img src="../screenshots/01-sidepanel.png" alt="Interfaz de Image Grabber" >
</p>

---

## Navegadores compatibles

| Navegador | Estado |
|---------|--------|
| Google Chrome | ✅ Totalmente compatible (Panel lateral) |
| Microsoft Edge | ✅ Totalmente compatible (Panel lateral) |
| Mozilla Firefox | ✅ Totalmente compatible |
| Otros navegadores basados en Chromium | ✅ Compatible (alternativa con popup) |

> **Nota sobre Firefox:** Firefox no tiene API de panel lateral, así que la extensión se abre como **ventana emergente de la barra de herramientas**. Esa ventana contiene toda la interfaz de trabajo (vista de cuadrícula/lista, filtros, selección, descargas y ajustes) y también puede abrirse como pestaña independiente para lotes grandes; la pestaña independiente ofrece **🎯 Manual Pick** (la ventana emergente no). La versión de Firefox no solicita el permiso `sidePanel`. Mantén la ventana o la pestaña abierta durante las descargas por lotes, porque las descargas se ejecutan desde esa página.

---

## Interfaces

| Interfaz | Cómo se abre | Qué ofrece |
|---------|--------------|----------------|
| **Panel lateral** | Haz clic en el icono de la barra de herramientas (Chrome / Edge) | Interfaz completa, incluido el panel ⚙️ Configuración donde se introduce la clave de licencia, además de 🎯 **Selección manual** (Pro) |
| **Popup** | Se abre automáticamente en navegadores sin la API de panel lateral, o si el panel lateral no puede abrirse | Navegación en cuadrícula/lista, filtros, selección y descargas (incluye ajustes Pro; sin selección manual) |
| **Pestaña independiente** | Se abre automáticamente como alternativa cuando el panel lateral no puede usarse | Navegación en cuadrícula, filtros, selección, descargas y 🎯 Selección manual (Pro) |

---

## Instalación

| Tienda | Enlace |
|---|---|
| Chrome Web Store | [Instalar en Chrome](https://chromewebstore.google.com/detail/chahehfnmhgnekhnnlmnganffejjaocc) |
| Complementos de Microsoft Edge | [Instalar en Edge](https://microsoftedge.microsoft.com/addons/detail/peiilcogdklfmnlioikcmdkgmnlpobke) |
| Complementos de Firefox (AMO) | [Instalar para Firefox](https://addons.mozilla.org/firefox/addon/vkt-image-grabber/) |

> Instale solo desde las tiendas oficiales de arriba; evite sitios de descarga de terceros.

---

## Uso

1. **Navega por cualquier página web** — El script de contenido recopila imágenes de la página actual
2. **Abre el panel** — Haz clic en el icono de Image Grabber para abrir el panel lateral, o haz clic derecho en la página → **Capturar las imágenes de esta página**
3. **Activa Auto** — Alterna "Auto" para recopilar imágenes continuamente mientras la página se carga
4. **O haz clic en Escanear** — Lanza manualmente un escaneo completo de la página. Con **Desplazar** activado, la página primero se desplaza hacia abajo para que carguen las imágenes de carga diferida y luego se escanea
5. **Filtra** — Establece ancho/alto mínimo, selecciona el tipo de imagen y elige el orden
6. **Cambia de vista** — Alterna entre cuadrícula (▦) y lista (☰)
7. **Selecciona** — Haz clic en las imágenes para seleccionar (hasta 10 para usuarios gratuitos)
8. **Vista previa** — Haz clic en cualquier imagen para abrir el lightbox
9. **Copia** — Usa el botón de copiar para poner las URLs de las imágenes seleccionadas en el portapapeles
10. **Descarga** — Haz clic en ⬇️ para la descarga básica, en 📦 para guardar el lote como ZIP, o en ⭐ para la descarga avanzada (premium). Un aviso informa de cuántos archivos se descargaron y cuántos fallaron. Las descargas las realiza la página del panel, así que mantenlo abierto hasta que termine el lote. Los lotes grandes en ZIP se dividen automáticamente en partes numeradas

### Descarga avanzada (Pro)

1. Obtén tu clave de licencia en [annmax1983.com](https://annmax1983.com/checkout?plugin=imagegrabber)
2. Abre Configuración (⚙️ icono de engranaje) → introduce tu clave de licencia
3. Configura el formato de salida, la calidad y las opciones de deduplicación
4. Selecciona las imágenes y haz clic en el botón ⭐ Descarga avanzada
5. El pipeline hará: deduplicar (si está activado) → convertir/redimensionar (solo si elegiste un formato o un ancho máximo) → descargar

Los destinos de conversión se limitan a JPG, PNG y WebP. GIF, SVG, AVIF, BMP y otros formatos se descargan en su formato original (se informan como degradados si solicitaste conversión). Elegir **Original** sin ancho máximo descarga los bytes de origen sin recodificar, independientemente del control de calidad.

---

## Privacidad

- Permisos requeridos: `storage`, `downloads`, `declarativeNetRequest` y `contextMenus` (`sidePanel` solo en Chrome / Edge; Firefox no lo solicita y usa una ventana emergente de la barra de herramientas)
- `contextMenus` solo añade la entrada del menú contextual; a través de ella no se lee ningún contenido de la página
- Se requiere el permiso de host `<all_urls>` para detectar y descargar imágenes alojadas en cualquier dominio
- `declarativeNetRequest` se usa únicamente para establecer la cabecera `Referer`. La regla está activa mientras un panel muestra imágenes de una pestaña (para que las vistas previas carguen en sitios con protección antienlace) y durante un lote de descargas (para que el archivo guardado sea la imagen real, no un marcador de error). Se limita a los dominios de imagen que aparecen en pantalla y se retira al cerrar el panel, cambiar de pestaña o navegar.
- Mientras la regla está activa se aplica a las peticiones a esos dominios de imagen, no solo a las peticiones de la extensión: una petición de la página a ese mismo dominio durante un lote también llevará el `Referer` de la página. La regla es de sesión y por dominio; no reescribe cabeceras de forma permanente
- La navegación SPA se detecta localmente comparando `location.href`. No se lee, registra ni envía ningún historial de navegación
- La detección de originales sondea las URLs candidatas localmente con cargas de imagen temporales; esas peticiones van directamente al host de la imagen (el mismo host que ya sirve las imágenes de la página). Solo se leen dimensiones: no se sube ni se almacena contenido de imágenes, y los resultados verificados permanecen en el almacenamiento local. Se puede desactivar con el interruptor **Original**
- Todo el procesamiento de imágenes se ejecuta **localmente** en tu navegador — sin subida de datos externos
- Sin analíticas, sin rastreo de usuarios, ni recopilación remota de datos
- Los datos de imágenes se almacenan solo en el almacenamiento local de tu navegador
- La validación de licencia envía la clave de licencia, un identificador de instalación aleatorio y metadatos básicos del navegador; nunca tus imágenes, el contenido de las páginas ni el historial

---

## Aviso de derechos de autor

Esta extensión solo proporciona capacidades de visualización y descarga local de recursos de imagen para la organización personal sin conexión y referencia del usuario. Todas las imágenes, ilustraciones y materiales gráficos de las páginas web están protegidos por las leyes de derechos de autor y propiedad intelectual. Los usuarios no deberían utilizar las imágenes descargadas por lotes para producción comercial, reimpresión no autorizada, distribución secundaria, extracción masiva u otros comportamientos infractores. Toda responsabilidad civil y legal derivada del uso indebido recaerá exclusivamente sobre el usuario.

## Recordatorio sobre rastreo web

No uses esta herramienta para capturar masivamente recursos de imagen de sitios web con protección de derechos de autor, mecanismos anti-rastreo o restricciones claras de uso de contenido. Respeta las reglas de acceso del sitio web y las leyes locales al escanear imágenes de páginas.

---

## Aviso sobre el código fuente

> ⚠️ **Este repositorio es solo para presentar el proyecto: el código fuente completo no se publica aquí.** Solo contiene la documentación de uso, las notas de versión y la información de soporte de la extensión.

> 📥 **Descárgala e instálala únicamente desde las tiendas oficiales de navegadores:** Chrome Web Store · Microsoft Edge Add-ons · Complementos de Firefox (AMO). Desde aquí no se distribuye ningún instalador sin conexión.

---

## Licencia

Copyright © 2026 Image Grabber. Todos los derechos reservados.

Este software es propietario y de código cerrado. Sin autorización previa por escrito del autor, queda estrictamente prohibido descompilar, aplicar ingeniería inversa, crackear, modificar, reempaquetar, redistribuir o revender el programa (total o parcialmente).

---

## ❤️ Apoya al desarrollador

Si Image Grabber te resulta útil, ¡invítame a un café!

**[👉 Haz clic aquí para apoyar](https://ko-fi.com/annmax?ref=imagegrabber)**

---

## Enlaces

- **Sitio oficial:** https://annmax1983.com/
- **Esta extensión:** https://annmax1983.com/extensions/imagegrabber
- **Privacidad:** https://annmax1983.com/privacy
- **Contacto:** support@annmax1983.com
