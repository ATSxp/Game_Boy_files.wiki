# << Montando o ambiente >>

## < Introdução >
### -- Objetivo --
Nesta série de tutoriais pretendo ensinar de forma simples há como você 
pode programar uma ROM de GBA. Vou tentar ensinar o básico e criar um
jogo.

Estou fazendo isso na esperança de pessoas que amam este console, 
como eu, possam criar suas ROMs sem precisar ir pesquisar centenas de 
páginas gringas e no fim não conseguir fazer nada, e quero que o movimento
de *Homebrewers* de Game Boy cresça no meu país.

### -- Porque C++? --
Para esta jornada, vamos usar a linguagem C++, aí você me pergunta
**" porquê C++? "**. Olha... eu poderia usar ***C, Rust, Nim, Assembly e até Lua***!
Mas estarei usando *C++* pois é a linguagem que estou estudando, e com ela podemos ter
uma conversa melhor com o hardware do Game Boy, **"ok... mas então porque não usa
C? È a mesma coisa e acho mais fácil :/ "**, não se preocupe amigo! O que vou
mostrar pode ser aplicado com C e C++ numa boa, só estou usando C++ pois como eu
disse, é uma linguagem que eu quero estudar e... ela tem Classes e um monte de coisas
legais ;).

*Também não serei muito técnico neste assunto, coloque em mente do começo ao fim
deste tutorial. Isso está sendo escrito por um jovem de 17 anos bem lelé da cuca,
que ama consoles antigos e sofrer aprendendo programação.*

### -- Plataforma --
Estarei fazendo o jogo no **Windows** ( um dia vou pro Linux ;_; ), então talvez
alguns programas que em breve irei mencionar poderão ser incompatíveis com seu
Sistema, mas fica de boa que se você pesquisar direitinho pode achar alguns
programas de *linha de comando* que fazem a mesma coisa.

E se pensa que precisa estar usando o Windows 10 para seguir este tutorial, está
equivocado, se serve de consolo estou usando o Windows 7
( em pleno 2022, eu sei :/ ), então não se preocupe, vou estar recomendando alguns
programas para usuários de Windows antigos caso precise.

Este tutorial não tem o foco em ensinar C++, se procura isso, não será aqui que vai
encontrar. E espero que você saiba ao menos o básico.

## < Requisitos Mínimos >
Agora você vai saber quais são os requisitos para o desenvolvimento:
    
- Sistema Operacional: **qualquer**
    
- RAM: **2GB** *(acredito que a única parte que pode consumir bastante RAM 
é o seu editor de texto, como o VSCode )*
    
- HDD: **1GB / 2GB**
    
- Muita paciência :)

## < Ferramentas >

### -- Compilador C/C++ --
Pelo o que eu sei não precisamos de um compilador C/C++ para criar as ROMs,
mas como a maior parte dos editores de texto requer um para ter *Intellisense*
e *Autocomplete*, vamos baixar. Para o Windows recomendo o GCC, não vou me
aprofundar nisso, veja esse vídeo: https://www.youtube.com/watch?v=aducc6-ra90

*( a propósito, a versão do meu GCC é 8.1.0, não que isso importe muito mas...
é isso )*

### -- Editor de Texto --
Hein! Não podemos escrever nosso jogo em um bloco de notas! Teremos que ter
um editor de texto focado em programação, isso vai de sua escolha, mas posso
recomendar alguns:
- **Visual Studio Code** *(o melhor na minha opinião para iniciantes)*
- **Sublime Text** *( legal, mas acho que ele é pago :/ )*
- **Vim/Neovim** *( meu favorito ;> )*

Tem mais, mas um editor que tenha um *Intellisense* para te ajudar e cores
bonitas já é o bastante.

### -- DevKitARM --
O DevKitARM, é o compilador que usaremos para fazer nossas ROMs, 
aqui estão alguns videos ensinando a como instala-lo em sua máquina:
- para usuários de Windows: https://youtu.be/2FZGD1i6QZY
- Para usuários de Linux: https://youtu.be/8v3Ci_KvMNM
- Para usuários de Mac: https://youtu.be/npBynWIY5Lg

Caso por alguma razão essas pastas não estiverem no diretório "*devkitPro*":

![folders](https://user-images.githubusercontent.com/92697714/194450499-75316597-5be3-4d17-b01a-d144e6bb9b55.PNG)

*perdão o desenho, não me contive*

Então aconteceu um problema ( que ultimamente anda sendo comum ) na instalação,
abra o seu *Prompt de Comando* na pasta e digite ```pacman -S gba-dev```, com
isso os arquivos vão instalar na pasta normalmente.

## < Fim do capítulo >
Agora que nós já montamos nosso AMBIENTE DE DESENVOLVIMENTO NÍVEL NINTENDO, podemos
começar a escrever nossa primeira ROM!
No próximo capítulo vamos escolher nosso emulador e qual biblioteca vamos usar.

-- [Próximo](https://github.com/ATSxp/Game_Boy_files/wiki/0x01-%7C-Emuladore-Bibliotecas) --