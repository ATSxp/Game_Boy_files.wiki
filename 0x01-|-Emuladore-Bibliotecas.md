# << Emulador e Bibliotecas >>
## < Emulador >
Se quisermos ver nossos jogos rodando no
computador, temos que ter um emulador.
Há vários na internet, uns com ótimo desempenho,
outros com péssimo desempenho mas ótimas features.

A questão é, **qual tipo de emulador precisamos?**
Para nosso caso, que é desenvolver ROMs de GBA, não
vamos usar um emulador simples que só roda jogos, mas
um que também ***Depure/Debug*** nossa ROM.

Eu até poderia recomendar alguns, mas na minha
opinião, nenhum supera o **no$gba**. Este emulador
é bem antigo e conhecido pela comunidade, ele além
de rodar jogos de GBA e NDS, também tem um ótimo depurador
e um ótimo desempenho.

<!-- https://problemkaputt.de/gba.htm -->
Para instalar o **[no$gba](https://problemkaputt.de/gba.htm)**, escolha a *Debug Version*:

![nocashgba_site_print](https://user-images.githubusercontent.com/92697714/194635493-ff26b17c-501c-43d8-b14c-4bed8355d6f6.PNG)

Ele já vai estar em um `.zip`, extrai o zip em
uma pasta e já pode usa-lo.

### -- Outros Emuladores --
Uma pena o no$gba estar disponível só para
Windows (se você for um usuário de Linux, tente usar o Wine,
talvez dê certo), abaixo deixarei dois emuladores ótimos:

- [Mgba](https://mgba.io/downloads.html) *(também tem um ótimo depurador e ótimo desempenho, e roda
em vários Sistemas)*

- [VisualBoyAdvance](https://www.emulator-zone.com/doc.php/gba/vboyadvance.html) *(clássico entre a comunidade, não usei muito,
mas sei que também tem um depurador)*

Estes emuladores podem não ter toda eficiência técnica do **no$gba**,
mas não quer dizer que são horríveis para nosso desenvolvimento, só
escolhi usar o no$gba pois tem um *Visualizador de VRAM e Fundos*
muito bom e é bem leve. *(não que os emuladores citados acima 
sejam sugadores de memória, mas é sempre legal ter um ambiente 
de desenvolvimento leve e eficiente)*

## < Bibliotecas >
Quando você começa a estudar o desenvolvimento no GBA, você descobre
que diferente de algumas comunidades de engines, frameworks e homebrews,
percebe-se que... nós não temos uma **API** *(Interface de Programação de
Aplicações/Application Programming Interface)*, ou seja, não temos funções
que nos possibilitam gerar gráficos ou áudios, então teríamos que criar
nós mesmos nossa *Biblioteca*.

Mas como o tempo passa, e na época em que situamos já temos algumas Bibliotecas
feitas por fãs com foco no hardware do Game Boy pela internet, por isso, quero falar
sobre 3 opções muito boas.

### -- Libgba --
A biblioteca que já vem por padrão na instalação do DevKitARM *(se caso não viu,
volte um capítulo)*, escrita em **C**, ela vem com muitas ***variáveis, definições
e macros*** que podem ajudar no desenvolvimento, também tem muitos exemplos na pasta
*examples* no diretório *devkitPro*. Não vou usa-la, pois comparada a
outras bibliotecas ela tem pouco conteúdo, alguns que eu considero até muito importante.

<img src="https://user-images.githubusercontent.com/92697714/194632862-9af18b56-adf1-48a6-aca4-d89ff9fefa5d.PNG" width=500>

### -- Butano --
A melhor na atualidade para o desenvolvimento, vem com suporte para todo o hardware
do Game Boy Advance, escrito em **C++** e com um pouco de **Python**, ela lhe oferece uma
gama bem grande de ***funções, classes*** e tudo que há de bom na linguagem **C++**
*(que também é a linguagem de script)*, também não irei usa-la, mas se for um iniciante
e está estudando C++ e quer programar jogos para o GBA, vá em frente.

Se interessou? [dê uma olhada](https://github.com/GValiente/butano)

*jogo de exemplo feito com Butano*

![bf_title](https://user-images.githubusercontent.com/92697714/194634041-19e187a2-cc3d-4e88-b18d-bfae000fbe23.gif)

### -- Libtonc --
Biblioteca criada na incrível série de tutoriais **Tonc**. Ela vem na instalação
do DevKitARM, é tipo a **Libgba**, também escrita em **C**, mas em comparação tem
melhor suporte em certas áreas como os *Modos de Bitmap* e com uma *Engine de Textos*
a **Tonc's Text Engine**. E se acrescentarmos a questão de que também há um extenso
tutorial bem explicado sobre como desenvolver no GBA usando Libtonc, não preciso
nem dizer qual será a biblioteca que iremos usar.

*[jogo que fiz usando Libtonc](https://atsxp.itch.io/get-the-coin)*

![game_with_tonc](https://user-images.githubusercontent.com/92697714/194635195-42bda79e-c499-4dbe-9baf-e370f8510000.png)

## < Fim do Capítulo >
Se você leu até aqui, quero agradece-lo por estar interessado neste conteúdo que
estou escrevendo. Vamos começar a escrever de fato nossa ROM no próximo capítulo,
só para este não ficar muito longo.

<!-- https://www.coranac.com/tonc/text/toc.htm -->
Caso queira ignorar este tutorial e ler um tutorial mais técnico e profissional,
sugiro que veja os tutoriais do [Tonc](https://www.coranac.com/tonc/text/toc.htm), ele te mostra realmente como criar sua *API*
e como o GBA funciona, é uma baita de uma leitura que nenhum programador devia
deixar passar.

-- Até --