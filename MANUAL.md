# Manual do PowerCast Studio

Versão 1.0.3. Este manual explica como montar e colocar no ar a programação de uma rádio com o PowerCast Studio. Tudo pode ser feito pelo teclado, e o programa foi pensado para ser usado com leitor de telas, como o NVDA.

A lista completa de atalhos fica no fim deste manual e também dentro do programa, na tecla F1. Este manual também abre pelo próprio programa, no menu Ajuda, Manual do programa, mesmo sem internet.

## Sumário

1. Instalação
2. Primeiros passos
3. A janela principal
4. Montando a programação
5. Operando ao vivo
6. Transmissão, gravação e relay
7. Eventos agendados
8. Volume e qualidade do som
9. Não repetir artista nem música
10. Programas gravados (Gerar MP3)
11. Outras configurações
12. Dúvidas comuns
13. Todos os atalhos

## 1. Instalação

1. Baixe o instalador pelo link, que sempre traz a versão mais recente: https://github.com/leandro-sds/PowerCast/releases/latest/download/PowerCast_Studio_Setup.exe
2. Execute o instalador e siga as telas. Ele funciona no Windows 10 e 11 de 64 bits.

Para atualizar, basta instalar a versão nova por cima. Suas playlists, configurações e eventos continuam.

## 2. Primeiros passos

Para colocar a rádio no ar pela primeira vez:

1. **Escolha a placa de som.** Abra Programa, Configurações do programa (Ctrl+P). Em Som e transmissão, escolha a placa de som; em Microfone, o microfone. Trocar de dispositivo exige reiniciar o programa.
2. **Cadastre o servidor de transmissão.** Abra Transmissão, Gerenciar encoders (Ctrl+G) e adicione um encoder com os dados que o seu provedor de streaming passou: protocolo (Icecast ou Shoutcast), servidor, porta, ponto de montagem, usuário, senha, bitrate e formato. Deixe marcado como ativo.
3. **Monte a playlist.** Adicione músicas com Ctrl+F ou uma pasta aleatória com Ctrl+D.
4. **Entre no ar.** Aperte Ctrl+E. O programa conecta os encoders ativos. Se a opção "Reproduzir a playlist automaticamente ao conectar" estiver marcada e nada estiver tocando, ele também começa pelo primeiro item da playlist; desmarcada, só conecta, e você dá o play quando quiser.

## 3. A janela principal

- **Lista de reprodução.** É onde fica a programação. A tecla F6 leva o foco direto para ela, de qualquer lugar da janela. Use as setas para cima e para baixo. No primeiro e no último item o programa toca um bip discreto, em vez de repetir a fala: agudo no início da lista, grave no fim. Quem prefere sem som desmarca "Tocar um bip ao chegar no início e no fim da lista" em Configurações do programa.
- **Abas de playlist.** Ficam no topo da janela, como num navegador. Você pode ter várias playlists abertas, por exemplo uma para cada programa. Ctrl+Tab e Ctrl+Shift+Tab trocam a aba que você está vendo e editando. Só uma aba fica no ar por vez. Tocar com Enter um item de outra aba faz essa aba assumir o ar na hora, com fade. A tecla F4 cria, renomeia e remove abas.
- **Controles de volume e equalizador.** Com Tab você chega aos controles de volume da trilha, volume do microfone, volume da entrada de linha (Alt+I, de 0 a 200%, muda na hora mesmo com a linha no ar), volume das vinhetas rápidas e equalizador (graves, médios e agudos). Ajuste com as setas. Subir, em todos eles, é seta para cima, seta para a direita ou Page Up; descer é seta para baixo, seta para a esquerda ou Page Down.
- **Botão de entrada de linha.** Liga e desliga a mesa externa, se houver uma configurada. O atalho é Ctrl+L.

Selecione um item antes de adicionar algo novo, seja faixa, pasta, lista, hora ou colagem. O novo item entra logo depois do selecionado, em vez de ir para o fim da lista.

## 4. Montando a programação

### Faixas

Ctrl+F abre a janela para escolher arquivos de áudio. São aceitos MP3, OGG, Opus, WAV, FLAC, M4A, AAC, WMA, MP2, AIFF e APE. Um arquivo .seq escolhido aqui entra como um único bloco pronto. Um arquivo .rot (lista de rotação) entra como um único item: cada vez que a programação passa por ele, toca um só arquivo, o seguinte da lista, e só repete depois de passar por todos. Serve para vinhetas e chamadas. A posição da rotação é uma por arquivo .rot: o mesmo .rot colocado em vários lugares da programação avança a mesma roda, e ela continua de onde parou quando o programa é fechado e aberto. Se você acrescentar um item ao .rot, ele já entra na rotação. Um .rot também pode ser o arquivo de um evento (F3), dos tipos Comerciais ou Playlist: quando o evento entra, toca um só arquivo, o próximo da mesma rotação, e a programação continua.

### Pasta aleatória

