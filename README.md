# Yaniel HTML Gifts

Colección gratuita de páginas independientes dedicadas a **World of Warcraft**. Cada herramienta integra su propio **HTML, CSS y JavaScript en un único archivo .html**. No necesita carpetas CSS/JS ni frameworks.

## Catálogo

Abre el [catálogo principal](./index.html) para ver la vista previa y descargar cada página.

### Páginas y herramientas

| Página | Función |
|---|---|
| [Portal del reino](./html/reino-azeroth.html) | Landing page para presentar un reino y su comunidad. |
| [Calculadora de Azeroth](./html/calculadora-azeroth.html) | Calculadora funcional con operaciones básicas. |
| [Voces de Azeroth](./html/frases-de-azeroth.html) | Generador aleatorio de frases. |
| [Auras de fondo](./html/cambiador-fondos-wow.html) | Cambia el color de fondo y copia su HEX. |
| [Generador QR](./html/generador-qr-wow.html) | Genera y descarga códigos QR. Requiere internet. |
| [Cronómetro de raid](./html/cronometro-raid.html) | Cronómetro con pausa, vueltas y reinicio. |
| [Forja de contraseñas](./html/generador-claves-wow.html) | Genera contraseñas localmente. |
| [Navegación de Azeroth](./html/navegacion-wow.html) | Barra responsive con menú móvil. |
| [Portal perdido · 404](./html/404-azeroth.html) | Página de error 404. |
| [Reloj de Azeroth](./html/reloj-azeroth.html) | Reloj analógico y digital. |
| [Buzón de hermandad](./html/contacto-hermandad.html) | Formulario validado que abre la aplicación de correo. |
| [Ficha de héroe](./html/perfil-personaje-wow.html) | Tarjeta editable de personaje. |
| [Portal arcano](./html/cargando-portal.html) | Animación de carga interactiva. |
| [Conversor de monedas](./html/conversor-monedas-wow.html) | Conversión con tasas de demostración, no cotizaciones reales. |
| [Planes del reino](./html/planes-del-reino.html) | Tarjetas de precios de ejemplo, sin pagos. |
| [Taller de imágenes](./html/quitar-fondo-wow.html) | Elimina un color de una imagen mediante canvas. |
| [Luz y sombra](./html/modo-luz-sombra.html) | Alterna entre tema claro y oscuro. |
| [Clima del mundo](./html/clima-de-azeroth.html) | Consulta el clima real por ciudad mediante Open-Meteo. |
| [Caza de esferas](./html/juego-burbujas-wow.html) | Minijuego de reflejos con récord local. |
| [Portal de Azeroth · Login](./html/login.html) | Inicio de sesión, registro y CAPTCHA numérico de demostración. |
| [Cuenta atrás de Azeroth](./html/cuenta-atras-wow.html) | Contador configurable para eventos, raids y aperturas. |
| [Notas de actualización](./html/notas-actualizacion-wow.html) | Editor local de versiones, novedades y correcciones. |

## Compatibilidad y funcionamiento

- Cada página nueva contiene sus estilos CSS y scripts JavaScript dentro del mismo archivo HTML.
- Las herramientas locales funcionan directamente en el navegador, sin instalar dependencias.
- El generador QR y el clima necesitan conexión a internet y usan servicios externos.
- El conversor usa tasas de demostración; no es un servicio financiero ni un conversor de cotizaciones en vivo.
- El formulario de contacto prepara un mensaje mediante `mailto:`; no envía datos a un servidor.
- El login y CAPTCHA son una demostración frontend. No autentican usuarios ni crean cuentas reales.
- Las notas de actualización y algunas preferencias se guardan en el almacenamiento local del navegador.

## Añadir una nueva página

1. Guarda el archivo HTML en la carpeta `html/`.
2. Añade su objeto al arreglo `gifts` dentro de `index.html`.
3. Configura `title`, `description`, `icon`, `preview` y `file`.
4. Añade el enlace y la descripción a esta lista.

Ejemplo:

```js
{
  title: "Mi nueva página WoW",
  description: "Descripción breve.",
  icon: "⚔️",
  preview: "./html/mi-pagina.html",
  file: "./html/mi-pagina.html"
}
```

## Tecnologías

HTML5 · CSS3 · JavaScript nativo.

## Créditos

La colección incluye adaptaciones temáticas de los tipos de proyectos presentados en [Armanidrisi/frontend-projects](https://github.com/Armanidrisi/frontend-projects). Las implementaciones de esta colección están preparadas como páginas independientes con temática de World of Warcraft. Consulta [THIRD-PARTY-NOTICES.md](./THIRD-PARTY-NOTICES.md) para la atribución y licencia MIT del proyecto de referencia.
