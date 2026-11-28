# SA:LAME

[![Última versión](https://img.shields.io/github/v/release/pcamposu/salame-online?label=versi%C3%B3n)](../../releases/latest)
[![Descargas](https://img.shields.io/github/downloads/pcamposu/salame-online/total?label=descargas)](../../releases)
[![GTA San Andreas 1.0 US](https://img.shields.io/badge/GTA%20SA-1.0%20US-orange)](#requisitos)
[![Requiere SpeedrunSilentPatchSA](https://img.shields.io/badge/requiere-SpeedrunSilentPatchSA-blue)](https://ssp.gta.run/)
[![Discord](https://img.shields.io/badge/Discord-GTA%20Speedrun%20LATAM-5865F2?logo=discord&logoColor=white)](https://discord.gg/DcGSeSgkFG)

**San Andreas: Live Async Multiplayer Engine.** Carreras de speedrun de GTA San Andreas contra otros runners, en vivo.

El nombre describe cómo funciona. Cada runner juega su propia partida, sin compartir mundo con nadie (por eso es asíncrono), pero todos salen al mismo tiempo y se ven en pantalla mientras corren (por eso es en vivo). Los demás aparecen como fantasmas: no chocan contigo, no te hacen daño y no cambian nada de tu partida.

SA:LAME es un proyecto de la comunidad GTA Speedrun LATAM. Cualquiera puede descargarlo y jugar, no hace falta ser parte de la comunidad. En el [Discord](https://discord.gg/DcGSeSgkFG) se organizan carreras, se anuncian versiones nuevas y se reportan problemas.

![Menú de Online Races](imagenes/menu.jpg)

El mod agrega una opción al menú del juego, Online Races. Desde ahí entras al lobby, creas una sala o eliges una, y empiezas la run con los demás. Al final, la sala muestra quién llegó primero y con qué tiempo.

Fuera de una sala, el juego funciona igual que siempre.

[Descargar la última versión](../../releases/latest) · [Discord de la comunidad](https://discord.gg/DcGSeSgkFG)

## Qué incluye

### Lobby y salas

![Lista de salas](imagenes/salas.png)

- La lista muestra cada sala con su nombre, tipo de run, jugadores, líder y estado.
- Puedes crear tu propia sala y ponerle clave.
- El juego te pide tu nombre una sola vez, dentro del menú, y lo recuerda.
- Si el líder se va, la sala elige a otro. Cuando queda vacía, se borra.

### Tipos de run

- FULL RUN y LOS SANTOS empiezan desde una partida nueva.
- BADLANDS, SAN FIERRO, DESERT, LAS VENTURAS y RTLS empiezan desde un save fijo del segmento.

El save y el replay de cada segmento se descargan solos cuando entras a la sala. No necesitas copiar archivos ni tocar tus partidas guardadas.

### Antes de empezar

![Sala esperando](imagenes/sala.png)

- Cada jugador marca LISTO y el líder presiona ARRANCAR.
- En REGLAS, el líder cambia el tipo de run, el tiempo límite y la clave.
- Hay una cuenta regresiva de 3 segundos y todos cargan la partida a la vez.

![Cuenta regresiva](imagenes/cuenta-regresiva.jpg)

### Durante la run

![Dos jugadores en Angel Pine](imagenes/dos-jugadores.png)

- Ves a los demás runners como fantasmas, con su nombre y su punto en el radar.
- El reloj de la carrera está arriba en la pantalla.
- F10 oculta los fantasmas, el chat y los avisos, por si quieres correr sin distracciones.
- Para resetear, usa Cargar partida en el slot 8 si corres un segmento, o Nueva partida en FULL RUN y LOS SANTOS. Más detalles en [Saves y replays en una sala](#saves-y-replays-en-una-sala).
- F1, F2 y F3 funcionan igual que en el juego normal, con un replay propio de la run.
- Puedes dejar la ventana del juego en segundo plano y la sala sigue activa.
- Si se te corta internet, el juego se reconecta solo y el servidor te guarda el lugar durante 30 segundos. Tu tiempo sigue corriendo y los demás ven que perdiste la conexión y que volviste.

### Saves y replays en una sala

Un segmento es como empezar la run desde la mitad: llegas con un save y con un replay que ya existían en tu disco. La sala te da los dos. Tus archivos de siempre no se tocan.

**El save: slot 8**

- Al entrar a una sala de segmento, el slot 8 del menú Cargar partida muestra el save del segmento, no el tuyo.
- La run empieza cargando ese save. Para resetear, abre Cargar partida y elige el slot 8: vuelves al inicio del segmento.
- Si guardas la partida durante la run, se escribe en tus slots reales. Al volver a cargar el slot 8 en la sala, carga otra vez el save del segmento.
- Cuando sales de la sala, el slot 8 vuelve a mostrar tu propia partida.

**El replay: F1, F2 y F3**

- F1 reproduce los últimos segundos que acabas de jugar.
- F2 guarda esa grabación.
- F3 reproduce la grabación guardada.

Dentro de una sala, F2 y F3 usan un replay de la run, separado de tu `replay.rep`:

- Al empezar, ese replay es el del segmento, grabado para saltar los fundidos. Si presionas F3 sin haber grabado nada, ves ese.
- Si grabas con F2 (por ejemplo, una PCJ en Life's a Beach o justo un fundido), F3 reproduce tu grabación.
- Cada reset, sea cargar el slot 8 o Nueva partida, vuelve a poner el replay del segmento. Lo que grabaste con F2 se pierde, igual que si empezaras la run de nuevo.
- En FULL RUN y LOS SANTOS no hay replay de segmento: F3 no reproduce nada hasta que grabes algo con F2.
- Los otros runners no aparecen en tus replays: ni se graban ni se ven mientras miras uno. Ellos ven tu última posición hasta que termina.
- Cuando sales de la sala, F2 y F3 vuelven a usar tu `replay.rep` de siempre.

### Chat

![Chat](imagenes/chat.jpg)

Presiona Y para escribirle al resto de la sala, también en medio de la run.

### Meta y resultados

- El mod detecta cuándo llegas a la meta de cada tipo de run, por ejemplo el Mission Passed de la última misión del segmento.
- El servidor marca el tiempo, igual para todos.
- Cuando alguien termina, aparece un aviso en pantalla. Al final se muestra la tabla de resultados.
- Cuando llega el primero, el resto tiene 10 minutos. Quien no termine queda como DNF.
- Seis segundos después del final, todos vuelven al menú de la sala para la siguiente run.

## Instalación

### Requisitos

- GTA San Andreas para PC, versión 1.0 US.
- SpeedrunSilentPatchSA, que se descarga en [ssp.gta.run](https://ssp.gta.run/). Sin él, Online Races aparece en rojo como *DISABLED RACES* y no te deja entrar.

### Pasos

1. Instala SpeedrunSilentPatchSA siguiendo las instrucciones de [ssp.gta.run](https://ssp.gta.run/).
2. Descarga `salame-X.Y.Z.asi` desde [Releases](../../releases/latest).
3. Copia el archivo en la carpeta `scripts` del juego. Si no existe, créala junto a `gta_sa.exe`.
4. Abre el juego, presiona Esc y entra a Online Races.
5. Escribe tu nombre y elige una sala.

Para actualizar, borra el `.asi` anterior de `scripts` y copia el nuevo. El servidor no acepta versiones viejas, así que revisa Releases de vez en cuando o sigue los anuncios en Discord.

Para desinstalar, borra el `.asi` de la carpeta `scripts`.

## Preguntas

**¿Modifica mis partidas guardadas o mi replay?**
No. Los saves y replays de los segmentos se guardan aparte. Al salir de la sala, el slot 8 vuelve a mostrar tu partida y F2/F3 vuelven a usar tu `replay.rep`.

**¿Cambia algo si juego solo?**
No. Mientras no estés en una sala, el juego funciona igual que siempre.

**¿Tengo que estar en la comunidad para jugar?**
No. Cualquiera que descargue el `.asi` puede entrar a las salas. El Discord sirve para encontrar gente con quien correr.

**¿Dónde reporto problemas o propongo ideas?**
En el [Discord de la comunidad](https://discord.gg/DcGSeSgkFG).

## Licencia

SA:LAME es software cerrado. Cualquiera puede descargarlo y usarlo gratis. No se permite redistribuirlo, modificarlo ni venderlo. Los detalles están en [LICENSE](LICENSE).
