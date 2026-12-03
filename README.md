<p align="center">
  <img src="capturas/icono.png" width="112" alt="Icono de Pont">
</p>

<h1 align="center">Pont</h1>

<p align="center">
  <b>Tu navaja suiza para archivos, fotos y PDF.</b><br>
  Gestor de archivos de dos paneles para Windows: copiar, ordenar, ver, editar y compartir sin volver al Explorador.
</p>

<p align="center">
  <b>Español</b> · <a href="README.en.md">English</a> · <a href="README.ja.md">日本語</a>
</p>

<p align="center">
  <a href="https://github.com/daunmi-cell/pont-releases/releases/latest"><b>⬇️ Descargar la última versión</b></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="capturas/pont-oscuro.png">
    <img src="capturas/pont-claro.png" alt="Pont con dos paneles, árbol de carpetas y panel de información" width="900">
  </picture>
</p>

## ¿Qué es Pont?

Pont muestra **dos carpetas a la vez**, una al lado de la otra, para pasar archivos de una a otra con
un clic o arrastrando. Copia con cuidado: **comprueba cada archivo** después de copiarlo y, si algo
falla, el original no se toca. También funciona bien con carpetas de nube (OneDrive, Dropbox, pCloud,
Synology Drive…) y puede **entrar en Dropbox y OneDrive sin tener instalada su app**.

Y no se queda ahí: ve fotos, vídeos y PDF, edita PDF y textos, convierte fotos, abre ZIP y RAR, se
conecta a servidores y te deja pasar archivos al móvil. Todo desde la misma ventana.

## Lo que puedes hacer

- 🗂️ **Dos paneles, pestañas y árbol de carpetas**, o un solo panel si lo prefieres.
- 🛡️ **Copiar y mover sin perder nada**: cada copia se verifica, lo que se sustituye va a la Papelera y casi todo se puede deshacer.
- 🔍 **Buscar** por nombre o **dentro de los archivos**, filtrar por tipo, fecha o tamaño y **encontrar archivos repetidos**.
- 👀 **Vista rápida** con la barra espaciadora: fotos, vídeos (con subtítulos), música, textos y PDF.
- ℹ️ **Panel de información**: tamaño, fechas, autor de un documento, cámara de una foto, duración de un vídeo…
- 📝 **Editar PDF** (girar, quitar y ordenar páginas, notas, resaltado y texto), **unir y separar PDF** y editar textos en el panel de al lado.
- 🖼️ **Fotos**: girar y recortar, convertir (también las HEIC del iPhone), reducir para enviar y crear un PDF con varias fotos.
- 📦 **ZIP, RAR y 7z**: se abren como una carpeta más.
- 📱 **Pasar archivos al móvil por Wi-Fi** con un código QR, sin instalar nada en el móvil.
- ☁️ **Dropbox y OneDrive sin su app**: entras con tu cuenta en su página oficial y tus archivos salen en Pont como una carpeta más.
- 🌐 **Servidores SFTP, FTP y WebDAV** como si fueran una carpeta.
- 🐞 **Informar de un problema** desde la propia app, con una captura de la ventana si quieres.
- ⚖️ **Comparar carpetas** y ver qué falta o qué es más nuevo en cada lado.
- 🏷️ **Etiquetas de colores**, renombrar muchos archivos a la vez, columnas a tu gusto y barra de botones configurable.
- 🌓 **Modo claro y oscuro**, y en **español, inglés y japonés** (elige solo el idioma de tu sistema).

<table>
  <tr>
    <td width="50%"><img src="capturas/editor-pdf.png" alt="Editor de PDF al lado de la lista de archivos"></td>
    <td width="50%"><img src="capturas/girar-recortar.png" alt="Girar y recortar una foto"></td>
  </tr>
  <tr>
    <td align="center">Edita un PDF sin salir de la carpeta</td>
    <td align="center">Gira y recorta fotos</td>
  </tr>
</table>

<p align="center">
  <img src="capturas/movil.png" width="220" alt="Página que se abre en el móvil para enviar fotos a la carpeta"><br>
  <sub>Desde el móvil: escanea el código QR y envía fotos a la carpeta, sin instalar nada.</sub>
</p>

## Descargar e instalar

Entra en **[la última versión](https://github.com/daunmi-cell/pont-releases/releases/latest)** y, en el apartado
**Assets**, descarga el archivo de tu sistema:

| Sistema | Archivo |
|---|---|
| **Windows 10 y 11** (64 bits) | `Pont_X.Y.Z_x64-setup.exe` (recomendado) o `Pont_X.Y.Z_x64_en-US.msi` |
| **Mac** | Próximamente |

*(X.Y.Z es el número de la versión. Los archivos `.sig`, `.tar.gz` y `latest.json` son para las actualizaciones: no hace falta descargarlos.)*

### En Windows

1. Abre el archivo `.exe` que has descargado.
2. Puede salir una ventana azul que dice **«Windows protegió su PC»**. Es normal: sale con los programas
   nuevos que todavía no tienen un certificado de pago. Pulsa **Más información** y después
   **Ejecutar de todas formas**.
3. Sigue los pasos del instalador. Pont aparecerá en el menú Inicio.

> Si el navegador (por ejemplo Edge) dice que el archivo «no se descarga habitualmente», pulsa en los
> **tres puntos** junto a la descarga y elige **Conservar**.

### En Mac (cuando esté disponible)

1. Abre el archivo `.dmg` y **arrastra Pont a la carpeta Aplicaciones**.
2. La primera vez, el Mac dirá que **no puede comprobar el desarrollador** de Pont. Es normal: la app no
   está registrada en Apple. Para abrirla:
   - **macOS 15 Sequoia o posterior**: pulsa **OK** (o **Listo**), abre **Ajustes del Sistema → Privacidad y
     seguridad**, baja hasta el final y pulsa **Abrir igualmente**. Confirma con tu contraseña.
   - **macOS 14 o anterior**: en la carpeta Aplicaciones, haz **clic derecho** (o Control + clic) sobre
     Pont, elige **Abrir** y vuelve a pulsar **Abrir**.
3. Solo hay que hacerlo una vez. Después Pont se abre como cualquier otra app.

> Si el Mac dice que Pont **«está dañado»**, abre la app **Terminal**, pega esta línea y pulsa Intro:
> `xattr -cr /Applications/Pont.app`. Después ábrelo otra vez.

## Clave de activación

La primera vez que abres Pont, te pide **la clave que recibiste al comprarlo**. Cópiala entera (empieza por
`PONT-`), pégala y pulsa **Activar**. Solo hay que hacerlo **una vez en cada ordenador** y no necesita internet.

¿No tienes clave? Escribe a **[daunmi@outlook.com](mailto:daunmi@outlook.com)**.

## Se actualiza sola

Cuando hay una versión nueva, Pont lo avisa arriba de la ventana. Pulsa **Actualizar**: la descarga,
comprueba que es auténtica (va firmada), la instala y se vuelve a abrir. No hace falta volver a esta página.

## Privacidad

Pont trabaja en tu ordenador y no tiene servidores propios. No envía tus archivos a ningún sitio: se conecta
a internet para mirar si hay versión nueva, a las cuentas y servidores que tú abras (directamente desde tu
ordenador) y, solo si tú lo pides, para enviar un informe de problema.
Lee la **[política de privacidad](PRIVACY.md#español)** completa.
