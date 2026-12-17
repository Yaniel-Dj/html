# Yaniel HTML Gifts

Colección gratuita de páginas y herramientas HTML dedicadas a **World of Warcraft**. Cada recurso es independiente, incluye vista previa y permite descargar el archivo HTML.

## Catálogo

- [Abrir catálogo](./index.html)
- [Cuenta atrás de Azeroth](./html/cuenta-atras-wow.html)
- [Portal de Azeroth: inicio de sesión y registro](./html/login.html)
- [Notas de actualización de Azeroth](./html/notas-actualizacion-wow.html)
- [Generador de banners de hermandad](./html/generador-banner-hermandad.html)

## Recursos incluidos

### Cuenta atrás de Azeroth
Contador configurable para eventos, raids, aperturas y reuniones de hermandad. Permite cambiar el título y la fecha/hora local. Muestra días, horas, minutos y segundos; funciona íntegramente en el navegador.

### Portal de Azeroth
Plantilla de inicio de sesión y registro con ambientación de World of Warcraft y CAPTCHA numérico. Es una demostración frontend: no crea cuentas ni autentica usuarios en un servidor. El CAPTCHA del navegador no constituye protección de seguridad real.

### Notas de actualización de Azeroth
Editor local para crear un historial de versiones con novedades, cambios y correcciones. Guarda las publicaciones en el almacenamiento del navegador; no las publica automáticamente en un servidor.

### Generador de banners de hermandad
Diseñador visual con estilos, colores, nombre, lema y símbolos. Exporta el banner como imagen PNG directamente desde el navegador.

## Añadir una nueva página de WoW

1. Guarda el archivo HTML dentro de la carpeta `html/`.
2. Abre `index.html` y añade un objeto al arreglo `gifts`.
3. Configura `title`, `description`, `icon`, `preview` y `file`.
4. Usa rutas como `./html/nombre-del-archivo.html`.

Ejemplo:

```js
{
  title: "Nombre de la página",
  description: "Descripción breve de la página de World of Warcraft.",
  icon: "⚔️",
  preview: "./html/mi-pagina-wow.html",
  file: "./html/mi-pagina-wow.html"
}
```

## Tecnologías

- HTML5
- CSS3
- JavaScript nativo

Todas las páginas están diseñadas para funcionar de forma independiente, sin frameworks ni dependencias externas cuando no sean necesarias.