Ctrl+D adiciona uma pasta. Cada vez que a programação chega nela, o programa sorteia uma música de dentro, incluindo as subpastas, seguindo as regras de não repetir artista e música (capítulo 9). Músicas novas colocadas na pasta entram no sorteio em até dois minutos.

### Lista de inserção

Ctrl+I cria uma lista com nome, por exemplo Comerciais ou Vinhetas, e você escolhe os arquivos dela. A lista entra na programação como um único item e tem três modos:

- **Aleatório:** sorteia um item da lista a cada vez.
- **Sequência:** toca todos os itens em ordem e depois volta para a programação. É o modo dos blocos de comerciais.
- **Rotação:** toca um item por vez e avança para o próximo na vez seguinte. Bom para vinhetas de identificação, sem repetir sempre a mesma.

### Comerciais

Shift+C insere, logo depois do item selecionado, os comerciais do arquivo .seq já configurado. Ctrl+Shift+C escolhe ou troca esse arquivo.

### Locução de hora certa

Ctrl+H insere a hora certa na posição selecionada. Quando a programação chega nesse item, o programa procura na pasta de horas o arquivo do minuto exato, no formato 08H15M.mp3 (8 horas e 15 minutos, sempre com dois dígitos). Se não houver arquivo para aquele minuto, ele segue para o próximo item sem erro. Ctrl+Shift+H escolhe ou troca a pasta de horas. O programa também aceita o outro padrão do RadioBOSS, com a hora e os minutos em arquivos separados: HRS08.mp3 e MIN15.mp3. Os dois tocam emendados, como uma locução só. Na hora cheia toca apenas o arquivo da hora terminado em O, como HRS08_O.mp3, sem o dos minutos; se ele não existir, toca o HRS08.mp3. O padrão é reconhecido pela pasta escolhida. Se a pasta tiver os dois, o programa pergunta qual usar.

### Pontes

As pontes são vinhetas curtas entre as músicas. Ctrl+F9 escolhe a pasta das pontes. F9 coloca uma ponte depois de cada música da playlist, ou só depois das músicas selecionadas, se houver seleção.

### Pasta de fila

Ctrl+U insere uma pasta de fila, que toca e apaga. Cada vez que a programação chega nela, toca o arquivo mais antigo e o apaga depois que termina de tocar. Serve para gravações de uso único, como recados e programas enviados por e-mail.

### Comandos e pausas

Ctrl+W insere um comando no meio da programação: conectar ou desconectar a transmissão, iniciar ou parar a gravação, abrir ou fechar o relay, ligar a entrada de linha, pausa de alguns segundos, parar, ou dividir o MP3 aqui. Este último só vale ao gerar um programa gravado (capítulo 10); ao vivo, a playlist passa direto por ele. Se você der Enter num comando ou numa pausa cronometrada enquanto uma música toca, a música sai com o mesmo fade da tecla S e só depois o comando roda.

O comando Trocar playlist pede um arquivo de playlist (.m3u8). Quando a programação chega nele, essa playlist passa a ser a principal e toca desde o início, emendando normalmente com o que acabou de tocar. Serve para depois de uma pregação, palestra ou programa sem duração certa, quando não dá para marcar o horário de um evento. Se o arquivo não existir ou estiver vazio, o programa avisa e segue a playlist atual.

O comando Embaralhar a lista e voltar ao começo vai no fim da lista. Quando a programação chega nele, as músicas e as pastas acima dele são embaralhadas do mesmo jeito do Ctrl+B, e a programação volta ao primeiro item. O comando fica sempre no fim, e a cada volta a lista toca numa ordem nova, passando por todas as músicas e pastas uma vez. Serve, por exemplo, para uma lista feita de uma pasta por artista. Se ele for colocado como primeiro item, embaralha e segue do item seguinte. E se a lista ficar girando só em comandos, sem nenhuma música para tocar, a programação para sozinha e avisa, em vez de travar o computador.

### Organizar a lista

- **Mover:** Alt+seta para cima ou para baixo move o item. Para mover para longe, recorte com Ctrl+X, selecione o destino e cole com Ctrl+V.
- **Desfazer:** Ctrl+Z desfaz a última mudança na playlist que está na tela: adicionar, remover, recortar, colar, mover, embaralhar, limpar, abrir outra playlist, inserir pontes, renomear e marcar como pode repetir à vontade. Apertando de novo, desfaz a anterior, até 50 passos. Ctrl+Y refaz. O programa fala o que desfez. A música no ar não para, cada aba tem o seu histórico, e ele vale enquanto o programa está aberto. As marcações do Q não entram: para tirá-las, use Ctrl+Q.
- **Copiar e colar:** Ctrl+C e Ctrl+V.
- **Remover:** Delete remove os itens selecionados. Ctrl+A seleciona todos.
- **Renomear:** Ctrl+F2 muda o nome que aparece na lista. O arquivo no disco e o título enviado aos ouvintes não mudam.
- **Embaralhar:** Ctrl+B mistura as músicas e as pastas aleatórias (só as selecionadas, se houver; com a lista tocando, só as que vêm depois da atual). A ordem nova afasta o mesmo artista, ou a mesma pasta, pelo tempo de "não repetir artista", e quem acabou de tocar não volta logo no começo. Hora certa, comandos, pausas, listas, pontes (F9) e vinhetas ficam no lugar: só as músicas trocam de posição, e cada uma continua seguida da sua ponte. Ctrl+Shift+B desfaz.
- **Menu do item:** a tecla Aplicações, ou Shift+F10, abre um menu com as ações do item selecionado.

