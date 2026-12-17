# Yaniel — Inicio de sesión Liquid Glass

Página de inicio de sesión de demostración con una interfaz inspirada en **Liquid Glass de iOS**. Está construida en un único archivo HTML e incluye los estilos CSS y la lógica JavaScript.

## Características

- Diseño Liquid Glass con transparencias, desenfoque, reflejos y fondos degradados.
- Interfaz adaptable a móviles, tabletas y escritorio.
- Inicio de sesión con usuario y contraseña.
- Formulario de registro con nombre de usuario, correo electrónico, contraseña y confirmación.
- Validación básica de campos y coincidencia de contraseñas en el navegador.
- Opción para mostrar u ocultar la contraseña.
- Opción «Recordarme».
- Enlace de recuperación de contraseña preparado como punto de integración.
- CAPTCHA numérico de 4 cifras generado al cargar la página.
- Botón para generar un nuevo CAPTCHA.
- CAPTCHA numérico independiente de 4 cifras para inicio de sesión y registro.
- Validación del código antes de continuar.
- Accesibilidad básica y respeto por la preferencia de movimiento reducido del dispositivo.

## Vista previa

La página principal está en:

- [index.html](./index.html)

## Cómo utilizarlo

1. Clona o descarga este repositorio.
2. Abre `index.html` en un navegador moderno.
3. Para publicarlo como sitio estático, puedes habilitar GitHub Pages desde **Settings → Pages** y seleccionar la rama `main` y la carpeta raíz.

## Estructura

```
html/
├── index.html
└── README.md
```

## Importante: autenticación y seguridad

Este proyecto es actualmente una **interfaz de demostración**. El formulario de registro valida los datos en el navegador, pero no guarda usuarios ni crea cuentas; el inicio de sesión tampoco crea sesiones ni comprueba credenciales contra una base de datos.

El CAPTCHA actual se genera y valida en JavaScript dentro del navegador. Sirve como comprobación visual básica, pero **no es una protección de seguridad real**, porque el código puede inspeccionarse o manipularse desde el cliente. Antes de utilizar esta página en producción:

- Implementa el registro y la autenticación en un backend (por ejemplo, PHP) y guarda los usuarios en una base de datos.
- Almacena las contraseñas con un algoritmo seguro de hash (por ejemplo, Argon2id o bcrypt); nunca las guardes en texto plano.
- Valida el CAPTCHA también en el servidor, usando un valor aleatorio almacenado del lado del servidor y con caducidad.
- Aplica límites de intentos y protección contra ataques automatizados.
- Usa HTTPS y gestiona las sesiones mediante cookies seguras.

El enlace de recuperación de contraseña también debe conectarse a un flujo real de recuperación.

## Tecnologías

- HTML5
- CSS3
- JavaScript nativo

---

Proyecto personal **Yaniel**.
