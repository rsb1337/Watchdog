# Changelog

## 2.0.3

### Ajuste
- Black list compacta: o texto do campo de digitar nome ficou so "type a name" (antes cortava na janela).

## 2.0.2

### Novo
- Black list compacta (/wd bl): campo para digitar o nome no rodape. Dentro de dungeons o jogo esconde o nome dos mobs (valor secreto, nenhum addon consegue ler), entao o "+ Alvo" e os "vistos recentemente" nao funcionam la. Agora voce le o nome na barra do alvo, digita no campo e aperta Enter (entra na lista com A+ e +M como os outros). Tab completa a sugestao; clique numa sugestao tambem preenche. Escape limpa.
- Autocompletar: o addon guarda os nomes que ja viu (ate 2000 por aba) e sugere enquanto voce digita, entao mobs que voce ja cruzou fora da instancia aparecem direto.
- Se o "+ Alvo" encontra um alvo com nome oculto, avisa e ja coloca o cursor no campo de digitar.

## 2.0.1

### Corrigido (dungeons)
- Dentro das dungeons o jogo devolve alguns dados como "valor secreto". O addon fazia testes diretos nesses valores (UnitExists, UnitIsPlayer, UnitCanAttack...), o que gerava erro bloqueado e abortava a leitura silenciosamente; por isso a Black list nao puxava os nomes dos mobs nem destacava as plaquinhas. Agora esses testes sao seguros: valor secreto vira "desconhecido" e o addon segue lendo o nome.
- O teste de AFK da contagem de tempo era bloqueado a cada 2 segundos dentro da dungeon (aparecia no taint.log como "boolean test on a secret value ... Core.lua:1176"). Corrigido; em combate o tempo agora conta como grind mesmo se o jogo esconder o estado.
- Nomes que o jogo esconde durante o combate sao relidos ao sair do combate (plaquinhas e alvo), para entrar em "vistos recentemente" e no destaque.

### Novo (diagnostico)
- /wd status mostra quantos nomes foram ocultados pelo jogo e ignorados desde o login.

## 2.0.0

Primeira versao de release da linha 2.x. Reune tudo desde a 1.9.1 (ultima publicada).

### Novo
- Black list compacta: /wd bl (ou /wdbl). Janelinha que fica aberta: abas PvE/PvP, "+ Alvo" adiciona o alvo atual, clique nos vistos recentemente adiciona, +M marca a macro (um por vez), A+ liga o alerta do nome, x remove, "Pegar macro" poe a macro no cursor. Botao "-" minimiza para uma barrinha so com o nome WATCHDOG BL (estilo goldbar) e "+" maximiza. Posicao, aba e estado minimizado ficam salvos. Tambem abre pelo painel de atalhos (Shortcuts).
- Janela de loot: /wd lootgoldbar (ou /wdlootgoldbar). Ouro/h, ouro da sessao, tempo, item mais caro e dois paineis acoplados (itens e ouro recebidos). Botao "Nova sessao", minimizar os paineis e redimensionar pelo cantinho.
- Historico da AH com filtros em lista (tipo e periodo).

### Alterado
- Ouro da sessao e ouro/hora passam a ser o valor farmado, fixo na hora do loot: ouro dropado, ouro de quest e itens de loot/skinning/pickpocket/quest pelo valor no momento (maior entre vendor e AH, regra da %). Vender, gastar, usar ou postar na AH nao altera. Acaba o ouro/h que caia a 0.
- Detalhe do mob (PvE) usa o mesmo criterio de valor da lista, com a marca "AH" quando o valor vem do leilao.
- Nome colorido da black list fica em cima do nome branco da nameplate, e o de jogador PvP mostra nome e sobrenome.
- O addon liga o log de taint (taintLog) sozinho para diagnostico.
- CC e DoT removidos.
- Wizard: botoes Back/Next nao ficam mais um sobre o outro.

### Corrigido
- Barra de acao desabilitando/erro "SetCooldown ... Secret values" (causa: o Shift refazia o tooltip chamando o OnEnter de botoes da Blizzard, contaminando a barra).
- PvP no Forever: nome e sobrenome ("Kheza Mvp") na lista e nos vistos; a macro tenta "Nome Sobrenome" (o /targetexact Nome-Sobrenome nao acha ninguem).
- Erro de Lua por GetItemInfo inexistente neste cliente.

## 1.9.18

