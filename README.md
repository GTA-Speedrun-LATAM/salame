# SA:LAME

**San Andreas: Live Async Multiplayer Engine.** Carreras de speedrun de GTA San Andreas contra otros runners, en vivo.

El nombre describe cómo funciona. Cada runner juega su propia partida, sin compartir mundo con nadie (por eso es asíncrono), pero todos salen al mismo tiempo y se ven en pantalla mientras corren (por eso es en vivo). Los demás aparecen como fantasmas: no chocan contigo, no te hacen daño y no cambian nada de tu partida.

SA:LAME es un proyecto de la comunidad GTA Speedrun LATAM y es de uso exclusivo para sus miembros. Para jugar, entra al [Discord](https://discord.gg/DcGSeSgkFG).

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
- Para resetear, usa Cargar partida en el slot 8 si corres un segmento, o Nueva partida en FULL RUN y LOS SANTOS. La sala te lo recuerda en pantalla.
- El botón de replay del juego reproduce el replay del segmento. Sirve para saltarte los fundidos entre cinemáticas.
- Puedes dejar la ventana del juego en segundo plano y la sala sigue activa.
- Si se te corta internet, el juego se reconecta solo y el servidor te guarda el lugar durante 30 segundos. Tu tiempo sigue corriendo y los demás ven que perdiste la conexión y que volviste.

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

**¿Modifica mis partidas guardadas?**
No. Los saves de los segmentos se guardan aparte, y el slot 8 vuelve a mostrar tu partida cuando sales de la sala.

**¿Cambia algo si juego solo?**
No. Mientras no estés en una sala, el juego funciona igual que siempre.

**¿Puedo usarlo fuera de la comunidad?**
No. SA:LAME es exclusivo de la comunidad GTA Speedrun LATAM.

**¿Dónde reporto problemas o propongo ideas?**
En el [Discord de la comunidad](https://discord.gg/DcGSeSgkFG).

## Licencia

SA:LAME es software cerrado. Los miembros de la comunidad pueden descargarlo y usarlo gratis. No se permite redistribuirlo, modificarlo ni venderlo. Los detalles están en [LICENSE](LICENSE).
