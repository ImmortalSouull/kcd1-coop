<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="kcd1-coop" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/kcd1-coop/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/kcd1-coop?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Kingdom%20Come:%20Deliverance-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/kingdomcomedeliverance/mods/2571"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · [Polski](README.pl.md) · [Deutsch](README.de.md) · [Español](README.es.md) · **Português (BR)** · [简体中文](README.zh-CN.md)

**Kingdom Come Co-Deliverance** — cooperativo para o primeiro **Kingdom Come: Deliverance**: vivam juntos a história do anfitrião, até 4 jogadores.

> **Primeira beta pública (v0.4.11) — espere bugs.** Até agora o mod foi testado em um único PC, com um programa fazendo o papel de 1 a 3 amigos. Ninguém ainda o experimentou com vários jogadores reais pelo Steam, então você pode ser um dos primeiros. Se algo quebrar, aperte F7 → "Enviar o log ao autor" ou escreva na página do Nexus: ajuda muito.

## O que já funciona
- Até 4 jogadores. Entrada por convite do Steam ou código da sala, também no meio do jogo. Se o anfitrião sair, outro jogador assume.
- **A história do anfitrião é compartilhada:** missões e objetivos começam, avançam e terminam também no seu jogo. Nos diálogos do anfitrião, quem está perto vota na resposta.
- Você vê seus amigos andando, cavalgando, lutando e carregando uma tocha, com as próprias roupas e armas.
- Personagens, animais, inimigos e a hora do dia são compartilhados com os amigos por perto; o saque também pode ser compartilhado, e você ganha metade da experiência dos amigos ao seu lado.
- Os inimigos se dividem entre todos os jogadores e lutam com o mesmo em todas as telas.
- Em vez de morrer com um golpe, você cai por 60 s e um amigo pode levantá-lo.
- Chegue perto de um amigo e aperte **E**: troca, duelo com aposta, dados, corrida, arco e flecha. Dá até para bater a carteira dele.
- "Companheirismo": um ramo de habilidades que só cresce jogando juntos, 8 níveis e 8 habilidades.
- Se um amigo for preso, você tem 60 s para pagar a fiança a qualquer guarda.
- Chat, marcações, sinais na bússola, chat de voz (desligado no começo).
- **Os saves cooperativos vão para uma linha de jogo separada**, seus saves de um jogador ficam como estão.
- Em um novo jogo dá para pular o prólogo.
- Menu e avisos em inglês, russo, polonês, alemão, tcheco, espanhol, português (Brasil) e chinês (simplificado).

## O que ainda falta
- Dormir e esperar juntos: se um jogador dorme, o tempo pode pular para todos, e missões com limite de tempo podem falhar.
- Assistir às cenas juntos: só vê quem a iniciou, os outros recebem um aviso.
- As histórias das DLCs não foram testadas no cooperativo.
- Perder uma briga de socos de missão ainda conta como ser derrubado por um inimigo. A correção está a caminho.

## Instalação
1. Extraia o arquivo onde quiser e feche o jogo.
2. Execute `install.bat`. Ele encontra o jogo pelo Steam e antes faz uma cópia dos seus saves em `Saved Games\kingdomcome_backups`.
3. Inicie o jogo pelo Steam como sempre. Todos precisam da mesma versão do mod.

Desinstalar: `uninstall.bat`. Seus saves não são tocados.

## Como jogar
1. Todos carregam um save depois do prólogo ou começam um novo jogo com "Pular o prólogo: Sim". **Um novo jogo pode apagar os saves antigos da linha dele:** faça uma cópia e leia o que o jogo pergunta.
2. Um jogador aperta **F7** (ou Esc → "Cooperativo") e escolhe "Criar sessão para amigos". O código da sala aparece ali.
3. Os outros escolhem "Entrar com um código" ou aceitam o convite do Steam. É preciso ser amigo do anfitrião no Steam; para jogar com outras pessoas, o anfitrião escolhe "Criar sessão pública".
4. Estão longe um do outro? F7 → jogadores → nome do amigo → ir até ele.

Teclas:
- **F7** — o livro do cooperativo (menu)
- **E** perto de um amigo — falar com ele
- **Y** — chat
- **Botão do meio do mouse** — marcação
- **F8** — seguir um amigo depois da viagem rápida dele (em até 30 s)

No livro também há um "Kit de testador": o melhor equipamento, 100.000 groschen e todas as habilidades em 20. Ele muda seu personagem para sempre, então não use se quiser jogar normalmente.

## Relatórios e log
Esta beta envia o log ao autor: ao iniciar e ao sair, a cada minuto no cooperativo (a cada 3 minutos sozinho) e quando algo quebra. Nomes, chat, códigos de sala, Steam IDs, endereços e pastas são removidos antes, e despejos de memória nunca são enviados. Ao iniciar, o mod também pergunta ao GitHub se há uma versão nova. Para desligar os relatórios, coloque isto em `Bin\Win64\co_deliverance.ini`:
```
[telemetry]
send_reports=0
```
Com `send_logs=0` no lugar, só os logs são desligados e os relatórios de erro continuam.

## Requisitos
Kingdom Come: Deliverance no Steam, a versão atual (1.9.8). Todos precisam da mesma versão do mod. Outros mods: só dá para entrar com os que o anfitrião também tem.

## Licença
© 2026 ImmortalSouull. Todos os direitos reservados — este mod **não é de código aberto**. Ele é publicado só aqui no GitHub e no [Nexus Mods](https://www.nexusmods.com/kingdomcomedeliverance/mods/2571). Você pode jogá-lo, mostrá-lo em vídeos e lives (cite o mod, seu autor ImmortalSouull e a página de onde o baixou, com link) e adicioná-lo a coleções do Nexus. Reenvios, versões modificadas, traduções e reutilização do código precisam da minha permissão — Discord: **immortal_souul**. Termos completos: [LICENSE](LICENSE); partes de terceiros: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