### Novo: /wd bl (Black list compacta)
- Janelinha pequena que pode ficar aberta (arrasta para qualquer lugar; posicao e se estava aberta ficam salvas). Comandos: /wd bl ou /wdbl.
- Abas PvE e PvP. Botao "+ Alvo" adiciona o alvo atual na lista certa (jogador vai para PvP com nome e sobrenome). Clicar num nome de "vistos recentemente" adiciona. Cada nome da lista tem +M (marca para a macro; so um por vez) e x (remove). Botao "Pegar macro" coloca a macro no cursor para arrastar para a barra.

### Corrigido
- Nome colorido na nameplate de jogador da lista PvP agora mostra nome e sobrenome ("Kheza Mvp"), nao so o primeiro nome.

## 1.9.17

### Corrigido (black list PvP)
- No Forever o jogador tem nome e sobrenome (ex.: "Kheza Mvp"). O jogo entrega o sobrenome no segundo retorno de UnitName, e o addon so lia o primeiro nome. Agora os vistos recentemente e a lista PvP guardam e mostram o nome completo ("Kheza Mvp"). Internamente a chave e "Kheza-Mvp" (mesmo formato do Spy); voce pode digitar com espaco que ele converte.
- A macro do PvP deixou de usar so "/targetexact Nome-Sobrenome" (que nao acha ninguem no Forever). Agora tenta "Nome Sobrenome", depois "Nome-Sobrenome" e por fim so o primeiro nome. Mob PvE continua igual.
- O destaque na nameplate e o alerta (A) reconhecem o nome completo e tambem entradas antigas so com o primeiro nome. A entrada antiga so com o primeiro nome sai dos vistos quando o nome completo aparece.
- Remove o ajuste de reino da 1.9.16, que lia o lugar errado.

## 1.9.16

### Corrigido (black list)
- Nome colorido da nameplate volta a ficar exatamente em cima do nome branco (mesma fonte e tamanho), em vez de flutuar acima da plaquinha. O nome branco fica escondido enquanto o colorido esta ali e volta ao normal quando o alvo sai da lista. Nada e escrito na tabela da Blizzard (sem taint).
- PvP: jogadores de outro reino agora sao guardados como Nome-Reino nos "vistos recentemente" e na lista, e a macro usa /targetexact Nome-Reino. Antes ia so o nome e a macro nao achava quem e de outro reino. O alerta (A) e o destaque na nameplate reconhecem os dois formatos (nome curto ou Nome-Reino).
- Nomes ja salvos so com o nome continuam funcionando; para a macro achar jogador de outro reino, remova e adicione de novo a partir dos "vistos recentemente".

## 1.9.15

### Corrigido
- Causa do erro "ActionButton.lua: bad argument #1 to 'SetCooldown' ... Secret values are only allowed during untainted execution" e da barra de acao travando/sumindo em combate: ao segurar ou soltar o Shift com um tooltip aberto, o addon refazia o tooltip chamando o OnEnter do botao sob o mouse. Em botao de barra de acao isso contaminava (taint) a atualizacao da barra pela Blizzard. Agora o tooltip so e refeito em itens de bolsa/banco, nunca em combate e nunca em botoes de acao.

## 1.9.14

### Alterado (ouro da sessao e ouro por hora)
- Novo calculo: o ouro farmado soma so o que entra do farm. Entram o ouro dropado, a recompensa de ouro de quest e o valor dos itens de loot, skinning, pickpocket, bau e recompensa de quest, cada item pelo valor NO MOMENTO DO DROP (maior entre vendor e AH, com a regra da porcentagem).
- Nunca subtrai: vender, gastar, usar, mandar por correio ou postar na AH nao altera o valor farmado. Comprar, craftar e receber de outro jogador nao entram. O balanco de entrada e saida de ouro da AH fica so na aba Historico da AH.
- Isso acaba com o ouro por hora que caia a 0 ou variava por causa da comparacao das bolsas.
- Sessoes antigas ja salvas ficam como estavam. Na sessao em andamento quando atualizar, a conta recomeca do zero: use "Nova sessao" para comecar limpo.
- /wd goldinfo mostra os numeros da conta.

## 1.9.13

### Corrigido
- Ouro da sessao / ouro por hora: listar um item na Auction House nao mexe mais na conta. Antes o addon ainda tirava o valor do item e somava o preco pedido (jeito antigo, de antes do scan da AH), o que contava o mesmo item de dois jeitos. Agora o item continua valendo o maior entre vendor e AH ate vender, e o ouro entra quando chega. Sessoes antigas ja salvas ficam como estavam.