### Salvar e abrir playlists

Ctrl+S salva a playlist. Você escolhe entre playlist padrão (.m3u8), lista de comerciais e sequência (.seq) ou lista de rotação (.rot). Ctrl+O abre uma playlist para editar, trocando a lista atual pelos itens do arquivo.

O PowerCast também lê playlists exportadas do RadioBOSS, incluindo pasta aleatória, hora certa, pausas, comandos, entrada de linha e relay.

## 5. Operando ao vivo

### Teclas de operação

Funcionam com o foco na lista ou na janela, sem Ctrl:

- **Enter** na lista: toca o item selecionado.
- **P:** reproduz.
- **S:** para com fade suave. Ctrl+ponto para na hora, sem fade.
- **N:** próxima faixa. **A:** faixa anterior.
- **M:** abre e fecha o microfone.
- **T:** abaixa e restaura a trilha, para falar por cima.
- **Vírgula e ponto:** abaixam e erguem o volume local. Esse volume é só do seu fone ou caixa e não vai ao ar.
- **Seta direita e seta esquerda**, na lista: avançam e voltam 5 segundos na faixa que está no ar. Com Shift, 30 segundos. O programa fala a nova posição. O avanço para 1 segundo antes de a próxima música entrar, para a passagem sair sempre mixada.
- **R:** repete a faixa atual. Quando ela acaba, toca de novo, até você apertar R outra vez. O programa fala "Repetir faixa ligado" ou "desligado". A tecla N continua pulando para a próxima.
- **H:** toca a locução da hora atual na hora, por cima do que está no ar, sem entrar na playlist. Apertar de novo corta (o Esc também corta). Vem desligada: ligue em Programa, Teclas de atalho (capítulo 11).

Você pode desligar qualquer uma dessas teclas em Programa, Teclas de atalho (capítulo 11).

### Fila (tocar em seguida)

Q coloca a faixa selecionada para tocar logo depois da atual. Selecione várias para enfileirar todas, na ordem. A fila é uma só para todas as abas: a lista mostra a posição de cada item, como "Na fila (2ª)", contando o que foi marcado nas outras abas, e o programa fala a posição ao marcar. Uma faixa pode ser marcada mais de uma vez: marcando 03, 05, 01 e 03 de novo, toca 03, 05, 01, 03 e depois segue a programação. Ctrl+Q tira todas as marcações do item. As marcações valem enquanto o programa está aberto: ao fechar e abrir de novo, a fila do Q começa vazia. A exceção é quando o Guardião reabre o programa depois de um travamento, porque aí a rádio volta exatamente como estava, com a fila junto.

### Vinhetas rápidas

As teclas 0 a 9, no teclado numérico ou na fileira de cima, tocam uma vinheta na hora, por cima do que está no ar, como um cart de estúdio. Apertar de novo a mesma tecla, com ela ainda tocando, faz a vinheta voltar ao começo na hora (dá para fazer "Bra, bra, bra, Brasil"). Esc corta todas as vinhetas que estiverem tocando, sem mexer na música. Teclas diferentes tocam juntas. Configure em Ctrl+J. Cada tecla pode ter:

- um arquivo único;
- uma pasta de vinhetas: a cada toque, toca uma vinheta da pasta, sorteada (aleatório) ou uma de cada vez em ordem alfabética (rotação). Para acrescentar ou tirar vinhetas, basta copiar ou apagar arquivos na pasta;
- uma pasta de mensagens, que toca o recado mais antigo e o apaga, ótima para recados de ouvintes.

São até 9 páginas de 10 vinhetas cada, ou seja, até 90. Alt+1 a Alt+9 escolhem a página, e o programa fala o número e o nome dela. Daí em diante, as teclas 0 a 9 tocam as vinhetas daquela página. Em Ctrl+J, escolha a página no topo da janela e, se quiser, dê um nome a ela, por exemplo "Comerciais". Ao abrir, o programa volta na última página usada.

### Pré-escuta

F7, na lista, toca o item selecionado só no seu fone, sem ir ao ar. Antes, escolha o dispositivo de pré-escuta em Configurações do programa. Ele precisa ser diferente da placa de som principal.

### Informações faladas

