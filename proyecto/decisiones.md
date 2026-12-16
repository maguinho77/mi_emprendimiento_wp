# Decisiones de mi sitio

**Emprendimiento:** For Magos (4.MAGOS)
**Primera versión:** 04 de noviembre de 2026 (Entrega 2) · **Corregido:** 18 de noviembre (checkpoint) · **Actualizado al estado final del sitio:** 25 de noviembre de 2026
**Sitio en producción:** https://formagos.infinityfreeapp.com

> **Estado actual en una línea:** pivoteé al **Plan B** (tema **Astra** + CSS adicional) y dejé WooCommerce, Smush y Wordfence para la etapa 2. El detalle está en [Estado actual del sitio](#estado-actual-del-sitio-al-día-con-producción) y en [Cambios respecto de la Sumativa 2](#cambios-respecto-de-la-sumativa-2).

## 1. Plugins (10 pts)

> Tabla original de la Entrega 2 (4 nov). Lo que quedó realmente instalado está en [Estado actual del sitio](#estado-actual-del-sitio-al-día-con-producción).

Al menos **5 plugins**, cada uno vale 2 pts. **SEO** y **contacto** son obligatorios; los otros 3 los eliges según lo que necesita tu sitio (parte de `docs/03-funcionalidades.md`). Guía: `guia-investigar-plugins.md`.

| # | Funcionalidad | Plugin | Gratis o de pago | Qué incluye la versión gratis | Probado hasta (WP) | Requiere PHP | ¿Funciona con tema propio? | Enlace a la ficha |
|---|---|---|---|---|---|---|---|---|
| 1 | SEO (obligatorio) | Yoast SEO | Gratis (con versión Premium) | Optimización SEO on-page, análisis de legibilidad, sitemaps XML automáticos y previsualización para motores de búsqueda y redes sociales. | 6.7 | 7.4 o superior | Sí | https://wordpress.org/plugins/wordpress-seo/ |
| 2 | Contacto (obligatorio) | Contact Form 7 | Gratis | Formularios de contacto personalizables para consultas sobre camisetas, estampados personalizados, tallas y envíos. | 6.7 | 7.4 o superior | Sí | https://wordpress.org/plugins/contact-form-7/ |
| 3 | E-commerce / Catálogo | WooCommerce | Gratis (con extensiones opcionales) | Gestión completa de catálogo de vestuario deportivo, filtrado de productos por liga/equipo, carrito de compras y pasarela de pago. | 6.7 | 7.4 o superior | Sí | https://wordpress.org/plugins/woocommerce/ |
| 4 | Optimización de Imágenes | Smush – Lazy Load, Optimize & Compress | Gratis (con opción Pro) | Compresión automática de imágenes de camisetas sin pérdida de calidad y carga diferida (lazy load) para mejorar velocidad. | 6.7 | 7.4 o superior | Sí | https://wordpress.org/plugins/wp-smushit/ |
| 5 | Seguridad / Firewall | Wordfence Security | Gratis (con opción Premium) | Firewall de aplicaciones web (WAF), escáner de seguridad y protección en tiempo real contra ataques de fuerza bruta en el inicio de sesión. | 6.7 | 7.4 o superior | Sí | https://wordpress.org/plugins/wordfence/ |

## 2. Páginas de la fase 1 (5 pts)

**5 páginas**, 1 pt cada una. **Inicio** y **Contacto** son obligatorias; las otras 3 las eliges (no pueden ser del carro de compras).

| # | Página | Por qué la elijo (una línea) |
|---|---|---|
| 1 | Inicio (obligatoria) | Vitrina principal con banners promocionales, novedades y lanzamientos de camisetas destacadas. |
| 2 | Contacto (obligatoria) | Canal directo para atender dudas sobre stock, envíos regionales y solicitudes de estampado personalizado. |
| 3 | Catálogo / Tienda | Despliega todos los productos organizados por categorías (Fútbol Chileno, Ligas Europeas, Retro, Vestuario). |
| 4 | Sobre Nosotros | Presenta la propuesta de valor de For Magos, la pasión por el fútbol y el compromiso con la calidad. |
| 5 | Guía de Tallas y Envíos | Proporciona la tabla de medidas exactas de las camisetas e información transparente sobre plazos de entrega. |

**Páginas que dejo para después:**
- Preguntas Frecuentes (FAQ)
- Galería de Fotos de Clientes / Reseñas
- Blog de Historias y Coleccionismo Camisetero

## 3. Plan del tema (5 pts)

> Plan original. El 12 de noviembre activé el Plan B: el tema en producción es **Astra** (ver cambios más abajo).

- **Nombre del tema:** Formagos Custom Athletic (`formagos-theme`)
- **Custom o descargado:** Custom (creado desde cero para garantizar un diseño deportivo premium oscuro/dorado, ligero y optimizado para móviles).
- **Carta Gantt** del desarrollo del sitio (5 al 25 de noviembre). Puedes usar esta tabla o un diagrama Mermaid.

| Etapa | Desde | Hasta | Notas |
|---|---|---|---|
| Identidad visual | 05 nov | 08 nov | Selección de paleta (negro/dorado), tipografías deportivas y maquetación UI/UX. |
| Home | 09 nov | 12 nov | Estructura del index, carrusel principal, categorías y productos destacados. |
| Páginas | 13 nov | 15 nov | Creación e integración de plantillas para Tienda, Sobre Nosotros, Guía de Tallas y Contacto. |
| Plugins | 16 nov | 17 nov | Instalación y configuración de WooCommerce, Yoast SEO, Contact Form 7, Smush y Wordfence. |
| **Checkpoint (18 nov)** | 18 nov | 18 nov | Revisión de avances, prueba de formularios y aplicación de correcciones. |
| Ajustes y formulario | 19 nov | 24 nov | Corrección de detalles visuales, responsividad móvil y pruebas de navegación. |
| **Entrega final (25 nov)** | 25 nov | 25 nov | Despliegue final, verificación de requisitos y entrega formal del proyecto. |

```mermaid
gantt
    dateFormat YYYY-MM-DD
    title Plan de desarrollo del sitio For Magos
    section Tema Custom
    Identidad visual           :2026-11-05, 4d
    Home                       :2026-11-09, 4d
    section Contenido y Páginas
    Páginas                    :2026-11-13, 3d
    Plugins                    :2026-11-16, 2d
    Checkpoint                 :milestone, 2026-11-18, 0d
    section Finalización
    Ajustes y formulario       :2026-11-19, 6d
    Entrega final              :milestone, 2026-11-25, 0d
```

## 4. Plan B (5 pts)

Qué hago si algo no funciona. **Al menos 3 riesgos**, cada uno con su mitigación y cuándo se activa.

| Riesgo | Qué hago | Cuándo se activa (fecha o señal) |
|---|---|---|
| El tema propio no funciona o se rompe | Cambiar inmediatamente a un tema base optimizado (Storefront o Astra) y personalizar mediante CSS adicional. | Se activa si al 12 de noviembre el tema personalizado presenta errores graves de PHP o CSS insalvables. |
| Un plugin falla o no es compatible | Desactivar el plugin conflictivo y reemplazar por una alternativa equivalente probada (ej. WPForms en lugar de Contact Form 7). | Se activa al detectar incompatibilidades en las pruebas o errores en la consola de JavaScript. |
| WooCommerce o el carrito dinámico presenta fallos | Utilizar el catálogo en modo vitrina e integrar botones de pedido directo a través de WhatsApp. | Se activa si el 16 de noviembre no es posible procesar la selección de productos o el flujo de compra. |

## Estado actual del sitio (al día con producción)

### Tema
- **Tema activo:** Astra (gratis, clásico) · https://wordpress.org/themes/astra/
- **Por qué Astra y no Storefront** (las dos opciones de mi Plan B): Storefront está pensado para WooCommerce, que dejé para la etapa 2; Astra es liviano, se personaliza completo desde el Personalizador y se ve bien en celular.
- **Qué personalicé desde el panel** (no queda en archivos del tema, por eso lo anoto aquí):
  - *Apariencia > Personalizar > Identidad del sitio:* nombre «For Magos», descripción y logo.
  - *Ajustes de la página de inicio:* portada estática = **Inicio**.
  - *Apariencia > Menús:* menú principal con Inicio · Catálogo · Sobre Nosotros · Guía de Tallas y Envíos · Contacto.
  - *CSS adicional:* paleta negro carbón `#111111` y dorado `#C9A227`, tipografías Bebas Neue (títulos) e Inter (texto), cabecera, botones, tarjetas, tabla de tallas, formulario, banner deslizante, catálogo con fotos, redes sociales en el pie y versión móvil. Copia en [`astra-css-adicional.css`](astra-css-adicional.css).
- **No edité archivos PHP del tema**, así las actualizaciones de Astra no borran mis cambios.

### Plugins instalados

| Plugin | Funcionalidad | Estado | ¿Estaba en el plan de la Entrega 2? |
|---|---|---|---|
| Yoast SEO | SEO (obligatorio) | Activo | Sí |
| Contact Form 7 | Contacto (obligatorio) | Activo | Sí |
| WP Mail SMTP | Envío real de los correos del formulario (Gmail SMTP) | Activo | No: agregado porque InfinityFree bloquea `mail()` |
| BackWPup | Respaldos | Activo | No: lo pide la entrega final (respaldo y reinstalación) |
| W3 Total Cache | Caché / velocidad | Activo | No: vino con el instalador de Softaculous |
| Loginizer | Seguridad: límite de intentos de inicio de sesión | Activo | Reemplaza a Wordfence en la etapa 1 |
| Akismet | Anti-spam de comentarios | Instalado | No: lo pide la guía del hito 3 |
| ~~WooCommerce~~ | Tienda | **Etapa 2** | Sí (pospuesto) |
| ~~Smush~~ | Optimización de imágenes | **Etapa 2** | Sí (pospuesto) |
| ~~Wordfence~~ | Firewall | **Etapa 2** | Sí (pospuesto) |

### Páginas y entradas
- **5 páginas publicadas y en el menú:** Inicio, Catálogo, Sobre Nosotros, Guía de Tallas y Envíos, Contacto (con formulario de Contact Form 7: nombre, correo y mensaje).
- **Blog:** 3 entradas en la categoría «Coleccionismo», con frase clave, título SEO, meta descripción y URL para Yoast. Los textos están en [`entradas-blog.md`](entradas-blog.md) y se publican desde **Entradas > Añadir nueva**.

## Cambios respecto de la Sumativa 2

| Qué cambié | Qué había antes | Por qué | Evidencia (captura o commit) |
|---|---|---|---|
| **Tema:** pasé del tema propio a **Astra + CSS adicional** (mi Plan B, riesgo 1) | Tema propio `formagos-theme` creado desde `tema-base/` | Al 12 de noviembre (fecha de activación del Plan B) no alcanzaba a terminar las plantillas PHP del tema propio y probarlas en InfinityFree antes del checkpoint. Astra me permitía aplicar la misma identidad sin tocar PHP. | Sitio en producción con Astra activo; CSS en [`astra-css-adicional.css`](astra-css-adicional.css); historial de commits del repo |
| **WooCommerce** pasa a la etapa 2; el Catálogo queda en **modo vitrina** con pedidos por formulario, Instagram y WhatsApp (Plan B, riesgo 3) | Tienda con carrito y pasarela de pago | El hosting gratuito tiene límites de CPU y memoria (errores 500/429) y una pasarela de pago necesita cuenta comercial y HTTPS estable. | Página Catálogo publicada sin carrito; [`plan-de-continuidad.md`](plan-de-continuidad.md) |
| **Smush** pasa a la etapa 2 | Compresión automática de imágenes | Subí las fotos ya livianas (9 fotos, menos de 160 KB en total), así que en la etapa 1 no hacía falta otro plugin consumiendo recursos. | [`lighthouse.md`](lighthouse.md): Rendimiento 94 con fotos |
| **Wordfence** reemplazado por **Loginizer** en la etapa 1 | Firewall y escáner Wordfence | Wordfence es pesado para el plan gratuito; Loginizer (incluido por el instalador) cubre lo principal: bloquear intentos repetidos de contraseña. | Plugin Loginizer activo; [`seguridad.md`](seguridad.md) |
| **Agregué WP Mail SMTP** | No estaba en el plan | El formulario no enviaba correos porque InfinityFree gratis bloquea `mail()`. Con SMTP de Gmail el mensaje de prueba llega al correo. | Sección «Problemas que tuve» del [`README.md`](../README.md) |
| **Agregué BackWPup** | No estaba en el plan | Es el plugin que pide la entrega final para respaldar y reinstalar el sitio en otro servidor. | Pasos de respaldo en el [`README.md`](../README.md) |
| **Mantuve** las 5 páginas, Yoast SEO, Contact Form 7, la identidad negro/dorado y las páginas pospuestas (FAQ, reseñas, blog extendido) | — | Siguen siendo lo que necesita el sitio vitrina de la etapa 1. | Menú del sitio en producción |

**Decisión: pivoteo** al Plan B y **continúo con él hasta la entrega final**. Mi plan original (tema propio + tienda) no era viable en los tiempos y con el hosting gratuito; tenía previsto este riesgo en la tabla del Plan B y lo activé en la fecha que había definido. Lo probado lo demuestra: con Astra el sitio está en producción, se ve la identidad de For Magos en computador y celular, el formulario envía correos gracias a WP Mail SMTP y Lighthouse marca 94/100/100/100 en móvil. La tienda, la optimización automática de imágenes y el firewall quedan planificados en el [plan de continuidad](plan-de-continuidad.md).