## 1.9.12

### Alterado
- Janela /wd lootgoldbar: a lista de ouro nao mostra mais o total no cabecalho (o total ja aparece no painel da esquerda); ela so mostra a sequencia de drops de ouro.

## 1.9.11

### Novo (diagnostico)
- O Watchdog liga sozinho o registro de taint (Logs/taint.log) em todo login, porque o jogo desliga essa opcao a cada reinicio. Serve para descobrir qual addon quebra a barra de acao em combate. `/wd taint` mostra o estado; `/wd taint off` desliga e `/wd taint on` religa.

## 1.9.10

### Corrigido
- Aba PvE: o detalhe de um mob mostrava um valor diferente da lista (ex.: 4g 43s contra 28g 31s). O detalhe somava so o preco de vendor, enquanto a lista usa vendor ou preco da AH (quando o vendor vale menos de 80% da AH). Agora o detalhe usa o mesmo criterio: cada item mostra o valor que conta, com a marca "AH" quando vem do preco da AH, e o "vale" e o "Total (itens + ouro)" batem com a lista.

## 1.9.9

### Alterado (janela /wd lootgoldbar)
- O botao Zerar virou "Nova sessao": comeca uma nova sessao de verdade (tempo, ouro, ouro/h e as listas zeram; a sessao anterior vai para o Historico), igual ao botao da janela principal.
- Os paineis de Itens e de Ouro tem um botao "-" para minimizar, cada um separado. Os botoes "Itens" e "Ouro" no painel da esquerda reabrem. Com os dois minimizados sobra so o quadrado WATCHDOG (tempo, ouro, ouro/h, item mais caro).
- Cantinho de redimensionar (canto inferior direito): arrastar muda a altura (de 6 a 14 linhas) e a largura do painel de itens (de 220 a 460). Os limites evitam texto e botoes sobrepostos. Tamanho e paineis minimizados sao lembrados.

## 1.9.8

Base: 1.9.1 (as versoes 1.9.2 a 1.9.7 foram descartadas; nada delas esta aqui).

### Novo
- `/wd lootgoldbar` (ou `/wdlootgoldbar`): janela estilo MoneyLooter com tempo, ouro da sessao, ouro/h e item mais caro, mais duas listas acopladas: itens recebidos (icone, quantidade, valor, x para remover) e ouro recebido. Arraste para mover, botao direito fecha, botao Zerar limpa as listas.
- Botao "ouro do loot" na aba Atalhos.

### Alterado
- Aba Historico (Auction House): os filtros de tipo e periodo agora abrem uma lista para escolher direto, em vez de trocar a cada clique.

### Corrigido
- Erro Lua "attempt to call a nil value" ao passar o mouse nos itens da aba Auction House: o addon usava a funcao global GetItemInfo, que este cliente nao tem (so C_Item.GetItemInfo). Agora usa a funcao certa e nao depende de outro addon.
- Wizard: os botoes Voltar e Proximo ficavam um em cima do outro.

### Removido
- Timer de CC (icone e tempo sobre o alvo) e fileira de DoTs/debuffs embaixo da nameplate, com suas configuracoes e textos. Use outro addon para isso.

## 1.9.1

### Corrigido
- Barra de acao sendo desabilitada em combate (ex.: ao abrir com Cheap Shot em PvP) e o aviso "Interface actions failed because of this AddOn" na lista de AddOns. O log do jogo mostrava "execution tainted by Watchdog" (CompactUnitFrame) seguido de erros de SetCooldown nos botoes da barra. Causas removidas:
  - O addon nao mexe mais em nada das nameplates da Blizzard (antes: gancho em CompactUnitFrame_UpdateName e troca de cor do nome). O destaque dos nomes da lista agora e um texto proprio do addon, na cor escolhida, colocado acima da nameplate.
  - A macro "WD Alvo" so e reescrita quando o conteudo realmente mudou (antes era reescrita a cada login/reload, o que fazia o jogo atualizar as barras de acao dentro de codigo do addon).
  - Os ajustes de alcance das nameplates (CVars) comparam os valores como numero e so sao gravados quando diferem.

## 1.9.0

