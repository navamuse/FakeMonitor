# Fake Monitor

**A "second monitor" for people who only have one.** It shows a live copy of any window (your browser, a chat, a guide) in a small floating frame on top of your game.

[Español](#español) · [Download](https://github.com/navamuse/FakeMonitor/releases/latest) · [Support it on Ko-fi](https://ko-fi.com/navamuse)

![Illustration: a game with a small floating frame in the corner](docs/fake-monitor.svg)

> **Beta.** It has been tried on very few PCs, so expect bugs and please [report them](https://github.com/navamuse/FakeMonitor/issues).
>
> **Made with AI.** The author does not know how to program: the idea, the design decisions and the testing on a real PC are his, and the code was written with the help of AI (Claude).

## What it does

- **Pick any window** from an Alt+Tab-style selector and place its copy wherever you want.
- **Your own browser**, with your session and tabs. The original window stays where it is.
- **Keeps going when you minimize or cover the window**, so a video keeps playing while you play.
- **No accidental clicks.** Inside a game, clicks go through the frame. **Ctrl+M** frees the mouse so you can use the frame, and Ctrl+M again returns to the game. You can change the key.
- **Adjustable transparency**, up to 4 frames, in English and Spanish.
- **Nothing to install.** One small program, no drivers.

## How to use it

1. Download the zip from [Releases](https://github.com/navamuse/FakeMonitor/releases), extract it and open `FakeMonitor.exe`.
2. Click **New monitor**, click the frame and choose a window.
3. Drag the frame to where you want it. Drag its edges to resize it.
4. Set your game to **borderless window** and play.

Click the picture to bring the original window to the front, for example to pause a video.

## Good to know

- Needs 64-bit Windows 10 or 11, and a game in **borderless window** or windowed mode. In exclusive fullscreen the game may cover the frame.
- The program is not signed, so Windows may show an "unknown publisher" warning.
- It does not inject anything into the game or change its files. Even so, compatibility with every anti-cheat cannot be guaranteed: use it at your own risk in online games.
- While the copied window is minimized or covered, a thin line of it stays visible at the right edge of the screen. This is what keeps it alive.
- Some streaming services block copies of their video and may appear black.
- While it is open, the chosen key (Ctrl+M) does not reach other programs.

## If something goes wrong

- If it closes unexpectedly, open it again: it puts the windows back in place.
- To report a bug, [open an issue](https://github.com/navamuse/FakeMonitor/issues) with your Windows version, the game and `FakeMonitor.log`. The log does not store window titles or web pages.

## Support

Fake Monitor is free. If it is useful to you, you can [buy me a coffee on Ko-fi](https://ko-fi.com/navamuse). It is completely optional, and reporting a bug helps just as much.

---

## Español

**Un "segundo monitor" para quienes solo tienen uno.** Muestra una copia en vivo de cualquier ventana (tu navegador, un chat, una guía) en un cuadro flotante encima del juego.

> **Beta.** Se ha probado en muy pocos PC, así que puede tener errores. Si encuentras uno, [avísame](https://github.com/navamuse/FakeMonitor/issues).
>
> **Hecho con IA.** El autor no sabe programar: la idea, las decisiones y las pruebas en un PC real son suyas, y el código se escribió con ayuda de IA (Claude).

### Qué hace

- **Eliges cualquier ventana** en un selector como el de Alt+Tab y pones su copia donde quieras.
- **Usa tu propio navegador**, con tu sesión y tus pestañas. La ventana original se queda donde está.
- **Sigue funcionando aunque minimices o tapes la ventana**, así el video no se detiene mientras juegas.
- **Sin clics por accidente.** Dentro del juego, los clics atraviesan el cuadro. **Ctrl+M** suelta el mouse para usarlo, y Ctrl+M otra vez vuelve al juego. La tecla se puede cambiar.
- **Transparencia ajustable**, hasta 4 cuadros, en español e inglés.
- **No se instala.** Es un solo programa pequeño, sin controladores.

### Cómo se usa

1. Baja el zip desde [Releases](https://github.com/navamuse/FakeMonitor/releases), descomprímelo y abre `FakeMonitor.exe`.
2. Pulsa **Nuevo monitor**, haz clic en el cuadro y elige una ventana.
3. Arrastra el cuadro donde quieras. Desde las orillas cambias el tamaño.
4. Pon el juego en **ventana sin bordes** y a jugar.

Un clic en la imagen trae la ventana original al frente, por ejemplo para pausar el video.

### Ten en cuenta

- Necesita Windows 10 u 11 de 64 bits y el juego en **ventana sin bordes** o en ventana. En pantalla completa exclusiva, el juego puede tapar el cuadro.
- El programa no está firmado, así que Windows puede avisar de "editor desconocido".
- No inyecta nada en el juego ni cambia sus archivos. Aun así, no se puede garantizar que todos los anticheat lo acepten: en juegos online, úsalo bajo tu responsabilidad.
- Mientras la ventana copiada está minimizada o tapada, se asoma una línea fina en el borde derecho de la pantalla. Es lo que la mantiene viva.
- Algunos servicios de streaming bloquean las copias de su video y pueden verse en negro.
- Mientras esté abierto, la tecla elegida (Ctrl+M) no les llega a los demás programas.

### Si algo falla

- Si se cierra de golpe, ábrelo de nuevo: devuelve las ventanas a su lugar.
- Para avisar de un error, [abre un issue](https://github.com/navamuse/FakeMonitor/issues) con tu versión de Windows, el juego y `FakeMonitor.log`. Ese registro no guarda títulos de ventanas ni páginas.

### Apoyar el proyecto

Fake Monitor es gratis. Si te sirve, puedes [invitarme un café en Ko-fi](https://ko-fi.com/navamuse). Es totalmente opcional, y avisar de un error ayuda igual.