- **F2:** quanto falta para a faixa atual acabar.
- **Shift+F2**, na lista: a que horas a faixa selecionada deve começar, com os segundos e quanto falta. A conta é a mesma que o programa faz ao tocar: desconta o silêncio do começo e do fim de cada arquivo e a mixagem entre as faixas, e inclui o resto do bloco que está tocando. Quando há pasta aleatória ainda não sorteada ou lista aleatória no caminho, o horário sai aproximado, só com hora e minuto.
- **F8:** a duração total da playlist e, se ela estiver no ar, quanto falta e a que horas termina.
- **Shift+F8:** a situação geral, ou seja, o que está tocando, encoders conectados, gravação, relay e microfone.
- **F5:** quantos ouvintes estão na rádio agora.
- **F12:** histórico do ar: o que tocou, quando e se tocou inteiro.

## 6. Transmissão, gravação e relay

### Encoders

Em Ctrl+G você cadastra um ou mais servidores, por exemplo o do site e o de um aplicativo. Cada um tem servidor, porta, ponto de montagem, senha, bitrate, formato (MP3, ou AAC com o FFmpeg) e os dados que aparecem para os ouvintes: nome da rádio, gênero, descrição e site. Dentro dessa tela, Espaço marca o encoder como ativo e Enter conecta ou desconecta o selecionado.

Ctrl+E conecta ou desconecta todos os ativos de uma vez. Se a conexão cair, o programa reconecta sozinho, espaçando as tentativas para o servidor não bloquear o seu IP. Se você desconectar de propósito, ele não reconecta até você mandar. Se o servidor estiver ocupado quando você apertar Ctrl+E (outro locutor no ar no mesmo ponto), o programa avisa e fica tentando a cada 2 segundos, sem desistir, para entrar assim que o ponto ficar livre. Para parar de tentar, desconecte.

### Fonte da transmissão: mixer ou captura da placa

Em Configurações do programa, no grupo Som e transmissão (o primeiro da tela), a opção "Fonte da transmissão e da gravação" tem duas escolhas:

- **Mixer do PowerCast**, o padrão: vai ao ar e para a gravação só o que o PowerCast toca (músicas, vinhetas, microfone, linha e relay). O leitor de telas, os sons do Windows e o volume do Windows não entram.
- **Tudo que sai da placa de som**: vai ao ar tudo o que a placa de saída do PowerCast tocar, venha de qualquer programa, como a captura do RadioBOSS. O leitor de telas também vai, se estiver nessa placa: deixe o NVDA em outra placa ou fone. O volume dessa placa no Windows e o volume do retorno do PowerCast passam a valer no ar, e o microfone precisa estar no retorno (o programa marca essa opção sozinho).

A troca vale na hora, sem desconectar. Se a captura falhar ou a placa sumir, a transmissão volta sozinha para o mixer do PowerCast, sem cair, e o programa tenta capturar de novo a cada 10 segundos. A captura não funciona com a saída em "Sem som".

### Gravação

Ctrl+R inicia e para a gravação da programação em MP3.

Para gravar sem precisar lembrar, marque "Gravar automaticamente quando houver som", no menu Transmissão. O programa fica esperando: quando entra som no ar (música, microfone, entrada de linha ou relay), começa a gravar sozinho, já com os 2 segundos anteriores, para não cortar o começo. Depois de 10 segundos de silêncio, fecha o arquivo e volta a esperar; no próximo som, abre outro. Pausas menores ficam no mesmo arquivo.

Os arquivos se chamam "Automatica", com a data e a hora, e ficam na mesma pasta das gravações do Ctrl+R (se você nunca escolheu uma, é Documentos, PowerCast Studio, Gravacoes). Com som sem parar, começa um arquivo novo a cada 4 horas. Em MP3 de 128 kbps, cada hora ocupa cerca de 58 MB: numa rádio 24 horas no ar, é quase 1,4 GB por dia, e os arquivos antigos não são apagados. Se restarem menos de 500 MB no disco, a gravação automática para e avisa. A opção fica salva ao fechar o programa, e funciona junto com o Ctrl+R.

### Relay (outra transmissão ao vivo)

O relay coloca no ar o som de outra transmissão, como um locutor fazendo programa de casa. Ctrl+K liga e desliga o relay na hora, usando o link padrão das configurações.

Na playlist, use os comandos de relay (Ctrl+W):

- **Abrir o relay:** abre a porta e fica vigiando. A programação segue normal até alguém entrar ao vivo. Quando a transmissão começa de verdade, ela assume o ar, com fade.
- **Fechar o relay:** fecha a porta. Se houver alguém no ar, derruba e volta para a programação. É assim que se agenda o fim de um programa ao vivo sem ninguém na mesa.

O link padrão, o fade de entrada e o título enviado aos ouvintes durante o relay ficam em Configurações do programa.

## 7. Eventos agendados

F3 abre os eventos agendados, que tocam coisas em horários marcados sem ninguém mexer. Os tipos são:

- comerciais, a partir de um arquivo .seq;
- troca de playlist, a partir de um arquivo .m3u8;
- um arquivo de áudio;
- uma pasta aleatória;
- hora certa;
- um comando;
- uma cadeia de rádio (veja abaixo).