### Novo
- Aba AH ganhou a subaba Historico (botoes Itens / Historico no canto superior direito). Mostra data, tipo (comprou, vendeu, postou, expirou, cancelou), item, quantidade e valor, do mais novo para o mais antigo, com tooltip do item ao passar o mouse (e, nas vendas, comprador, taxa da AH e quanto voce recebeu).
- Filtro por tipo (tudo, compras, vendas, postados, expirados/cancelados) e por periodo (tudo, 24h, 7 dias, 30 dias). Acima da lista aparece o total comprado, vendido, taxas e saldo do periodo.
- Como e gravado: compras e itens postados sao salvos na hora, pelo uso normal da AH. Vendas, expirados e cancelados sao lidos do correio quando voce abre a caixa (inclusive os que ainda estiverem la dos ultimos 30 dias). A data das vendas vem do correio, entao e aproximada.
- O historico e da conta inteira (todos os personagens), guarda os ultimos 500 registros e comeca a valer a partir desta versao.
- Diagnostico: as primeiras faturas lidas no correio ficam em WatchdogDB.ahDiag.log, para conferir o formato que o seu cliente entrega.

## 1.8.6

### Novo (diagnostico)
- Comando /wd goldinfo: mostra no chat como o ouro da sessao esta sendo calculado (moedas ganhas, valor da bolsa no inicio e agora, itens listados na AH).
- O addon passa a registrar em WatchdogDB.goldDiag cada mudanca no valor da bolsa (item por item, com origem do preco e se esta soulbound) e os motivos de um calculo ser ignorado. Serve para achar por que o ouro da sessao fica em 0.

## 1.8.5

### Alterado
- Botao Sort da aba PvE: ficou mais largo (cresce para a esquerda) para o texto "Sort: Latest kills" nao ficar apertado; o texto continua centralizado.

## 1.8.4

### Corrigido
- Erro de Lua repetido ao abrir a lista do Sort (UI.lua: attempt to call a nil value, contador subindo sem parar): a lista usava uma funcao que o cliente nao tem (MouseIsOver) dentro de um OnUpdate. Agora usa o metodo do proprio frame (IsMouseOver), com protecao: se algo falhar, o fechamento automatico e desligado em vez de repetir o erro a cada quadro.

## 1.8.3

### Corrigido
- Lista do botao Sort (PvE): as opcoes eram mostradas mas nao respondiam ao clique. A lista foi refeita sem camada especial nem fundo de captura: fica sobre a janela, aceita o clique em cada opcao e fecha sozinha quando o mouse sai dela.

## 1.8.2

### Corrigido
- Gold da sessao zerando (ex.: ao skinnar): a deteccao de itens soulbound por tooltip podia errar quando o jogo ainda nao tinha carregado o tooltip (inicio da sessao, /reload, loot), valendo o item pelo preco da AH no ponto de partida e pelo vendor depois, o que criava uma queda falsa no valor das bolsas. Agora usa primeiro a informacao direta do jogo (C_Item.IsBound), so depois o tooltip, e quando nao ha certeza o valor das bolsas nao e atualizado (tenta de novo em 2s, ate 4 vezes) em vez de chutar. Itens ja vistos como soulbound ficam assim por 2 minutos.
- Depois de atualizar, inicie uma "New session": o ponto de partida da sessao atual pode ter sido gravado com o valor errado.

## 1.8.1

### Novo
- Aba PvE > Mobs: nova ordenacao "Latest kills" (ultimos mortos de cima para baixo: o mob que voce matou por ultimo fica no topo).
- O botao Sort agora abre uma lista com todas as opcoes (Kills, Value, $/kill, Drop %, Latest kills); basta clicar na que quiser, em vez de trocar uma a uma sem saber a proxima. A opcao atual fica marcada e a lista fecha ao escolher ou clicar fora.
- Os mobs passam a guardar o horario do ultimo abate (mobs mortos antes desta versao aparecem no fim da lista "Latest kills" ate serem mortos de novo).

## 1.8.0

### Novo
- Aba Leilao: passar o mouse sobre um item mostra o tooltip normal do jogo (stats, requisitos, texto de uso, mais as linhas dos outros addons e a linha "Watchdog AH"). Se o item ainda nao estiver no cache do jogo, o tooltip se completa sozinho em instantes. As linhas ganharam destaque ao passar o mouse e a roda do mouse continua rolando a lista.

## 1.7.17

