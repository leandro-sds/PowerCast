# PowerCast Studio

Automatizador de rádio acessível, feito para ser operado inteiramente pelo teclado e com leitor de telas, como o NVDA.

Desenvolvido por Leandro Souza, da Rádio Maior Amor.

## Baixar

Baixe o instalador na página de versões (Releases), ao lado direito desta página, ou no site oficial:

https://www.leandross.com.br/PowerCast

Requisitos: Windows 10 ou 11 de 64 bits. O programa precisa do Visual C++ da Microsoft atualizado. Se ele faltar, o instalador avisa e mostra o link oficial:

https://aka.ms/vc14/vc_redist.x64.exe

## O que ele faz

- Playlist com músicas, pastas aleatórias (incluindo subpastas), blocos de comerciais (.seq), pausas e comandos.
- Sorteio que evita repetir o mesmo artista e a mesma música dentro do tempo que você escolher.
- Locução de hora certa, pontes (vinhetas entre as músicas) e vinhetas rápidas nas teclas 0 a 9.
- Eventos agendados por hora e dia da semana: playlists, comerciais, arquivos, pastas, hora certa e comandos.
- Transmissão para servidores Shoutcast e Icecast, com reconexão automática protegida contra bloqueio do servidor.
- Gravação da programação, relay de outra rádio ao vivo e entrada de linha para mesa externa.
- Microfone com abaixamento automático da trilha.
- Nivelamento de volume das músicas com medição EBU R128, e processador de áudio PC_broadcast já incluído.
- Suporte a plugins VST2 e VST3 e a placas ASIO.
- Abas de playlist, pré-escuta, consulta de ouvintes, backup das configurações e guardião que reabre o programa se ele fechar sozinho.

O passo a passo completo está no [Manual](MANUAL.md). Os atalhos também ficam na ajuda do programa (tecla F1).

## Licença

O PowerCast Studio é gratuito. Você pode usar o programa e distribuir o instalador original à vontade. Não é permitido modificar, descompilar ou redistribuir versões alteradas. Veja o arquivo LICENCA.txt.

O programa usa as bibliotecas de áudio BASS, da Un4seen Developments (www.un4seen.com).

## Problemas e sugestões

Use a aba Issues desta página para relatar problemas. Se puder, anexe o arquivo de log powercast_events_log.txt, que fica na pasta %APPDATA%\PowerCast Studio (cole esse endereço na barra do Explorador de Arquivos).