Para cada evento você escolhe as horas, o minuto (e outros minutos, se quiser repetir na mesma hora), o segundo e os dias da semana.

Também escolhe quanto tempo o evento pode esperar a faixa atual terminar e o que fazer se esse tempo estourar. Enquanto espera, o programa nunca corta o que está tocando. Use "desistir" para o que pode ser perdido sem problema, como uma vinheta, e "tocar imediatamente" para o que é obrigatório, como a identificação da emissora ou o jornal na hora. Com a espera em 0, o evento entra na hora marcada: o que estiver tocando baixa com fade e o evento entra, sem esperar.

Shift+F3 liga e desliga todos os eventos de uma vez, sem mexer em cada um.

### Cadeia de rádio

A cadeia põe no ar o som de outra rádio, da hora de início até a hora de término, sem ninguém mexer. Serve, por exemplo, para transmitir o programa de outra emissora. É diferente do relay: o relay espera um locutor se conectar; a cadeia vai buscar a outra rádio.

1. Em F3, adicione um evento e escolha o tipo "Cadeia de rádio".
2. Em "Link da rádio", cole o endereço do streaming. Valem links de Icecast e Shoutcast (MP3 ou AAC) e links HLS, terminados em .m3u8.
3. Em "Quando", marque a hora e o minuto em que ela começa, logo depois a hora e o minuto de término, e então os dias da semana. A cadeia pode passar da meia-noite: de 23:00 até 01:00 ela dura 2 horas.
4. Na espera, como em qualquer evento: 0 (o padrão da cadeia) entra na hora, com a música baixando em fade. Com 1 minuto ou mais, a cadeia espera a música que está tocando acabar, até esse tempo; se estourar, "tocar imediatamente" faz ela entrar assim mesmo, e "desistir" cancela a cadeia daquela vez.

Durante a cadeia, a lista fica parada. O som da outra rádio passa pelo PC_broadcast, obedece ao volume da trilha e à tecla T, e vai também para os convidados. O nome do evento aparece para os ouvintes. O microfone continua funcionando. Os eventos que vencerem durante a cadeia seguem a regra de cada um: os de "desistir" são cancelados quando o tempo de espera estoura; os de "tocar imediatamente" também são cancelados, porque nunca cortam a cadeia.

Na hora de término, o som da outra rádio baixa e a programação continua no item seguinte. Para sair antes, use Ctrl+Shift+K (menu Transmissão) ou a tecla N. Enter num item também encerra a cadeia e toca o item.

Se a outra rádio não responder em 30 segundos, ou cair no meio, a programação segue e o programa tenta de novo a cada 15 segundos até a hora de término. Quando o sinal volta, a cadeia retorna sozinha. Se o locutor estiver ao vivo pelo relay, a cadeia espera ele sair; se o locutor se conectar durante a cadeia, ele entra quando ela terminar.

Se o programa for aberto (ou reaberto pelo guardião) no meio do horário de uma cadeia, ela entra na hora. Tudo fica no histórico do ar, em "Cadeias de rádio": quando entrou, quando saiu, quedas e falhas.

Links HLS chegam com 15 a 30 segundos de atraso em relação ao ar da outra rádio; isso é normal nesse tipo de transmissão. Lembre-se de que retransmitir outra emissora precisa da autorização dela.

### Histórico do ar

F12 (ou o menu Programa) abre o histórico do ar: tudo o que foi ao ar, separado do log de erros. Serve para mostrar ao anunciante que o comercial entrou e para conferir se um programa agendado entrou mesmo.

Cada linha diz a hora em que o item entrou, o nome, o tipo, de onde veio (a aba, o bloco ou o evento), a duração e se tocou inteiro ou foi interrompido. Entram músicas e arquivos da playlist, comerciais e blocos, hora certa, vinhetas rápidas, comandos e pausas, o microfone, a entrada de linha e o link ao vivo (com o horário de abrir e de fechar) e as aberturas e fechamentos do programa. Cada agendamento mostra a hora em que entrou de verdade, ou o motivo de não ter entrado.

A tela abre na lista, no item mais recente. Com Shift+Tab você chega ao período (últimas 24 horas, hoje, ontem, 7 dias, 30 dias, este mês, mês passado ou um dia específico), ao que mostrar (por exemplo, só comerciais) e à busca, onde você digita o nome do anunciante. Ctrl+S salva um relatório do que a lista está mostrando: em .csv, que abre no Excel, ou em .txt. O histórico fica guardado por um ano.

## 8. Volume e qualidade do som

### Processador PC_broadcast

O PowerCast já vem com o PC_broadcast, um processador de áudio feito para rádio. Ele deixa o som com volume e presença constantes e nivela as músicas automaticamente. Plugins DSP (Ctrl+Shift+P) liga e ajusta o processador.

O PowerCast mede o volume de cada música no padrão EBU R128 e avisa o processador antes de ela tocar. Assim o nível certo já vale desde o primeiro segundo. As medidas são feitas em segundo plano e ficam guardadas. Elas acompanham o arquivo mesmo quando ele muda de pasta, e músicas novas na lista são medidas logo.

