# SA:LAME

Carreras de speedrun de GTA San Andreas en tiempo real, con otros runners en la misma partida.

![Menú de Online Races](imagenes/menu.jpg)

SA:LAME agrega una opción nueva al menú del juego: **Online Races**. Desde ahí entras a un lobby, armas o eliges una sala y arrancas la run junto a los demás. Todos salen en el mismo segundo y ves a los otros jugadores como fantasmas mientras corres. Al final, la sala te muestra quién llegó primero y con qué tiempo.

Fuera de una sala, el juego queda igual que siempre.

[Descargar la última versión](../../releases/latest) · [Comunidad en Discord](https://discord.gg/DcGSeSgkFG)

## Qué trae

### Lobby y salas

![Lista de salas](imagenes/salas.png)

- Lista de salas con nombre, tipo de run, jugadores, líder y estado.
- Creas tu sala en segundos y le puedes poner clave.
- Tu nombre se pide una vez dentro del menú y queda guardado.
- Si el líder se va, la sala elige a otro. Cuando se vacía, se borra sola.

### Tipos de run

- **FULL RUN** y **LOS SANTOS**, que empiezan desde una partida nueva.
- **BADLANDS**, **SAN FIERRO**, **DESERT**, **LAS VENTURAS** y **RTLS**, que empiezan desde un save fijo del segmento.

Los saves y replays de cada segmento se descargan solos al entrar a la sala. No tienes que copiar ningún archivo ni tocar tus partidas guardadas.

### Antes de largar

![Sala esperando](imagenes/sala.png)

- Cada jugador marca **LISTO** y el líder aprieta **ARRANCAR**.
- En **REGLAS** el líder cambia el tipo de run, el tiempo límite y la clave.
- Cuenta regresiva de 3 segundos y todos cargan la partida a la vez.

![Cuenta regresiva](imagenes/cuenta-regresiva.jpg)

### Durante la run

![Dos jugadores en Angel Pine](imagenes/dos-jugadores.png)

- Ves a los demás runners como fantasmas con su nombre y su punto en el radar. No chocan, no hacen daño y no tocan nada de tu partida.
- Reloj de la carrera arriba en pantalla.
- **F10** esconde fantasmas, chat y avisos si quieres correr concentrado.
- Para resetear: **Cargar partida, slot 8** en los segmentos, o **Nueva partida** en FULL RUN y LOS SANTOS. La sala te lo recuerda en pantalla.
- El botón de replay del juego reproduce el replay del segmento, útil para saltarse fades entre cutscenes.
- Puedes dejar la ventana del juego atrás y la sala sigue viva.

### Chat

![Chat](imagenes/chat.jpg)

Apretando **Y** escribes al resto de la sala, también en medio de la run.

### Meta y resultados

- El mod detecta solo cuando llegas a la meta de cada tipo de run (por ejemplo, el Mission Passed de la última misión del segmento).
- El tiempo lo marca el servidor, igual para todos.
- Avisos en pantalla cuando alguien termina y tabla de resultados al final.
- Cuando termina el primero, el resto tiene 10 minutos. Quien no llegue queda como DNF.
- Seis segundos después de terminar, todos vuelven al menú de la sala para la siguiente.

## Instalación

### Lo que necesitas

- GTA San Andreas para PC, versión **1.0 US**.
- **SpeedrunSilentPatchSA**, desde [ssp.gta.run](https://ssp.gta.run/). Sin él, Online Races aparece en rojo como *DISABLED RACES* y no te deja entrar.

### Pasos

1. Instala SpeedrunSilentPatchSA en tu juego siguiendo las instrucciones de [ssp.gta.run](https://ssp.gta.run/).
2. Descarga `salame-X.Y.Z.asi` desde [Releases](../../releases/latest).
3. Cópialo dentro de la carpeta `scripts` de tu juego. Si no existe, créala al lado de `gta_sa.exe`.
4. Abre el juego, aprieta Esc y entra a **Online Races**.
5. Escribe tu nombre y elige una sala.

Para actualizar, borra el `.asi` viejo de `scripts` y copia el nuevo. Con una versión vieja el servidor no te deja conectar, así que conviene revisar Releases de vez en cuando o seguir los anuncios en Discord.

Para desinstalar, borra el `.asi` de la carpeta `scripts`.

## Preguntas

**¿Toca mis partidas guardadas?**
No. Los saves de los segmentos se guardan aparte, y el slot 8 vuelve a mostrar tu partida cuando sales de la sala.

**¿Cambia algo cuando juego solo?**
No. Mientras no estés en una sala, el juego funciona igual que siempre.

**¿Dónde reporto problemas o propongo ideas?**
En el [Discord de la comunidad](https://discord.gg/DcGSeSgkFG).

## Licencia

SA:LAME es software cerrado. Puedes descargarlo y usarlo gratis. No está permitido redistribuirlo, modificarlo ni venderlo. Detalle en [LICENSE](LICENSE).
