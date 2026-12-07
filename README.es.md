# SA:LAME

[English](README.md) · **Español** · [Português](README.pt.md) · [Polski](README.pl.md)

> ## Proyecto archivado: el servidor de Online Races está apagado
> El mod se instala igual, pero no puede conectar a ninguna sala. Si alguien de la comunidad lo retoma y vuelve a levantar el servidor, se anunciará en el [Discord](https://discord.gg/DcGSeSgkFG).
>
> Este mod nació de noches largas y de una idea simple: que correr San Andreas dejara de ser algo que se hace solo. Fueron semanas de trasnochar: era lo primero que abría al despertar y lo último que cerraba. Hubo salas que se caían a mitad de run y madrugadas buscando un crash que solo pasaba en una PC.
>
> En algún punto, entre todo eso y cosas que no vienen al caso, me quedé sin fuerzas. No pasó nada con el proyecto ni con nadie de la comunidad. Es más largo y más mío que eso, y hoy no tengo de dónde sacar lo que el mod necesita.
>
> Lo que sí me llevo es haberlos visto runnear juntos Los Santos, Badlands, Las Venturas, All Races y categorías divertidas, chatear en plena run y pelearse un récord por segundos. También reírnos de los bugs: autos propios que se despawneaban de la nada, o un fantasma que tumbaba las vallas del otro y le desbalanceaba la run. Eso existió, y lo hicimos entre todos.
>
> Gracias a joak0o, aze47, adsharega, terkz, d4n1elit0_xd y a cada uno que corrió, reportó un bug o aguantó una versión rota sin quejarse (mucho). Gracias especiales a EzeKah, que probó todo, encontró bugs que nadie más veía y trajo ideas para que se sumara más gente. Seguro me olvido de alguien: perdón, también va para ti.
>
> — evadirlo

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

![Lista de salas](imagenes/lobby-es.png)

- La lista muestra cada sala con su nombre, tipo de run, jugadores, líder, si tiene clave y su estado.
- Puedes crear tu propia sala, ponerle clave y un tiempo límite.
- El juego te pide tu nombre una sola vez, dentro del menú, y lo recuerda. Dos jugadores pueden usar el mismo nombre: cada uno lleva un número al lado, por ejemplo `ana (12)`.
- Una sala admite hasta 1000 jugadores. Tu juego solo dibuja a los jugadores que tienes cerca.
- Si el líder se va, la sala elige a otro. Cuando queda vacía, se borra.

![Crear sala](imagenes/crear-sala-es.png)

### Idiomas

El mod está en español, inglés, portugués y polaco. Se elige en IDIOMA, arriba de la lista de salas.

### Tipos de run

- PARTIDA COMPLETA y LOS SANTOS empiezan desde una partida nueva.
- BADLANDS, SAN FIERRO, DESERT, LAS VENTURAS y RTLS empiezan desde un save fijo del segmento.
- ALL RACES: hay que ganar todas las carreras, en el orden que quieras.

El save y el replay de cada segmento se descargan solos cuando entras a la sala. No necesitas copiar archivos ni tocar tus partidas guardadas.

### Antes de empezar

![Sala esperando](imagenes/sala-pt.png)

- Cada jugador marca ESTOY LISTO y el líder arranca la run. Al lado de cada nombre se ve su ping.
- En REGLAS, el líder cambia el tipo de run, el tiempo límite y la clave.
- Hay una cuenta regresiva de 3 segundos y todos cargan la partida a la vez.

![Cuenta regresiva](imagenes/cuenta-regresiva.jpg)

### Durante la run

![Largada](imagenes/largada.png)

- Ves a los demás runners como fantasmas, con su nombre y su punto en el radar.
- El reloj de la carrera está arriba en la pantalla.
- A la derecha, una tabla de posiciones en vivo, como en LiveSplit: puesto, tiempos y misiones. F8 la cambia entre completa, sin misiones o corta.
- F9 oculta a los demás jugadores. F10 oculta el chat, la tabla y los avisos, por si quieres correr sin distracciones.
- Para resetear, usa Cargar partida en el slot 8 si corres un segmento, o Nueva partida en PARTIDA COMPLETA y LOS SANTOS. Más detalles en [Saves y replays en una sala](#saves-y-replays-en-una-sala).
- Guardar y cargar tus propias partidas durante la run vale. Si cargas una partida de afuera de la run, quedas DNF.
- F1, F2 y F3 funcionan igual que en el juego normal, con un replay propio de la run.
- Puedes dejar la ventana del juego en segundo plano y la sala sigue activa.
- Si se te corta internet, el juego se reconecta solo y el servidor te guarda el lugar durante 30 segundos. Tu tiempo sigue corriendo y los demás ven que perdiste la conexión y que volviste.

![En carrera](imagenes/en-carrera.png)

### Personalizar

![Personalizar](imagenes/personalizar-en.png)

En Online, PERSONALIZAR abre una partida de prueba con un CJ de ejemplo. Ahí puedes:

- Arrastrar el chat, la tabla, los avisos y los controles a otro lugar, y cambiarles el tamaño con la rueda o la esquina. Clic derecho vuelve un panel a su lugar.
- Elegir qué tan visibles son los fantasmas, sus autos, sus nombres, sus barras y sus estrellas.
- Cambiar las teclas del chat, de la tabla y de ocultar jugadores o interfaz.

Guardar y salir aplica los cambios. Salir sin guardar los descarta.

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

- Al empezar, ese replay es el del segmento. Si presionas F3 sin haber grabado nada, ves ese.
- Si grabas con F2 (por ejemplo, una PCJ en Life's a Beach o justo un fundido), F3 reproduce tu grabación.
- Cada reset, sea cargar el slot 8 o Nueva partida, vuelve a poner el replay del segmento. Lo que grabaste con F2 se pierde, igual que si empezaras la run de nuevo.
- En PARTIDA COMPLETA y LOS SANTOS no hay replay de segmento: F3 no reproduce nada hasta que grabes algo con F2.
- Los otros runners no aparecen en tus replays: ni se graban ni se ven mientras miras uno. Ellos ven tu última posición hasta que termina.
- Cuando sales de la sala, F2 y F3 vuelven a usar tu `replay.rep` de siempre.

### Chat

En el menú de la sala, presiona Y para escribir. Durante la run, presiona T. Es la misma conversación en los dos lugares, y los mensajes largos pasan a la línea siguiente sin cortarse.

### Meta y resultados

- El mod detecta cuándo llegas a la meta de cada tipo de run, por ejemplo el Mission Passed de la última misión del segmento.
- El servidor marca el tiempo, igual para todos.
- Cuando alguien termina, aparece un aviso en pantalla. Al final se muestra la tabla de resultados.
- Cuando llega el primero, el resto tiene 10 minutos. Quien no termine queda como DNF.
- Seis segundos después del final, todos vuelven al menú de la sala para la siguiente run.

## Instalación

### Requisitos

- GTA San Andreas para PC, versión 1.0 US.
- SpeedrunSilentPatchSA, que se descarga en [ssp.gta.run](https://ssp.gta.run/). Sin él, el menú muestra *Online Races (needs SSP)* en rojo y no te deja entrar.

### Pasos

1. Instala SpeedrunSilentPatchSA siguiendo las instrucciones de [ssp.gta.run](https://ssp.gta.run/).
2. Descarga `salame-X.Y.Z.asi` desde [Releases](../../releases/latest).
3. Copia el archivo en la carpeta `scripts` del juego. Si no existe, créala junto a `gta_sa.exe`.
4. Abre el juego, presiona Esc y entra a Online Races.
5. Escribe tu nombre y elige una sala.

Para actualizar, borra el `.asi` anterior de `scripts` y copia el nuevo. El servidor no acepta versiones viejas: si tu versión no coincide, el juego te avisa si tienes que actualizar el mod o si el servidor todavía no se actualizó.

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