### Normalizador

Em Configurações do programa existe também um normalizador de volume próprio do PowerCast. Use o PC_broadcast **ou** o normalizador, não os dois juntos. Com o PC_broadcast ligado, deixe o normalizador desligado.

### Outros plugins

Em Plugins DSP você pode carregar plugins VST2 e VST3 na música e, separadamente, no microfone, como um redutor de ruído só para a voz. Os plugins VST3 instalados no Windows aparecem sozinhos na lista.

Se um plugin ficar desajustado, abra a configuração dele e use o botão "Voltar TODOS os parâmetros ao padrão". Quem já tinha o plugin em uso continua com os ajustes que salvou, mesmo quando uma versão nova traz outro padrão de fábrica; o botão também serve para passar a usar o padrão novo.

### Microfone e mesa

Em Configurações do programa você escolhe:

- o microfone e se ele é estéreo;
- se usa ASIO, que dá bem menos atraso, para mesas e interfaces de áudio;
- quais plugins o microfone usa;
- a entrada de linha da mesa externa e a saída para os convidados;
- o tempo de fade da trilha quando o microfone abre e o nível da trilha ao apertar T;
- a opção Fechar o microfone após subir a trilha: um reforço para quem esquece o microfone aberto. Com ela marcada, depois do T que sobe a trilha, o microfone fecha sozinho no tempo escolhido (de 1 a 5 segundos) e o programa avisa "microfone fechado". Apertar T de novo ou usar o M antes disso cancela. Abrir o microfone continua sendo só pelo M;
- se você ouve o próprio microfone no retorno do estúdio.

**Ouvir o microfone no retorno do estúdio:** marcada, que é o padrão, você se ouve no fone ou na caixa, como sempre. Desmarcada, o estúdio recebe tudo menos a sua voz. O que vai ao ar e a gravação continuam com o microfone normalmente. A mudança vale ao reabrir o programa. Ela não funciona quando o microfone passa pelos mesmos plugins da música (opção "Aplicar plugins também no microfone"), porque ali voz e música já chegam misturadas. Se você continuar se ouvindo com a opção desmarcada, confira se o Windows está com "Escutar este dispositivo" ligado nas propriedades do microfone, ou se o microfone ou a mesa têm retorno direto.

### Convidados pelo Meet ou telefone

Para pôr convidados no ar por Google Meet, Zoom ou telefone no computador, eles entram pela entrada de linha. Mas eles também precisam ouvir você e a programação, e não podem ouvir a si mesmos: receberiam a própria voz de volta, atrasada (eco), e poderia dar microfonia. A Saída para os convidados resolve isso: por ela sai a música, as vinhetas e o seu microfone, nunca a entrada de linha. O que vai ao ar não muda em nada.

Você precisa de duas placas virtuais (por exemplo, as do VB-Cable A+B ou do VoiceMeeter). A ligação fica assim:

1. No Meet, em Configurações, Áudio, escolha como alto-falante a placa virtual A.
2. No PowerCast, em Configurações do programa, escolha a placa virtual A como Entrada de linha.
3. Ainda nas Configurações, em Saída para os convidados, escolha a placa virtual B. Reabra o programa.
4. No Meet, escolha a placa virtual B como microfone.
5. Você continua ouvindo tudo pela sua placa de sempre. Abra a entrada de linha com Ctrl+L quando os convidados forem ao ar.

Os convidados ouvem a trilha baixar e subir com a tecla T, como no ar. A música chega para eles sem o processamento do PC_broadcast, só para acompanhar. Peça para usarem fone: se a música sair na caixa de som deles, o microfone deles capta e ela volta ao ar com atraso pela entrada de linha. O log registra quando a saída liga e se a placa deles anda mais devagar que a sua.

### Transições entre faixas

Também em Configurações do programa ficam:

- o tempo de sobreposição entre as faixas;
- a opção de não sobrepor faixas curtas, como vinhetas e locuções, que então tocam inteiras, com corte limpo;
- o volume a partir do qual o programa considera que a faixa acabou, para a próxima entrar.

O programa também corta sozinho o silêncio que sobra no fim das músicas.

## 9. Não repetir artista nem música

Na pasta aleatória e nas listas em modo aleatório, o sorteio evita repetir o mesmo artista e a mesma música dentro de um tempo mínimo. O padrão é de 20 minutos para o mesmo artista e 30 minutos para a mesma música. Os dois tempos ficam em Configurações do programa, em Pasta aleatória, não repetir. Se a pasta for pequena, o programa afrouxa a regra sozinho para o sorteio nunca travar.

Vinhetas, chamadas e mensagens podem repetir à vontade. Marque esses itens com a tecla V na lista, ou com Ctrl+Shift+V. Eles aparecem na lista começando com [livre], ficam fora da regra e não ocupam a vez das músicas.