### Corrigido
- Precos errados no scan da AH: o jogo entrega a lista de leiloes aos poucos (ela crescia de 58 mil para 66 mil+ durante a leitura) e o addon lia no meio do download, pegando so uma parte dos leiloes. Agora ele SEMPRE espera a quantidade parar de crescer (4s seguidos iguais, ate 4 min) antes de ler, inclusive quando usa a lista que o jogo ja tinha em memoria. Removido o recomeco automatico durante a leitura.
- O painel mostra "Recebendo a lista... N leiloes" enquanto espera e o scan nao falha por tempo enquanto a lista ainda esta chegando.
- Depois de atualizar, refaca o scan: os precos gravados pelos scans anteriores podem estar incompletos.

## 1.7.16

### Alterado
- Aba Atalhos: removida a secao "Windows and actions" (Report, Commands list, Settings, New session, Max nameplate range, Welcome guide) e o botao Borders (os contornos ficam so no inventario). Sobraram os botoes de ligar/desligar: gold/hour, XP/hour, session gold, inventory value e Minimap icon.

## 1.7.15

### Corrigido
- Scan da AH incompleto (ex.: Runecloth gravado com 2.510 unidades a 12s80c quando a AH tinha 16.723 a 6s06c): o addon agora so comeca a ler quando a quantidade de leiloes para de crescer (3s seguidos iguais), le em blocos maiores e recomeca se a lista mudar durante a leitura.
- Diagnostico menos poluido: eventos repetidos da AH deixam de lotar o log; ficam registrados o tamanho da lista estabilizada e as estatisticas do scan.

## 1.7.14

### Novo
- Tooltip "Watchdog AH": segurando Shift com o mouse sobre uma pilha, mostra o valor da pilha inteira (ex.: x20 = 20 vezes o preco unitario); soltando o Shift volta ao preco individual. O tooltip se atualiza na hora, sem mexer o mouse.

## 1.7.13

### Alterado
- Organizar por cor ficou muito mais rapido: faz varias trocas por quadro (esperando so o servidor liberar os slots) e, no fim, confere o resultado e refaz o que sobrou.

## 1.7.12

### Corrigido
- Itens de quest que tem preco de vendor ou aparecem na Casa de Leiloes (ex.: Evil Bat Eye) deixaram de ficar apagados. Agora so ficam apagados os que nao valem nada em lugar nenhum (sem vendor e sem AH).

## 1.7.11

### Novo
- Botao "Organizar por cor" ao lado da moeda na janela da bolsa do WoW: reorganiza as bolsas colocando primeiro os itens apagados (sem venda), depois os da Casa de Leiloes e por ultimo os do vendor. Faz um movimento por vez, para se em combate e nao mistura pilhas. Bolsas especiais (municao, profissao) nao sao mexidas.

### Corrigido
- Item que vira soulbound ao ser equipado (bind ao equipar) agora e detectado como soulbound pelo tooltip, entao deixa de aparecer como item de AH (laranja) e passa a valer so o vendor.

## 1.7.10

### Corrigido
- Scan da AH: quando a casa de leiloes nao envia uma lista nova (ela limita a frequencia dos scans), o addon agora le a lista que o jogo ja tinha em memoria apos 15s, em vez de falhar so no fim dos 90s.
- Mensagem de erro de "sem resposta" encurtada para caber no painel sem ser cortada.

## 1.7.9

### Alterado
- Painel do scan da AH redesenhado no estilo Watchdog: fundo e bordas do addon, faixa vermelha, emblema, titulo "WATCHDOG AH SCAN", botao SCAN plano com borda vermelha (no lugar do botao padrao do WoW), texto de status em linha propria sem invadir o botao e barra de progresso fina.

## 1.7.8

### Corrigido
- Tooltip "Watchdog AH": o preco agora aparece com os icones de ouro, prata e cobre (antes saia so o numero, ex.: "33").

## 1.7.7

### Corrigido
- Aba Leilao: itens que apareciam como "Item #1234" (e por isso nao eram achados na busca) agora tem o nome carregado em segundo plano, aos poucos, assim que o jogo os envia. A lista e a busca se atualizam sozinhas.
- Scan: ao terminar, mostra no chat quantos leiloes foram lidos, quantos tinham preco de compra imediata e quantos foram ignorados (so lance), e grava isso no diagnostico.

## 1.7.6

