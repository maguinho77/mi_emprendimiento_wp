# Seguridad y mantención del sitio · For Magos

Revisión del sitio en producción con la guía [`buenas-practicas-seguridad.md`](../indicaciones/04-entrega-final/buenas-practicas-seguridad.md). Marca cada casilla en el panel de WordPress antes de entregar y cada vez que hagas cambios grandes.

## Las siete prácticas aplicadas a mi sitio

| # | Práctica | Cómo la aplico en For Magos | Dónde se revisa |
|---|---|---|---|
| 1 | Todo actualizado | Actualicé WordPress de 7.0.2 a 7.1.5, y los temas y plugins pendientes (fue lo que permitió instalar Contact Form 7). El 16-12-2026, después de exportar el contenido, actualicé Yoast SEO (29.1), WP Mail SMTP (4.11.0), W3 Total Cache (2.11.1), BackWPup (5.7.9), Astra (4.14.5) y las traducciones. WordPress 7.2 queda pendiente: por ahora solo se ofrece en inglés (`en_US`) y cambiaría el idioma del panel. | **Escritorio > Actualizaciones** |
| 2 | Contraseña fuerte y única | Contraseña de 12 caracteres o más, distinta de la de otros sitios, guardada en un gestor de contraseñas. La contraseña de aplicación de Gmail que usa WP Mail SMTP es exclusiva para el sitio. | **Usuarios > Perfil** |
| 3 | Usuario distinto de «admin» | Hecho el 16-12-2026: creé un administrador con otro nombre, entré con él y borré `admin`, atribuyendo sus entradas y páginas al usuario nuevo. Hoy el sitio tiene un solo administrador y ninguno se llama `admin`. | **Usuarios > Todos los usuarios** |
| 4 | HTTPS | El sitio carga con `https://` (Lighthouse lo confirma en Buenas prácticas: 100). | Barra del navegador |
| 5 | Pocos plugins, de fuentes confiables | Todos los plugins vienen del repositorio oficial. Los que no son de la etapa 1 (WooCommerce, Smush, Wordfence) no están instalados. | **Plugins > Plugins instalados** |
| 6 | Copias de seguridad | BackWPup configurado (archivos mensual, base de datos semanal), pero InfinityFree bloquea WP-Cron y el trabajo no llega a ejecutarse. Respaldo real: **Herramientas > Exportar** (`.xml`) más phpMyAdmin y el Administrador de archivos, todo descargado al computador. Pasos en el [`README.md`](../README.md#respaldo-y-reinstalación-en-otro-servidor). | **BackWPup > Respaldos** |
| 7 | Cuidar lo que comparto | Ninguna contraseña, clave SMTP ni dato de `wp-config.php` está en este repositorio ni en los chats con IA. | Este repo |

## Protección extra en la etapa 1

- **Loginizer** limita los intentos de inicio de sesión (protege de la fuerza bruta, amenaza que cubren las prácticas 2 y 3).
- **Comentarios cerrados** en páginas y entradas: así no entra spam. Akismet queda instalado por si se abren en la etapa 2.
- **Sin temas sobrantes:** Astra activo y, como respaldo, un solo tema por defecto de WordPress (Twenty…). Los demás se eliminan en **Apariencia > Temas > Detalles del tema > Eliminar**.

## Checklist antes de entregar

- [x] Astra, plugins y traducciones actualizados (16-12-2026). WordPress 7.2 pendiente hasta que salga en español.
- [ ] Contraseña fuerte y única.
- [x] Usuario administrador distinto de «admin» (16-12-2026).
- [ ] Solo plugins que uso: Yoast SEO, Contact Form 7, WP Mail SMTP, BackWPup, W3 Total Cache, Loginizer y Akismet.
- [ ] Temas sobrantes eliminados (queda Astra + uno de respaldo).
- [x] Exportación del contenido (`.xml`) descargada a mi computador antes de actualizar (16-12-2026).
- [ ] Respaldo completo de la base de datos con phpMyAdmin (BackWPup no corre en InfinityFree gratis).
- [x] Correo de prueba de WP Mail SMTP enviado correctamente (16-12-2026), después de renovar la contraseña de aplicación de Gmail.
- [ ] Ninguna clave dentro del repo (`git grep -i "password\|contraseña"` no muestra claves reales).

## Mantención mensual (etapa 1)

1. Hacer un respaldo con BackWPup y descargarlo.
2. Aplicar las actualizaciones pendientes, una a la vez.
3. Abrir el sitio en computador y celular, y enviar un mensaje de prueba por Contacto.
4. Vaciar la caché de W3 Total Cache (**Performance > Purge All Caches**).