## 10. Programas gravados (Gerar MP3)

Em Arquivo, Gerar MP3 da playlist, o PowerCast grava a playlist da aba que você está vendo em MP3. É para quem faz programa gravado: monte o bloco musical com as vinhetas, gere o MP3 e depois abra num editor de áudio só para gravar as falas.

- **O som:** mixagem entre as músicas, vinhetas curtas emendadas sem sobrepor, corte do silêncio no fim das faixas e o volume de cada música nivelado. Os plugins (como o PC_broadcast) ficam de fora, e por isso a geração é bem rápida. Para o MP3 sair com o processamento do ar, marque "Usar os plugins ao gerar MP3" em Configurações do programa; aí demora bem mais.
- **O que entra:** faixas, pastas aleatórias e listas de inserção (sequência, aleatória e rotação). O sorteio das pastas segue as regras de não repetir artista nem música (capítulo 9).
- **Pausa:** uma pausa na playlist vira silêncio do mesmo tamanho no MP3.
- **O que fica de fora:** hora certa, os outros comandos e pasta de fila. Antes de começar, o programa avisa quais itens são.

### Dividir em blocos

Para sair um arquivo por bloco, insira o comando Dividir o MP3 aqui (Ctrl+W) no fim de cada bloco. Ao gerar, o programa pergunta o nome. Se você digitar "Manhã total", saem os arquivos Manhã total 01.mp3, Manhã total 02.mp3 e assim por diante. Sem nenhum ponto de divisão, sai um arquivo só, Manhã total.mp3. A última música de cada bloco toca inteira, sem se misturar com a do bloco seguinte.

### A lista das músicas

Junto dos arquivos sai uma lista em texto com os nomes das músicas de cada bloco, na ordem, pronta para o locutor anunciar. As vinhetas não entram na lista. Ao dar OK no aviso de que o MP3 está pronto, a lista abre no Bloco de Notas, ou no programa de texto que você usa.

### Onde ficam e quanto demora

Os arquivos ficam em Documentos, PowerCast Studio, Programas gerados. Se preferir escolher a pasta a cada vez, marque "Perguntar a pasta ao gerar MP3" em Configurações do programa. Nada é gravado por cima de um arquivo que já existe.

A geração roda por trás, e você pode continuar usando o programa. O leitor de telas avisa o andamento a cada 10 por cento. Com a rádio parada, ela usa toda a velocidade do computador. Com algo no ar, anda mais devagar, para não atrapalhar a transmissão. Para cancelar, use o mesmo item do menu.

## 11. Outras configurações

Em Configurações do programa:

- iniciar o programa junto com o Windows;
- tocar a playlist automaticamente ao abrir, conectar a transmissão automaticamente ao abrir e tocar a playlist automaticamente ao conectar;
- perguntar antes de sair;
- falar em voz alta os erros importantes;
- abaixar a trilha enquanto toca uma vinheta rápida (de "Não abaixar", o padrão, até 15%): a trilha desce com o fade da tecla T e volta quando nenhuma vinheta estiver tocando; se o T também estiver abaixando, vale o nível mais baixo;
- pular o silêncio do começo das vinhetas.

Em Programa, Teclas de atalho, você liga e desliga cada tecla de operação: as letras, as vinhetas rápidas de 0 a 9, vírgula e ponto e as setas. Marque e desmarque com o espaço. Tecla desligada não faz nada, só dá um bipe curto. Os atalhos com Ctrl e as teclas F ficam sempre ligados.

### Atualizações

Ao abrir, o PowerCast verifica se há versão nova. Se houver, e nada estiver no ar, aparece uma janela com as novidades e três botões: Baixar agora, Lembrar depois e Ignorar esta versão. Com algo no ar, o programa só fala o aviso, sem abrir janela. Você pode verificar quando quiser em Ajuda, Verificar atualizações. Para desligar o aviso ao abrir, desmarque "Avisar ao abrir quando houver versão nova" em Configurações do programa. Para atualizar, feche o PowerCast e instale a versão nova por cima: playlists e configurações continuam.

### Guardião e backup

O PowerCast tem um guardião: se o programa travar ou fechar sozinho, ele reabre e volta ao ar. Em Programa ficam também o backup e a restauração. Você marca o que vai no backup: encoders, eventos agendados, configurações do programa, playlist principal e abas. Faça um backup antes de trocar de computador.

## 12. Dúvidas comuns

**A janela de escolher arquivos demora para abrir pastas com muitas músicas.** Essa janela é do Windows, que lê as informações de cada arquivo. Use Programa, Acelerar a janela de abrir arquivos do Windows. Ela passa a mostrar só nome, data, tipo e tamanho, e a mudança pode ser desfeita.

**Uma faixa saiu com volume diferente.** Confira se o normalizador está desligado quando o PC_broadcast estiver ligado (capítulo 8).

**Onde fica o log?** O arquivo powercast_events_log.txt fica na pasta %APPDATA%\PowerCast Studio. Cole esse endereço na barra do Explorador de Arquivos. Ao relatar um problema na aba Issues deste repositório, anexe esse arquivo.