### Corrigido
- Scan da AH: o botao agora fica num painel preso na janela da AH do WoW (acima do canto esquerdo, arrastavel; se o cliente nao expuser a janela, aparece solto na tela). Removido o botao Scan da aba Leilao do addon.
- Barra de progresso do scan: pedindo a lista, aguardando (segundos), recebendo, lendo X / total (%), concluido com itens e tempo, ou erro em vermelho (AH ocupada, sem resposta em 90s, sem API).
- Espera a lista "assentar" antes de ler (ela pode chegar em varios eventos) e registra cada etapa em WatchdogDB.ahDiag para diagnostico.

## 1.7.5

### Alterado
- Itens soulbound (e que sao bind ao pegar) sempre valem o preco de vendor, pois nao podem ir para a AH. BoE entra nas duas regras e vale o maior.
- Contornos: laranja = vale mais na AH, azul = vale mais no vendor (padrao; as cores continuam configuraveis).
- Com os contornos ligados, itens que nao podem ser vendidos de nenhum jeito (quest, sem valor de vendor e sem AH) ficam apagados, nas bolsas do jogo e na aba Inventario.

## 1.7.4

### Novo
- Botao liga/desliga dos contornos direto na bolsa do jogo: um icone de moeda aparece acima da janela da bolsa aberta (borda verde = ligado, cinza = desligado).

## 1.7.3

### Novo
- Scan da casa de leiloes: botao "Watchdog: Scan" na janela da AH (e na aba Leilao) le o menor preco de cada item. Tag "Watchdog AH" no tooltip, abaixo do vendor, com a idade do scan.
- Aba "Leilao": busca no catalogo do ultimo scan (consulta de qualquer lugar), ordenacao por nome/preco, engrenagem com as configuracoes.
- Valor dos itens agora usa o maior entre vendor e AH. Se o vendor for >= X% do preco da AH (padrao 80%, ajustavel e desativavel na engrenagem), vale o vendor. Vale para ouro/hora, inventario, mobs e resumo da sessao; o resumo separa itens valorizados por vendor e por AH.
- Contornos coloridos nos itens (prata = vale mais no vendor, dourado = vale mais na AH; cores escolhidas na engrenagem), com botao liga/desliga na aba Inventario, nos Atalhos e em /wd bordas. Tambem tenta contornar os itens das bolsas do jogo.
- Comandos: /wd ah, /wd scan, /wd bordas.

## 1.7.2

### Novo
- Nova aba "Atalhos" no menu lateral: botoes para o que antes era so comando. Barras (ouro/hora, XP/hora, ouro da sessao, valor do inventario) e icone do minimapa com marcacao verde ON/OFF; botoes para abrir Relatorio, Lista de comandos, Configuracoes, Nova sessao, Alcance das plaquinhas e Guia de boas-vindas.

## 1.7.1

### Novo
- Alerts: escolha do som de cada tipo de alerta (mob raro / A+, drop raro, raro morto, avisos grandes) entre sons do WoW, com botao Testar. Padrao continua o aviso de raide. Clique troca para o proximo (botao direito volta), e toca o som na hora. Se o cliente nao tiver o som, toca o padrao.

## 1.7.0

Versao de consolidacao (sem mudancas de codigo alem do numero). Reune as novidades da serie 1.6.x:
- Black list com macro "WD Alvo" (um mob por vez, botao "+M") e alerta por mob ("A+").
- Ouro: coletado / leilao / provavel; tela de sessoes e historico reorganizadas.
- Avisos de consumiveis com icone proprio por item, Sap em um unico alvo, icones de CC na plaquinha.

## 1.6.26

### Novo
- Black list: botao "A+" ao lado do "+M" em cada nome. Com "A" ligado, o mob da lista dispara um aviso (como mob raro) quando aparece por perto, uma vez por mob. Pode marcar varios.

## 1.6.25

### Alterado
- Icone da macro "WD Alvo": agora o olho de aguia (Eagle Eye) do jogo. Aplicado uma vez quando o icone do addon muda; depois, trocar em /macro vale.

## 1.6.24

### Alterado
- Macro "WD Alvo": so um mob por vez (marcar +M em um tira o anterior).
- Icone da macro: o jogo nao aceita imagem do addon, entao usa um icone padrao do jogo (so aplicado quando a macro ainda esta com "?"; trocar manualmente em /macro vale).

## 1.6.23

### Alterado
- Black list: removidos a tecla de alvo (F7/Reset/Off) e o botao seguro; fica so o botao "Pegar macro".
- Cada nome da lista ganhou um botao "+M": so os marcados entram na macro "WD Alvo" (que se atualiza sozinha fora de combate). Remover o nome da lista tira a marca.

