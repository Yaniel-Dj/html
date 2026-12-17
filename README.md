# Yaniel HTML Gifts

Biblioteca gratuita de páginas y herramientas HTML. Cada recurso podrá tener una vista previa para probarlo y un enlace para descargar el archivo original.

## Página principal

- [Abrir catálogo](./index.html)
- [Proyecto de inicio de sesión y registro](./login.html)

## Cómo funciona

La página principal muestra los HTML que se vayan incorporando a la colección. Cada recurso tendrá:
- Nombre y descripción.
- Vista previa en el navegador.
- Descarga directa del archivo HTML.
- Un enlace compartible.

Los archivos se guardan en este repositorio de GitHub. Para publicar el catálogo, habilita **GitHub Pages** desde **Settings → Pages**, seleccionando la rama `main` y la carpeta raíz.

## Añadir un nuevo HTML al catálogo

1. Sube el archivo HTML al repositorio, por ejemplo dentro de la carpeta `gifts/`.
2. Abre `index.html` y añade un objeto al arreglo `gifts` del script.
3. Completa estos campos:
   - `title`: nombre del recurso.
   - `description`: descripción breve.
   - `icon`: símbolo que lo identifica.
   - `preview`: ruta del HTML que se abrirá como vista previa.
   - `file`: ruta del archivo original que se descargará.
4. Guarda los cambios. El catálogo mostrará automáticamente la nueva tarjeta.

Ejemplo de entrada:

```js
{
  title: "Mi nueva plantilla",
  description: "Descripción del HTML gratuito.",
  icon: "✦",
  preview: "./gifts/mi-plantilla.html",
  file: "./gifts/mi-plantilla.html"
}
```

## Proyecto de inicio de sesión

El diseño Liquid Glass de inicio de sesión y registro se conserva por separado en [login.html](./login.html). Es una demostración de frontend: no crea usuarios, no guarda cuentas ni valida credenciales con una base de datos. Su CAPTCHA también se valida únicamente en el navegador y no constituye protección real de seguridad.

## Tecnologías

- HTML5
- CSS3
- JavaScript nativo

---

Proyecto **Yaniel HTML Gifts**.
