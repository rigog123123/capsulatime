# Cápsula del tiempo 💌

Cada persona diseña su cápsula, la comparte en historias y sus amigos la llenan de mensajes, stickers y fotos. Los mensajes quedan sellados hasta la fecha de apertura.

Funciona solo con Netlify: la página, el backend (Netlify Functions) y la base de datos (Netlify Blobs). No necesitas servicios externos.

## Estructura

```
capsula/
├── public/
│   ├── index.html        ← toda la interfaz
│   └── logo.png          ← (opcional) tu logo
├── netlify/functions/
│   └── api.mjs           ← backend: cuentas, cápsulas, mensajes, fotos
├── netlify.toml
└── package.json
```

## Cómo publicarla

Las funciones necesitan instalar una dependencia, así que **no sirve arrastrar la carpeta** al panel de Netlify. Usa una de estas dos formas:

**Opción A: con GitHub (la más cómoda)**
1. Sube esta carpeta a un repositorio de GitHub.
2. En Netlify: *Add new site → Import an existing project* y elige el repositorio.
3. No cambies nada: Netlify lee `netlify.toml`. Pulsa *Deploy*.

**Opción B: con la terminal**
```
npm install -g netlify-cli
cd capsula
npm install
netlify login
netlify init        # o: netlify link
netlify deploy --prod
```

Para probarla en tu computadora: `netlify dev` y abre http://localhost:8888

## Variables de entorno (Site configuration → Environment variables)

| Variable | Para qué sirve |
|---|---|
| `ADMIN_KEY` | Una clave larga que tú inventes. Sirve para ver quién se registró. |
| `SESSION_SECRET` | (Opcional) Clave para firmar las sesiones. Si no la pones, se genera sola. |

## Ver quién se registró (tu control)

Con `ADMIN_KEY` configurada, abre en el navegador:

```
https://TU-SITIO.netlify.app/api/admin/users?key=TU_ADMIN_KEY
```

Muestra correo, fecha de registro, último acceso y cuántas cápsulas tiene cada persona. También puedes usar el encabezado `x-admin-key` en lugar de `?key=`.

> Las contraseñas **se guardan cifradas** (scrypt con sal), no en texto plano. Así, si alguien accede a tu base de datos, no puede leer las contraseñas, y tú no tienes la responsabilidad de custodiarlas. Las cuentas no se verifican por correo, como pediste.

## Personalizar

En `public/index.html`, al inicio del `<script>`:

```js
const CONFIG = {
  appName: 'Cápsula del tiempo',
  brand: 'Tu Empresa',
  logoUrl: '/logo.png'
};
```

- **Logo:** guarda tu imagen como `public/logo.png`. Aparece arriba en la página y en la imagen para historias.
- **Colores, stickers, caritas:** arreglos `THEMES`, `STICKERS`, `FACES` y `BADGES`. Si agregas un tema nuevo, agrega también su `id` en `THEMES` de `api.mjs`.
- **Vista previa al compartir el link:** pon una imagen de 1200×630 en `public/og.png`. Es la que se verá en WhatsApp y Facebook.

## Cómo funciona compartir en Instagram

Una página web **no puede** publicar directo en las historias ni colocar el sticker de enlace por sí sola (Instagram no lo permite). Lo que hace el botón:

1. Copia el link de la cápsula al portapapeles.
2. En celular, abre el menú nativo de compartir con la imagen vertical (1080×1920); la persona elige Instagram → Historias. Si el navegador no lo permite, descarga la imagen y abre la cámara de historias de Instagram.
3. Muestra los pasos: poner la imagen, tocar el sticker 🔗 *Enlace* y pegar el link.

WhatsApp, Facebook, X y Telegram abren su pantalla de compartir con el texto y el link ya puestos.

## Reglas incluidas

- Hasta 8 cápsulas por cuenta y 300 mensajes por cápsula.
- Máximo 400 caracteres por mensaje, 8 stickers y 1 foto (se reduce sola antes de enviarse).
- Nadie lee los mensajes antes de la fecha, ni siquiera quien creó la cápsula. Después solo los ve quien la creó, y puede borrarlos.
- Pasada la fecha, la cápsula ya no recibe mensajes.
- Tras 8 intentos fallidos de contraseña, la cuenta se bloquea 15 minutos.

## Antes de lanzarla al público

- Agrega un aviso de privacidad (guardas correos) y términos de uso.
- Las cápsulas son públicas para quien tenga el link y cualquiera puede dejar mensajes sin cuenta. No hay filtro de contenido ofensivo; la dueña puede borrar mensajes, pero considera agregar moderación si esperas mucho tráfico.
- Los iconos de las redes son emojis. Si quieres los logos oficiales, sigue la guía de marca de cada red.