## 13. Todos os atalhos

### Letras (sem Ctrl)

- M: microfone
- T: abaixar ou restaurar a trilha
- P: reproduzir
- S: parar com fade
- N: próxima faixa
- A: faixa anterior
- Q: enfileirar a faixa selecionada
- V (na lista): pode repetir à vontade
- R: repetir a faixa atual, até apertar R de novo
- B: parar após a faixa atual (B de novo cancela)
- Ctrl+Shift+M: modo manual. O programa nunca avança sozinho: Enter num item toca aquele item e para no fim dele (uma sequência de comerciais vai até o fim). A seleção já desce para o próximo item. Eventos agendados continuam entrando e param no fim. Ctrl+Shift+M de novo desliga.
- Menu Reprodução, Aleatório: sorteia o próximo item da lista em vez de seguir a ordem. Repetir lista: volta ao começo quando a lista acaba. As duas escolhas ficam salvas para a próxima vez que o programa abrir.
- Ctrl+Alt+Shift+P: esconder o PowerCast. Ele some da tela, do Alt+Tab e da barra de tarefas, mas continua tocando, transmitindo e rodando os eventos. Para mostrar de novo, aperte Ctrl+Alt+Shift+P (funciona com o foco em qualquer programa), dê Enter no ícone do PowerCast na área de notificação (Windows+B) ou abra o PowerCast de novo pelo atalho. Também fica no menu Programa.
- 0 a 9: vinhetas rápidas
- Alt+1 a Alt+9: página das vinhetas rápidas
- Barra de espaços (na lista): pausar a música no ponto em que está, e continuar dali. A transmissão segue conectada, mandando silêncio. Vem desligada; ligue em Programa, Teclas de atalho.
- H: hora certa agora, por cima do que toca (vem desligada)
- Vírgula e ponto: volume local (não vai ao ar)
- Seta direita e esquerda (na lista): avançar e voltar 5 segundos na faixa no ar; com Shift, 30 segundos
- Enter (na lista): tocar o item selecionado

### Arquivo e lista

- Ctrl+F: adicionar faixas
- Ctrl+D: adicionar pasta aleatória
- Ctrl+S: salvar a playlist
- Ctrl+O: abrir playlist para editar
- Ctrl+A (na lista): selecionar tudo
- Delete: remover os itens selecionados
- Ctrl+X, Ctrl+C e Ctrl+V: recortar, copiar e colar
- Ctrl+Z e Ctrl+Y: desfazer e refazer mudanças na playlist
- Alt+seta para cima ou para baixo: mover o item
- Ctrl+Q: tirar da fila
- Ctrl+F2 (na lista): renomear
- Ctrl+Shift+V: pode repetir à vontade
- Ctrl+Espaço (na lista): marcar ou desmarcar o item sem perder os outros marcados
- Aplicações ou Shift+F10: menu do item

### Listas

- Ctrl+I: inserir lista
- Ctrl+H: inserir hora certa
- Ctrl+Shift+H: escolher a pasta de horas e inserir
- Shift+C: inserir comerciais
- Ctrl+Shift+C: escolher o .seq de comerciais e inserir
- F9: inserir pontes
- Ctrl+F9: escolher a pasta das pontes
- Ctrl+U: inserir pasta de fila
- Ctrl+W: inserir comando
- Ctrl+B: embaralhar
- Ctrl+Shift+B: desfazer o embaralhamento

### Reprodução e transmissão

- Ctrl+ponto: parar na hora
- Ctrl+E: conectar ou desconectar a transmissão
- Ctrl+G: gerenciar encoders
- Ctrl+R: gravação
- Ctrl+K: relay
- Ctrl+Shift+K: encerrar a cadeia de rádio agora
- Ctrl+L: entrada de linha

### Programa

- F1: ajuda de atalhos (o manual completo fica em Ajuda, Manual do programa)
- Shift+F1: novidades da versão (aparecem sozinhas uma vez depois de cada atualização)
- F2: tempo restante da faixa
- Shift+F2: horário previsto da faixa selecionada
- F3: eventos agendados
- Shift+F3: ligar ou desligar todos os eventos
- F4: abas de playlist
- F5: ouvintes agora
- F12: histórico do ar
- F6: ir para a lista de reprodução
- F7: pré-escuta
- F8: duração da playlist
- Shift+F8: situação geral
- Ctrl+Tab e Ctrl+Shift+Tab: trocar de aba
- Ctrl+J: vinhetas rápidas
- Ctrl+P: configurações do programa
- Ctrl+Shift+P: plugins DSP

## Apoie o projeto

O PowerCast Studio é gratuito. Se ele é útil para você e quiser apoiar o desenvolvimento, é só acessar [leandross.com.br/colabore](https://leandross.com.br/colabore/). No programa, o mesmo link fica no menu Ajuda, Colaborar com o desenvolvimento.
