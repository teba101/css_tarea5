# Academia Conquer Blocks

## Descripción del proyecto

Sitio web multipágina estático para Conquer Blocks, maquetado con HTML5 semántico y Sass compilado a CSS. El diseño es responsive, organiza la jerarquía visual por capas y aplica los estados nativos de validación en los formularios.

Las vistas de login, registro y contacto son maquetación: no tienen backend ni lógica de servidor.

## Estructura del proyecto

- `index.html` y `404.html` en la raíz.
- `pages/` con las 13 vistas secundarias: `cursos.html`, `blog.html`, `blog_algoritmo.html`, `blog_diagrama_flujo.html`, `quienes_somos.html`, `contacto.html`, `login.html`, `registro.html`, `aviso_legal.html`, `master_fullstack.html`, `master_blockchain.html`, `master_IA.html` y `master_ciberseguridad.html`.
- `scss/`, con `main.scss` como punto de entrada. Los parciales están en `abstracts/`, `base/`, `components/`, `layout/` y `pages/`. `main.scss` también carga `vendors/` y `themes/`.
- `css/style.css`, archivo compilado. No editarlo a mano: Sass lo sobrescribe al compilar.
- `assets/` para los recursos gráficos y multimedia (iconos e imágenes).

## Requisitos y compilación de Sass

Hace falta [Node.js](https://nodejs.org/). En `package.json`, `sass` (`^1.108.1`) es la única entrada de `devDependencies` y el único script es `dev`, que llama al binario `sass`. `@parcel/watcher` no es una dependencia del proyecto: no está en `dependencies` ni en `devDependencies`. Aparece solo en `allowScripts` como `@parcel/watcher@2.6.0: true`, la autorización de npm para sus scripts de instalación. Lo instala `sass`, que lo declara como dependencia opcional para vigilar archivos.

Instalar dependencias:

```bash
npm install
```

Si npm pide confirmación para ejecutar los scripts de ese paquete, la aprobación queda registrada en `allowScripts` con:

```bash
npm install-scripts approve @parcel/watcher
```

Recompilar al guardar:

```bash
npm run dev
```

Ese script ejecuta `sass --watch scss/main.scss css/style.css`.

Para una compilación única, sin modo vigilancia:

```bash
sass scss/main.scss css/style.css
```

Si el comando `sass` no está en el PATH, la misma compilación con el binario local es `npx sass scss/main.scss css/style.css`.

## Notas de desarrollo

Desde `pages/`, la hoja de estilos es `../css/style.css`, los recursos son `../assets/...` y el enlace a la portada es `../index.html`. En la raíz (`index.html` y `404.html`) esas rutas no llevan `../`.

Los enlaces entre páginas que ya están dentro de `pages/` son relativos entre ellas, sin `../`: por ejemplo `cursos.html`, `contacto.html` o `aviso_legal.html`.

Al servir el sitio con un servidor estático local, las peticiones `POST` sobre archivos `.html` responden `405 Method Not Allowed`, porque no hay servidor de aplicación. Login y registro envían el formulario con `method="post"` hacia su propio HTML; contacto no define `method`, así que el navegador usa `GET`.
