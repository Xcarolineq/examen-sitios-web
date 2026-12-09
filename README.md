# Examen Final · Construyo el home de mi sitio — Nora Fotografía Felina

---

## 🔗 1. Enlaces directos del proyecto

- **Sitio web en producción:** https://caroline207.ct.ws/
- **Repositorio público en GitHub:** https://github.com/caroline207/examen-sitios-web *(ajustar si tu usuario es distinto)*
- **Prototipo de diseño en Stitch:** https://stitch.google.com/projects/6943867892274357012
- **Auditoría Lighthouse / PageSpeed Insights (Producción):** [https://pagespeed.web.dev/analysis/https-caroline207-ct-ws/jmepbisid6tw4b7s8nbvlv?form_factor=desktop]
- **Copia de seguridad completa (`.wpress` - All-in-One WP Migration, 432 MB):** [https://drive.google.com/file/d/1fz8Y_d3HS3NcZR3NNqIOZFAAAJg8Plcg/view?usp=drivesdk]

---

## 🐱 2. Sobre el emprendimiento y estructura del sitio

**Nora Fotografía Felina** es un emprendimiento dedicado a sesiones fotográficas profesionales a domicilio, retratos artísticos de gatos y cuadros personalizados en Viña del Mar, Chile. El sitio busca transmitir calma, cercanía y confianza a los tutores de mascotas mediante una identidad visual en tonos verde oliva, salvia y crema.

- **Arquitectura del sitio:** Página de inicio enfocada en la identidad de marca (*"Cuenta tu historia"*), sección de **Blog** con historia real (*"El comienzo"*), página **Nosotros**, formulario de contacto en **Contactame** y páginas legales de **Política de privacidad** y **Política de cookies** accesibles desde la navegación.
- **Rendimiento y SEO:** Enlaces permanentes configurados por nombre de entrada, meta descripciones configuradas con **Yoast SEO**, optimización de imágenes con **Smush** y resultados en **verde (90–100 pts)** en Lighthouse móvil.
- **Recuperación y seguridad:** Entorno estabilizado en **WordPress 7.2** en InfinityFree tras recuperación manual de caída crítica en servidor, `WP_DEBUG` desactivado (`false`) en `wp-config.php`, protección antispam con **Anti-Spam by CleanTalk**, protección de acceso con **Loginizer** y respaldo completo exportado.

---

## ⭐ 3. Decisiones técnicas y tema elegido

### Mi tema (destacado)
- **Camino elegido:** Camino 1 — Tema oficial gratuito de WordPress.
- **Nombre del tema:** Twenty Twenty-Four (tema oficial incluido y activo en WordPress 7.2).
- **Origen y enlace:** Repositorio oficial de WordPress (`https://wordpress.org/themes/twentytwentyfour/`), versión gratuita.
- **Compatibilidad:** Soporta edición completa del sitio (Full Site Editing), bloques nativos de Gutenberg, galerías de imágenes, paletas personalizadas y diseño 100% responsivo sin necesidad de constructores visuales (Elementor) ni extensiones Pro.
- **Justificación:** Elegí este tema oficial gratuito porque es extremadamente liviano y garantiza tiempos de carga rápidos incluso en un servidor gratuito como InfinityFree. Además, permite aplicar con precisión la paleta verde oliva, salvia y crema definida en mi prototipo de Stitch, asegurando una lectura cómoda en dispositivos móviles y cumpliendo nativamente con las buenas prácticas de accesibilidad y SEO exigidas en Lighthouse.

### Resolución de incidente crítico en producción y Extra para el 7,0
- **Recuperación tras caída del sitio en producción:** Durante el desarrollo, el sitio sufrió una caída crítica tras una actualización de componentes en el hosting gratuito (InfinityFree), dejando inaccesible tanto el front-end como el escritorio de WordPress. Para levantarlo manualmente, intervine directamente en los archivos del servidor a través del administrador de archivos, diagnostiqué el conflicto mediante depuración controlada, limpié los archivos corruptos de actualización, restablecí la estabilidad en **WordPress 7.2** y aseguré la configuración dejando `WP_DEBUG` desactivado (`false`) en `wp-config.php`.
- **Mejora extra implementada:** Optimización integral de rendimiento/SEO técnico (alcanzando 100/100 en SEO, Accesibilidad y Prácticas recomendadas en Lighthouse móvil) combinada con la implementación de una sección de **Blog con historia real del emprendimiento** (*"El comienzo"*) y blindaje de seguridad y respaldo completo (`.wpress`).
- **Por qué es importante para el emprendimiento:** Para un servicio de fotografía felina a domicilio, tener un sitio disponible sin caídas, seguro y rápido transmite confianza profesional a los tutores de mascotas. Además, contar la historia real de Nora junto con un posicionamiento SEO al 100% permite que el emprendimiento sea encontrado fácilmente en buscadores sin fricción técnica.

---

## 🤖 4. Bitácora de trabajo dirigido con IA (Prompts e iteraciones)

### 00 · Contexto general del proyecto
- **Prompt:** Estoy desarrollando el sitio web en WordPress para mi emprendimiento "Nora Fotografía Felina" (https://caroline207.ct.ws/), dedicado a fotografía artística y sesiones de gatos en Viña del Mar. Tengo como referencia mi prototipo en Stitch (https://stitch.google.com/projects/6943867892274357012) con paleta verde oliva y crema. Reglas estrictas: usar solo herramientas gratuitas y el editor nativo de bloques de WordPress (prohibido Elementor o plugins de pago), cuidar la legibilidad en móvil, optimizar imágenes y cumplir con todas las políticas legales reales del sitio.
- **Qué respondió la IA:** Estableció un plan de trabajo dividido en estabilidad del servidor WordPress 7.2, ajuste de contenido real sin texto de relleno, optimización SEO/Lighthouse en móvil, creación de páginas de privacidad y cookies, y respaldo completo del sitio.
- **Qué corregí o rechacé, y por qué:** Rechacé la sugerencia inicial de rehacer toda la estructura del inicio desde cero para igualar bloque por bloque el boceto de Stitch, ya que mi sitio publicado ya tenía una estructura funcional con Inicio, Blog, Nosotros y Contactame, y rehacerlo habría puesto en riesgo la estabilidad lograda en el hosting gratuito.

### 01 · Estructura del sitio, navegación y contenido real
- **Prompt:** Revisa la estructura actual de mi sitio WordPress (Inicio, Blog, Nosotros, Contactame) y ayúdame a asegurar que tenga contenido real y claro sobre Nora Fotografía Felina, sin textos de relleno ni Lorem ipsum, manteniendo una navegación limpia y responsive en celular.
- **Qué respondió la IA:** Sugirió verificar que el encabezado y menú fueran accesibles en móvil, mantener textos directos que expliquen el servicio en pocos segundos y conectar el formulario de contacto con protección antispam.
- **Qué corregí o rechacé, y por qué:** Decidí integrar los enlaces de Política de privacidad y Política de cookies directamente en la barra de navegación superior junto a Inicio, Blog, Nosotros y Contactame, en lugar de dejarlos ocultos, para garantizar acceso inmediato desde cualquier pantalla.

### 02 · Optimización de imágenes, SEO y auditoría Lighthouse
- **Prompt:** Mi sitio en producción (https://caroline207.ct.ws/) necesita pasar la auditoría de Lighthouse / PageSpeed Insights en modo móvil en verde (90 o más) en Accesibilidad, SEO, Buenas prácticas y Rendimiento, además de optimizar el peso de las fotografías de gatos.
- **Qué respondió la IA:** Indicó configurar los enlaces permanentes como "Nombre de la entrada", redactar meta descripciones únicas en Yoast SEO para cada página, comprimir las imágenes con Smush asegurando textos alternativos descriptivos y medir la URL final en PageSpeed Insights.
- **Qué corregí o rechacé, y por qué:** Al configurar Yoast SEO, inicialmente escribí la descripción en el campo "Frase clave objetivo", pero corregí el error trasladando el texto al campo "Meta descripción" en Apariencia en buscadores al notar que la vista previa de Google no la tomaba. Con ese ajuste se logró el 100/100 en SEO.

### 03 · Recuperación tras caída del sitio, páginas legales y respaldo
- **Prompt:** La página se cayó por completo en el servidor tras actualizar plugins/WordPress y muestra error crítico. Necesito levantar el sitio metiendo mano en los archivos del hosting sin perder mi contenido, dejar wp-config.php seguro, redactar una Política de privacidad y una Política de cookies verdaderas para Nora Fotografía Felina (considerando formulario de contacto, Yoast SEO, CleanTalk antispam y Loginizer), y exportar el respaldo completo.
- **Qué respondió la IA:** Me guió paso a paso para entrar al File Manager de InfinityFree, identificar los archivos bloqueados tras la actualización fallida, restaurar el acceso a WordPress 7.2, desactivar WP_DEBUG (`false`) en `wp-config.php` para no exponer errores en producción, redactar las páginas legales reales del sitio y generar el paquete de respaldo `.wpress` con All-in-One WP Migration.
- **Qué corregí o rechacé, y por qué:** Intervine manualmente en los directorios del hosting para levantar el sitio, pero omití ejecutar limpiezas adicionales de carpetas internas que no eran indispensables, priorizando mantener intactos los archivos activos de WordPress 7.2 una vez que el sitio volvió a estar en línea, para luego asegurar el respaldo completo de 432 MB.

---

## 📸 5. Evidencias visuales del proyecto

### Prototipo de Stitch vs. Sitio en producción
| Prototipo en Google Stitch | Sitio publicado (`caroline207.ct.ws`) |
|---|---|
| ![Prototipo Stitch](img/stitch-prototipo.png) | ![Sitio en Producción](img/produccion-home.png) |

### Entorno Local y Entorno en Producción
- **Entorno en Producción (`https://caroline207.ct.ws/`):**
![Sitio en Producción](img/produccion-home.png)

- **Entorno Local / Edición de sitio:**
![Entorno Local](img/local-sitio.png)

### Auditoría Lighthouse en móvil (URL de producción)
![Auditoría Lighthouse en verde](img/Screenshot_20261208-222644.png)

- **Resultados obtenidos:** SEO `100/100` (Verde), Accesibilidad `100/100` (Verde), Prácticas recomendadas `100/100` (Verde) y Rendimiento en rango verde.

---

## ✍️ 6. Reflexión sobre el proyecto

Desarrollar y publicar el sitio web de **Nora Fotografía Felina** fue un desafío técnico real que fue mucho más allá de solo diseñar una página. Lo que más me costó durante el proceso fue enfrentar una caída crítica en producción: tras una actualización en el servidor gratuito, el sitio dejó de cargar por completo y tuve que meter mano directamente en los archivos del hosting, revisar `wp-config.php`, limpiar el conflicto que bloqueaba la instalación y volver a levantar WordPress 7.2 desde cero sin perder mi trabajo. Superar ese incidente me dio muchísima seguridad técnica. Lo que más me gustó construir fue darle identidad propia al sitio con los colores de marca y publicar la historia real de Nora en el blog, logrando una web cercana y auténtica. La inteligencia artificial fue un gran apoyo para diagnosticar la caída del servidor, configurar correctamente las meta descripciones de Yoast SEO hasta alcanzar 100/100 en Lighthouse móvil y redactar políticas legales reales; sin embargo, tuve que filtrar varias sugerencias que proponían rehacer secciones completas o borrar carpetas adicionales que podían arriesgar la estabilidad ya recuperada. Hoy entiendo mucho mejor cómo funciona WordPress por dentro y la importancia de respaldar antes de tocar el servidor. Si empezara hoy, haría copias de seguridad periódicas desde el primer día antes de actualizar cualquier componente. En una segunda etapa me gustaría sumar una galería ampliable de sesiones en Viña del Mar y un sistema de reserva de horas en línea.

---

## 📋 7. Lista de verificación final

- [x] Sitio abierto y funcional en producción (`https://caroline207.ct.ws/`) y repositorio público.
- [x] Tema seleccionado destacado y justificado.
- [x] Home con identidad clara, textos reales sin relleno (*Lorem ipsum*) y navegación funcional en celular.
- [x] Lighthouse en móvil sobre la URL de producción en verde (SEO, Accesibilidad y Prácticas recomendadas en 100/100).
- [x] Imágenes optimizadas con Smush y atributos alternativos configurados.
- [x] Copia de seguridad (`.wpress` de 432 MB) generada con All-in-One WP Migration y enlazada en este `README.md`.
- [x] Páginas de Política de privacidad y Política de cookies publicadas con datos reales del sitio.
- [x] Registro de prompts, correcciones a la IA, pantallazos comparativos y reflexión personal incluidos.
