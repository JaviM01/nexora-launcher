<img src="icono.png" width="96" alt="Nexora logo">

# Nexora Launcher

**English** | [Español](#español)

All your PC games in a single window, in a tiny app written in Rust. When you open one, the window closes, so it uses almost nothing while you play.

**[Download nexora-setup.exe](https://github.com/JaviM01/nexora-launcher/releases/latest/download/nexora-setup.exe)** (under 1 MB, for 64-bit Windows 10 and 11)

- Automatically finds your Steam, Epic, Riot, Xbox, EA, Ubisoft, Battle.net and GOG games, plus Roblox, Minecraft, Lunar Client and others.
- Adds a banner to each game and keeps your favorites at the top.
- Add any other game: pick its `.exe` or drag it into the window.
- Opens with the keyboard shortcut you choose.
- Updates itself.
- Available in English and Spanish.

### Built in Rust to be light

Nexora is a native Windows app written in Rust. There is no browser inside, no Electron and nothing extra to install.

| | |
|---|---|
| **While you play** | About 2 MB of RAM and 0% CPU: the window closes completely |
| **In the background** | A tiny windowless process that starts with Windows and only waits for your shortcut, so it always responds. It doesn't open over a full-screen game. You can turn it off in Settings and let Windows handle the shortcut |
| **While open** | About 26 MB of RAM and 0% CPU when idle |
| **Opening it** | About 0.15 seconds |
| **Size** | Under 1 MB |

Measured on our own PC with 16 games: background use with version 0.8.0, the rest with 0.6.0. Your numbers may vary slightly.

### If Windows shows a warning when installing

You may see "Windows protected your PC", because the app does not have a paid certificate. Click **More info**, then **Run anyway**.

### What data it sends

No accounts and no statistics. Nexora only goes online to check for a new version (GitHub) and to download your games' banners. To find them, it looks up each game's name, including the ones you add by hand, on Steam, Epic, GOG and Microsoft, or downloads the image from its creator's website.

### Uninstalling

In Windows, go to **Settings > Apps > Installed apps > Nexora Launcher > Uninstall**.

---

## Español

Todos tus juegos de PC en una sola ventana, con un programa diminuto hecho en Rust. Al abrir uno, la ventana se cierra: casi no gasta nada mientras juegas.

**[Descargar nexora-setup.exe](https://github.com/JaviM01/nexora-launcher/releases/latest/download/nexora-setup.exe)** (menos de 1 MB, para Windows 10 y 11 de 64 bits)

- Encuentra solos los juegos de Steam, Epic, Riot, Xbox, EA, Ubisoft, Battle.net y GOG, además de Roblox, Minecraft, Lunar Client y otros.
- Pone el banner de cada juego y deja tus favoritos siempre al principio.
- Puedes añadir cualquier otro juego: elige su `.exe` o arrástralo a la ventana.
- Se abre con el atajo de teclado que tú elijas.
- Se actualiza sola.
- Disponible en español e inglés.

### Hecho en Rust para que no pese

Nexora es un programa nativo de Windows escrito en Rust. No lleva un navegador dentro, no usa Electron y no hay que instalar nada más.

| | |
|---|---|
| **Mientras juegas** | Unos 2 MB de RAM y 0 % de CPU: la ventana se cierra del todo |
| **En segundo plano** | Un proceso diminuto y sin ventana que arranca con Windows y solo espera tu atajo, para que responda siempre. No se abre encima de un juego a pantalla completa. Se puede quitar en Ajustes y dejarle el atajo a Windows |
| **Abierta** | Unos 26 MB de RAM y 0 % de CPU en reposo |
| **Al abrirla** | Unos 0,15 segundos |
| **Tamaño** | Menos de 1 MB |

Medido en nuestro PC con 16 juegos: el segundo plano con la versión 0.8.0 y lo demás con la 0.6.0. En el tuyo puede variar un poco.

### Si Windows avisa al instalar

Puede salir «Windows protegió su PC», porque el programa no lleva un certificado de pago. Pulsa **Más información** y después **Ejecutar de todas formas**.

### Qué datos envía

No hay cuentas ni estadísticas. Nexora solo se conecta a internet para mirar si hay una versión nueva (GitHub) y para descargar los banners de tus juegos. Para encontrarlos busca el nombre de cada juego, también de los que añadas a mano, en Steam, Epic, GOG y Microsoft, o baja la imagen de la web de su creador.

### Quitarla

En Windows, **Configuración > Aplicaciones > Aplicaciones instaladas > Nexora Launcher > Desinstalar**.