## 1.6.22

### Novo
- Macro "WD Alvo": usa o emblema do Watchdog como icone (se o jogo nao aceitar, cai num icone padrao de olho).

## 1.6.21

### Novo
- Black list: botao "Pegar macro" cria a macro "WD Alvo" (com /targetexact da lista) e a coloca no cursor para arrastar pra barra. A macro se atualiza sozinha quando a lista muda (fora de combate).

## 1.6.20

### Corrigido
- Tecla de alvo da Black list: o botao agora reage so ao apertar (antes reagia ao apertar e ao soltar, o que podia disparar duas vezes por aperto).

## 1.6.19

### Corrigido
- Tecla de alvo da Black list nao funcionava com algo ja targetado (o comando de combate usava [noexists]). Agora sobrepoe o alvo atual.

## 1.6.18

### Novo
- Black list: seletor da tecla de alvo direto no painel. Clique no botao e aperte a tecla (com Alt/Ctrl/Shift se quiser) ou um botao do mouse; botoes Padrao (CapsLock) e Off; indicador mostra se a tecla esta ativa, nao aceita ou aguardando o fim do combate.

## 1.6.17

### Correcoes
- Tecla de alvo da Black list: nao seleciona mais mobs mortos fora de combate. Ela escolhe so alvos vivos da lista entre as plaquinhas e, apertando de novo, passa para o proximo. Em combate usa o comando por nome, que limpa o alvo se ele estiver morto.

## 1.6.16

### Novo
- Tecla de alvo da Black list: o CapsLock (configuravel) seleciona como alvo o primeiro nome da Black list que estiver por perto, PvE e PvP. O addon monta o comando sozinho e o atualiza a cada nome adicionado ou removido. Mudar a tecla: /wd alvo TECLA; desligar: /wd alvo off.

## 1.6.15

### Correcoes
- Leilao (AH): corrigido o valor do Auction house que continuava em 0 com a API nova de leilao. A listagem recem postada nao e mais apagada por uma leitura atrasada da lista do jogo, e recolher itens cancelados no correio nao apaga mais as outras listagens.

## 1.6.14

### Correcoes
- Leilao (AH): o addon agora le a lista real dos seus leiloes ativos ao abrir a casa de leiloes, alem de capturar o preco na hora de postar. Corrige o quadro Auction house que ficava em 0.
- Registro de diagnostico dos eventos/API de leilao do cliente (WatchdogDB.ahDiag) para ajustar a captura.

## 1.6.13

### Mudancas
- Botao Report removido da aba PvE.
- Botao Back agora fica na mesma linha do segundo menu (24h / 7 days / 30 days), longe do Active session.
- Fonte dos botoes New session / Commands reduzida para nao encostar nas bordas.
- Ouro da sessao: o quadro Inventory foi removido; o primeiro quadro agora e "Collected gold" (gold puro + valor de vendor dos itens coletados). Ficam 3 quadros: Collected gold, Auction house e Probable.
- Tempo fora do grind: o quadro Crafting foi removido (o tempo de craft entra em "Other"); a linha ficou com 3 colunas.

## 1.6.12

### Mudancas
- Botoes de selecao (abas do PvE, periodos, abas de Alertas): so o selecionado fica com borda; os outros ficam sem borda.
- Cores dos detalhes da sessao: tempo e mobs em branco; K/D do PvP vermelho abaixo de 1 e verde a partir de 1; tudo de EXP e quests em roxo; tudo de ouro em amarelo; grind verde e fora do grind vermelho.
- O ouro da sessao (rodape "Session", barra /wd sgoldbar, ouro por hora e lista do historico) agora usa o mesmo valor do Gold provavel: puro + inventario + AH.

## 1.6.11

### Mudancas
- Ouro da sessao agora mostra 4 valores: Gold puro (moedas recebidas), Inventario (valor de vendor dos itens), Leilao/AH (preco que voce colocou nos itens listados) e Provavel (soma dos tres). O "Gold gasto" foi removido.
- O addon registra o preco de cada item que voce lista na AH; a listagem sai da conta quando vende (dinheiro chega pelo correio), cancela ou expira.

## 1.6.10

### Melhorias
- Aviso de consumiveis: cada item em falta ganha o seu proprio cartao, um embaixo do outro, com o icone e a quantidade do respectivo item. Se o item nao tiver icone, mostra o emblema do Watchdog.

