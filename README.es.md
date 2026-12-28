<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="kcd1-coop" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/kcd1-coop/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/kcd1-coop?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Kingdom%20Come:%20Deliverance-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/kingdomcomedeliverance/mods/2571"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · [Polski](README.pl.md) · [Deutsch](README.de.md) · **Español** · [Português (BR)](README.pt-BR.md) · [简体中文](README.zh-CN.md)

**Kingdom Come Co-Deliverance** — cooperativo para el primer **Kingdom Come: Deliverance**: vivid juntos la historia del anfitrión, hasta 4 jugadores.

> **Primera beta pública (v0.4.11) — espera errores.** Hasta ahora se ha probado en un solo PC, con un programa haciendo de 1 a 3 amigos. Nadie la ha probado todavía con varios jugadores reales por Steam, así que puedes ser de los primeros. Si algo se rompe, pulsa F7 → «Enviar el registro al autor» o escribe en la página de Nexus: ayuda mucho.

## Lo que ya funciona
- Hasta 4 jugadores. Se entra con una invitación de Steam o un código de sala, también a mitad de partida. Si el anfitrión se va, otro jugador ocupa su lugar.
- **La historia del anfitrión es compartida:** las misiones y los objetivos empiezan, avanzan y terminan también en tu partida. En los diálogos del anfitrión, los que están cerca votan la respuesta.
- Ves a tus amigos caminar, montar a caballo, luchar y llevar una antorcha, con su propia ropa y sus propias armas.
- Los personajes, los animales, los enemigos y la hora del día se comparten con los amigos cercanos; el botín también se puede compartir, y recibes la mitad de la experiencia de los amigos que tienes al lado.
- Los enemigos se reparten entre todos los jugadores y en todas las pantallas luchan contra el mismo.
- En lugar de morir de un golpe, caes derribado 60 s y un amigo puede levantarte.
- Acércate a un amigo y pulsa **E**: intercambio, duelo con apuesta, dados, carrera, tiro con arco. Hasta puedes robarle del bolsillo.
- «Camaradería»: una rama de habilidades que solo crece jugando juntos, 8 niveles y 8 habilidades.
- Si encarcelan a un amigo, tienes 60 s para pagar su fianza a cualquier guardia.
- Chat, marcas, señales en la brújula, chat de voz (al principio desactivado).
- **Los guardados cooperativos van a una línea de juego aparte**, tus guardados de un jugador se quedan como están.
- En una partida nueva se puede saltar el prólogo.
- Menú y avisos en inglés, ruso, polaco, alemán, checo, español, portugués (Brasil) y chino (simplificado).

## Lo que falta
- Dormir y esperar juntos: si un jugador duerme, el tiempo puede saltar para todos y las misiones con límite de tiempo pueden fallar.
- Ver las escenas juntos: solo la ve quien la empezó, los demás reciben un aviso.
- Las historias de los DLC no se han probado en cooperativo.
- Perder una pelea a puñetazos de una misión todavía cuenta como si te derribara un enemigo. La corrección está en camino.

## Instalación
1. Descomprime el archivo donde quieras y cierra el juego.
2. Ejecuta `install.bat`. Encuentra el juego a través de Steam y primero hace una copia de tus guardados en `Saved Games\kingdomcome_backups`.
3. Inicia el juego desde Steam como siempre. Todos necesitan la misma versión del mod.

Desinstalar: `uninstall.bat`. Tus guardados no se tocan.

## Cómo jugar
1. Todos cargan un guardado posterior al prólogo o empiezan una partida nueva con «Saltar el prólogo: Sí». **Una partida nueva puede borrar los guardados antiguos de su línea:** haz una copia y lee lo que pregunta el juego.
2. Un jugador pulsa **F7** (o Esc → «Cooperativo») y elige «Crear partida para amigos». Ahí aparece el código de la sala.
3. Los demás eligen «Entrar con un código» o aceptan la invitación de Steam. Hay que ser amigo del anfitrión en Steam; para jugar con otros, el anfitrión elige «Crear partida pública».
4. ¿Estáis lejos? F7 → jugadores → nombre del amigo → ir hasta él.

Teclas:
- **F7** — el libro del cooperativo (menú)
- **E** junto a un amigo — hablar con él
- **Y** — chat
- **Botón central del ratón** — marca
- **F8** — seguir a un amigo tras su viaje rápido (en 30 s)

En el libro también hay un «Equipo de probador»: el mejor equipo, 100 000 groschen y todas las habilidades a 20. Cambia a tu personaje para siempre, así que no lo uses si quieres jugar normalmente.

## Informes y registro
Esta beta envía su registro al autor: al iniciar y al salir, cada minuto en cooperativo (cada 3 minutos a solas) y cuando algo se rompe. Antes se eliminan los nombres, el chat, los códigos de sala, los Steam ID, las direcciones y las carpetas, y los volcados de memoria no se envían nunca. Al iniciar, el mod también pregunta a GitHub si hay una versión nueva. Para desactivar los informes, pon esto en `Bin\Win64\co_deliverance.ini`:
```
[telemetry]
send_reports=0
```
Con `send_logs=0` en su lugar solo se desactivan los registros y los informes de errores siguen activos.

## Requisitos
Kingdom Come: Deliverance en Steam, la versión actual (1.9.8). Todos necesitan la misma versión del mod. Otros mods: solo se puede entrar con los que también tenga el anfitrión.

## Licencia
© 2026 ImmortalSouull. Todos los derechos reservados — este mod **no es de código abierto**. Solo se publica aquí en GitHub y en [Nexus Mods](https://www.nexusmods.com/kingdomcomedeliverance/mods/2571). Puedes jugarlo, mostrarlo en vídeos y directos (indica el mod, su autor ImmortalSouull y la página de la que lo descargaste, con un enlace) y añadirlo a colecciones de Nexus. Volver a subirlo, versiones modificadas, traducciones y reutilizar el código requieren mi permiso — Discord: **immortal_souul**. Términos completos: [LICENSE](LICENSE); partes de terceros: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
