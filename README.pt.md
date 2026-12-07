# SA:LAME

[English](README.md) · [Español](README.es.md) · **Português** · [Polski](README.pl.md)

> ## Projeto arquivado: o servidor do Online Races está desligado
> O mod continua instalando, mas não consegue conectar a nenhuma sala. Se alguém da comunidade retomar o projeto e voltar a subir o servidor, isso será anunciado no [Discord](https://discord.gg/DcGSeSgkFG).
>
> Este mod nasceu de noites longas e de uma ideia simples: correr San Andreas não precisava ser algo que se faz sozinho. Foram semanas virando a noite: era a primeira coisa que eu abria ao acordar e a última que fechava. Teve salas caindo no meio da run e madrugadas atrás de um crash que só acontecia em um PC.
>
> Em algum momento, entre tudo isso e coisas que não vêm ao caso, fiquei sem forças. Não aconteceu nada com o projeto nem com ninguém da comunidade. É mais longo e mais meu do que isso, e hoje não tenho de onde tirar o que o mod precisa.
>
> O que eu levo é ter visto vocês correndo juntos Los Santos, Badlands, Las Venturas, All Races e categorias divertidas, conversando no meio da run e disputando um recorde por segundos. E rindo dos bugs: carros próprios que sumiam do nada, ou um fantasma que derrubava as cercas do outro e desequilibrava a run. Isso existiu, e fizemos juntos.
>
> Obrigado a joak0o, aze47, adsharega, terkz, d4n1elit0_xd e a cada um que correu, reportou um bug ou aguentou uma versão quebrada sem reclamar (muito). Um obrigado especial ao EzeKah, que testou tudo, achou bugs que ninguém mais via e trouxe ideias para atrair mais gente. Com certeza esqueci de alguém: desculpa, isso também é pra você.
>
> — evadirlo

[![Última versão](https://img.shields.io/github/v/release/pcamposu/salame-online?label=vers%C3%A3o)](../../releases/latest)
[![Downloads](https://img.shields.io/github/downloads/pcamposu/salame-online/total?label=downloads)](../../releases)
[![GTA San Andreas 1.0 US](https://img.shields.io/badge/GTA%20SA-1.0%20US-orange)](#requisitos)
[![Requer SpeedrunSilentPatchSA](https://img.shields.io/badge/requer-SpeedrunSilentPatchSA-blue)](https://ssp.gta.run/)
[![Discord](https://img.shields.io/badge/Discord-GTA%20Speedrun%20LATAM-5865F2?logo=discord&logoColor=white)](https://discord.gg/DcGSeSgkFG)

**San Andreas: Live Async Multiplayer Engine.** Corridas de speedrun de GTA San Andreas contra outros runners, ao vivo.

O nome diz como funciona. Cada runner joga a própria partida, sem compartilhar o mundo com ninguém (por isso é assíncrono), mas todos largam ao mesmo tempo e se veem na tela enquanto correm (por isso é ao vivo). Os outros aparecem como fantasmas: não batem em você, não causam dano e não mudam nada na sua partida.

SA:LAME é um projeto da comunidade GTA Speedrun LATAM. Qualquer um pode baixar e jogar, não precisa fazer parte da comunidade. No [Discord](https://discord.gg/DcGSeSgkFG) são organizadas corridas, anunciadas novas versões e reportados problemas.

![Menu do Online Races](imagenes/menu.jpg)

O mod adiciona uma opção ao menu do jogo, Online Races. Por ali você entra no lobby, cria ou escolhe uma sala e começa a run com os outros. No final, a sala mostra quem chegou primeiro e com que tempo.

Fora de uma sala, o jogo funciona como sempre.

[Baixar a última versão](../../releases/latest) · [Discord da comunidade](https://discord.gg/DcGSeSgkFG)

## O que inclui

### Lobby e salas

![Lista de salas](imagenes/lobby-pt.png)

- A lista mostra o nome de cada sala, tipo de run, jogadores, líder, senha e estado.
- Você pode criar sua própria sala, com senha e tempo limite.
- O jogo pede seu nome uma vez só, dentro do menu, e lembra dele. Dois jogadores podem usar o mesmo nome: cada um leva um número do lado, por exemplo `ana (12)`.
- Uma sala aceita até 1000 jogadores. Seu jogo só desenha os jogadores que estão perto de você.
- Se o líder sair, a sala escolhe outro. Quando fica vazia, é apagada.

![Criar sala](imagenes/crear-sala-pt.png)

### Idiomas

O mod está em português, inglês, espanhol e polonês. Escolha em IDIOMA, acima da lista de salas.

### Tipos de run

- JOGO COMPLETO e LOS SANTOS começam de um jogo novo.
- BADLANDS, SAN FIERRO, DESERT, LAS VENTURAS e RTLS começam de um save fixo do segmento.
- ALL RACES: é preciso vencer todas as corridas, na ordem que você quiser.

O save e o replay de cada segmento são baixados sozinhos quando você entra na sala. Não precisa copiar arquivos nem mexer nos seus saves.

### Antes de começar

![Sala esperando](imagenes/sala-pt.png)

- Cada jogador marca ESTOU PRONTO e o líder inicia a run. Ao lado de cada nome aparece o ping.
- Em REGRAS, o líder muda o tipo de run, o tempo limite e a senha.
- Há uma contagem regressiva de 3 segundos e todos carregam o jogo ao mesmo tempo.

![Contagem regressiva](imagenes/cuenta-regresiva.jpg)

### Durante a run

![Largada](imagenes/largada.png)

- Você vê os outros runners como fantasmas, com o nome e um ponto no radar.
- O relógio da corrida fica no alto da tela.
- À direita, a classificação ao vivo, como no LiveSplit: posição, tempos e missões. F8 alterna entre completa, sem missões ou curta.
- F9 esconde os outros jogadores. F10 esconde o chat, a classificação e os avisos, se você quiser correr sem distrações.
- Para resetar, use Carregar jogo no slot 8 se estiver num segmento, ou Novo jogo em JOGO COMPLETO e LOS SANTOS. Mais detalhes em [Saves e replays numa sala](#saves-e-replays-numa-sala).
- Salvar e carregar seus próprios jogos durante a run vale. Se você carregar um save de fora da run, fica DNF.
- F1, F2 e F3 funcionam como no jogo normal, com um replay próprio da run.
- Você pode deixar a janela do jogo em segundo plano e a sala continua ativa.
- Se a internet cair, o jogo reconecta sozinho e o servidor guarda seu lugar por 30 segundos. Seu tempo continua correndo e os outros veem que você caiu e voltou.

![Em corrida](imagenes/en-carrera.png)

### Personalizar

![Personalizar](imagenes/personalizar-pt.png)

No Online, PERSONALIZAR abre um jogo de teste com um CJ de exemplo. Lá você pode:

- Arrastar o chat, a classificação, os avisos e os controles para outro lugar, e mudar o tamanho com a roda do mouse ou pelo canto. Clique direito devolve o painel ao lugar.
- Escolher o quanto os fantasmas aparecem: corpo, carro, nome, barras e estrelas.
- Trocar as teclas do chat, da classificação e de esconder jogadores ou a interface.

Salvar e sair aplica as mudanças. Sair sem salvar descarta.

### Saves e replays numa sala

Um segmento é como começar a run pela metade: você chega com um save e um replay que já existiam no seu disco. A sala te dá os dois. Seus arquivos de sempre não são tocados.

**O save: slot 8**

- Ao entrar numa sala de segmento, o slot 8 do menu Carregar jogo mostra o save do segmento, não o seu.
- A run começa carregando esse save. Para resetar, abra Carregar jogo e escolha o slot 8: você volta ao início do segmento.
- Se você salvar durante a run, o save vai para os seus slots reais. Ao carregar o slot 8 de novo na sala, carrega outra vez o save do segmento.
- Quando você sai da sala, o slot 8 volta a mostrar o seu jogo.

**O replay: F1, F2 e F3**

- F1 reproduz os últimos segundos que você acabou de jogar.
- F2 guarda essa gravação.
- F3 reproduz a gravação guardada.

Dentro de uma sala, F2 e F3 usam um replay da run, separado do seu `replay.rep`:

- No começo, esse replay é o do segmento. Se você apertar F3 sem ter gravado nada, vê esse.
- Se gravar com F2 (por exemplo, uma PCJ em Life's a Beach ou bem num fade), F3 reproduz a sua gravação.
- Cada reset, seja carregar o slot 8 ou Novo jogo, volta a pôr o replay do segmento. O que você gravou com F2 se perde, como se começasse a run de novo.
- Em JOGO COMPLETO e LOS SANTOS não há replay de segmento: F3 não reproduz nada até você gravar algo com F2.
- Os outros runners não aparecem nos seus replays: nem são gravados nem aparecem enquanto você assiste a um. Eles veem sua última posição até o replay acabar.
- Quando você sai da sala, F2 e F3 voltam a usar o seu `replay.rep` de sempre.

### Chat

No menu da sala, aperte Y para escrever. Durante a run, aperte T. É a mesma conversa nos dois lugares, e mensagens longas passam para a linha seguinte sem serem cortadas.

### Chegada e resultados

- O mod detecta quando você chega ao fim de cada tipo de run, por exemplo o Mission Passed da última missão do segmento.
- O servidor marca o tempo, igual para todos.
- Quando alguém termina, aparece um aviso na tela. No final aparece a tabela de resultados.
- Quando o primeiro chega, o resto tem 10 minutos. Quem não terminar fica DNF.
- Seis segundos depois do fim, todos voltam ao menu da sala para a próxima run.

## Instalação

### Requisitos

- GTA San Andreas para PC, versão 1.0 US.
- SpeedrunSilentPatchSA, que se baixa em [ssp.gta.run](https://ssp.gta.run/). Sem ele, o menu mostra *Online Races (needs SSP)* em vermelho e não deixa entrar.

### Passos

1. Instale o SpeedrunSilentPatchSA seguindo as instruções de [ssp.gta.run](https://ssp.gta.run/).
2. Baixe `salame-X.Y.Z.asi` em [Releases](../../releases/latest).
3. Copie o arquivo para a pasta `scripts` do jogo. Se ela não existir, crie ao lado do `gta_sa.exe`.
4. Abra o jogo, aperte Esc e entre em Online Races.
5. Escreva seu nome e escolha uma sala.

Para atualizar, apague o `.asi` antigo de `scripts` e copie o novo. O servidor não aceita versões antigas: se a sua não bater, o jogo avisa se você precisa atualizar o mod ou se o servidor ainda não foi atualizado.

Para desinstalar, apague o `.asi` da pasta `scripts`.

## Perguntas

**Ele mexe nos meus saves ou no meu replay?**
Não. Os saves e replays dos segmentos ficam guardados à parte. Ao sair da sala, o slot 8 volta a mostrar o seu jogo e F2/F3 voltam a usar o seu `replay.rep`.

**Muda alguma coisa se eu jogar sozinho?**
Não. Enquanto você não estiver numa sala, o jogo funciona como sempre.

**Preciso estar na comunidade para jogar?**
Não. Qualquer um que baixar o `.asi` pode entrar nas salas. O Discord serve para achar gente para correr junto.

**Onde reporto problemas ou sugiro ideias?**
No [Discord da comunidade](https://discord.gg/DcGSeSgkFG).

## Licença

SA:LAME é software fechado. Qualquer um pode baixar e usar de graça. Não é permitido redistribuir, modificar nem vender. Os detalhes estão em [LICENSE](LICENSE).