## 1.6.9

### Correcoes
- Timer de CC: quando o alvo some da tela ou fica longe (sem nameplate), o icone nao aparece mais no meio da tela. Ele so e mostrado sobre a cabeca do alvo; o tempo continua correndo e o icone volta quando a nameplate reaparece.

## 1.6.8

### Correcoes
- O aviso de consumiveis agora mostra o icone do item em falta (antes sempre o icone do veneno).

## 1.6.7

### Correcoes
- Aviso de consumiveis: agora so avisa quando a quantidade esta ABAIXO do minimo definido (antes avisava tambem com a quantidade exatamente igual, ex.: 10/10).
- Textos das configuracoes atualizados para explicar a regra.

## 1.6.6

### Correcoes
- CC de alvo unico (Sap, Polymorph, Shackle Undead, Mind Control, Banish, Seduction, Hibernate, Scare Beast): usar em outro alvo remove o aviso do anterior, como acontece no jogo.

## 1.6.5

### Correcoes
- Alertas: as listas de buffs e de consumiveis ganharam "... e mais N (clique para ver todos)", que abre uma janela com a lista completa, rolagem e botao de remover. Nada fica oculto.

## 1.6.4

### Novo
- Menu lateral novo: PvE, PvP, Alertas e Black list. A janela ficou mais larga.
- Black list com colunas PvE/PvP e nomes vistos recentemente.
- Assistente de primeiro uso (wizard) apos instalar.
- Historico clicavel: cada sessao abre seus detalhes (tempo, EXP por mob/quest, mobs, K/D no PvP, quests, tempo fora de grind por tipo).
- Janelas de 24h, 7d e 30d no historico, contando o tempo offline.
- Botao "Sessao ativa" ao lado do cronometro.
- Ouro adquirido e ouro gasto (moedas + vendas + valor de vendor da bag/banco, com itens em transito na AH/correio).
- Primeira abertura apos o login vai direto para a aba EXP; EXP mostra apenas a sessao.

### Correcoes
- Tempo offline das sessoes passadas agora e contabilizado.
- Avisos de consumivel nao disparam mais com nomes ainda nao carregados.
- Botoes da aba Alertas nao saem mais da janela.


## 1.5.0 (Beta)

### Novo: Assistente
- Aviso grande (estilo boss) quando buffs, venenos ou encantamentos de arma estao para acabar.
- Timer de crowd control sobre a cabeca do alvo, com as skills da sua classe e estimativa de diminishing returns contra jogadores.
- Lembrete de reparo, comida e consumiveis ao chegar em cidades/locais com vendor, craft ou leilao.
- Lista de consumiveis por classe, com preset inicial, adicao por Ctrl+Alt+clique ou digitando (com autocompletar).
- Aba de alertas de drop/mob raro nas configuracoes (mesmas opcoes do `/wd alerts`).
- Menu de configuracoes (`/wd config`) e janela de comandos (`/wd commands`) no estilo do Watchdog.

### Correcoes
- Aviso nao some mais quando a escala fica abaixo de 100% e nao trava mais com a interface oculta.
- Bordas de 1 pixel desenhadas em pixel real da tela (botoes, cartoes, janelas).
- Janelas abertas ao mesmo tempo nao se misturam mais (a clicada sobe inteira).
- Botao do minimapa fica na borda do anel; botoes da lateral sobem um pouco.
- Comando de alertas em ingles: `/wd alerts` (`/wd alertas` continua valendo).

## 1.4.4
- Corrigido o erro de "secret string value" dentro de dungeons (nomes de unidade protegidos).

## 1.4.3
- Removido o registro de `COMBAT_LOG_EVENT_UNFILTERED`, que causava o popup "bloqueado de uma acao disponivel apenas para a UI da Blizzard".
- Mortes PvP passam a ser contadas sem o combat log (golpe recente de jogador inimigo).

## 1.4.2
- Eventos de chat que nao existem neste cliente viraram opcionais e nao mostram mais a mensagem vermelha de "nao consegui registrar o evento".

## 1.4.1
- Protecao ao ajustar variaveis do jogo (CVars) durante combate.

## 1.4.0
- Correcao de mortes PvP, idiomas EN/PT-BR, barras flutuantes e lista premium.

## 1.0.0
- Kills PvE/PvP, drops por mob, honra e EXP/hora.
