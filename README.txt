ZVIPEER'S FAST AND FURIOUS PACK - add-on cars for GTA VI
by zVipeer
Version 1.1

(Portugues mais abaixo)

==================================================
ENGLISH
==================================================
Four new cars: Toyota Supra, Mazda RX-7 VeilSide, Mitsubishi Lancer Evo and
Volkswagen Golf Mk5. They do not replace any car of the game.

FEATURES
- Each car comes in its own colour and design, with any spawner
- Full interior with working dials
- Working headlights, tail lights, brake lights and turn signals
- Wipers and windows work
- Hood, trunk and doors open
- Crash damage
The colour and design are fixed, so the game's paint jobs do not change them.

YOU NEED
- GTA VI build 1.0.2.1
- The VODKA or LarpMoreBetter launcher
- s21carloader 1.3 or newer: https://github.com/Parricidium/s21carloader/releases
- Any mod menu with a vehicle spawner that supports add-on vehicles
Single player / offline only.
Made and tested on VODKA. Other setups have different mods and may behave differently.

INSTALL
1. Close the game.
2. Install s21carloader if you do not have it yet.
3. Copy the "mods" folder of this download into your launcher's folder and let it merge
   and replace files when asked. It must look like this:
      <launcher>\mods\0-zvipeer-cars.dll
      <launcher>\mods\s21carloader.dll
      <launcher>\mods\s21carloader\s21build.exe
      <launcher>\mods\andfurious.dll
      <launcher>\mods\tokyodrift.dll
      <launcher>\mods\lancer.dll
      <launcher>\mods\tokyodr.dll
      <launcher>\mods\andfurious\s21car.json   (and so on, a folder for each car)
4. In the launcher's Mods tab, check that 0-zvipeer-cars, s21carloader,
   andfurious, tokyodrift, lancer and tokyodr are on. You can turn off the cars you do not want.
5. Start the game through the launcher. The first start takes a little longer.
0-zvipeer-cars.dll finds your game folder and gets the cars that are on ready. All my cars
share this one file.

UPDATING
Close the game and copy the "mods" folder over the old one. Replace the files when asked.

SPAWN
Car                     Name         Vehicle code
Toyota Supra            andfurious   0x755844D242F63092
Mazda RX-7 VeilSide     tokyodrift   0xDF2D2772DBC1ED30
Mitsubishi Lancer Evo   lancer       0xF18BEFAEA37B67F8
Volkswagen Golf Mk5     tokyodr      0x4288E1B7D784FF94

WITH MY OTHER CARS
This download holds only these four cars, and it works together with my other cars. Copy their
"mods" folders in any order. s21carloader has limited room: when not all cars that are on
fit, the ones that fit are loaded and mods\zvipeer-cars.log names the rest. My Gol G4
(golg4) and the Golf (tokyodr) of my Fast and Furious Pack do not fit together.

OPTIONAL: SPAWN MENU (only if your mod menu does not list the cars)  [BETA]
The folder "optional-spawner" has a small menu that spawns these cars.
It needs VISE with its Luau plugin (0.7.1 or newer): https://github.com/letilav0/VISE
1. Copy the "scripts" folder from optional-spawner into your launcher's folder (next to
   vise.ini) and let it merge.
2. Open the menu in one of two ways:
      - press the EQUALS key  =
      - or open the "FnF Cars" app on the in-game phone (no key needed)
3. Choose a car. It appears in front of you. Stand in an open place.

CHANGE THE KEY
Everyone has different mods, so that key may already be taken or blocked in your game.
Open scripts\lib\fnf_config.luau in Notepad, change MENU_KEY and save. The file lists
every key you can use, with its name and code. You can also turn the key or the phone
app off there. The app needs a free spot on the phone; if it does not show, use the key.

REMOVE
If you own one of the cars or parked it in a garage, sell it and save first. Otherwise that save
can stop on a black screen. If it happens, put the car back.
Then delete the car's .dll and its folder from mods, for example mods\lancer.dll and
mods\lancer.
If you have no other car of mine: delete mods\0-zvipeer-cars.dll too.
Spawn menu: delete scripts\fnf_spawner.luau, and fnf_config.luau and fnf_icon.png
in scripts\lib.

THEY DO NOT SHOW UP?
- Open mods\zvipeer-cars.log. It says in plain words which cars are loaded, which are not,
  and why.
- The game's folder was not found: create mods\s21carloader\s21carloader.ini with one line:
      game=D:\path\to\your\game
- The dials stay still: another mod replaces the game's data.rpf, where the list of live
  dials is. Turn that mod off to have them.

RE-UPLOADING
Please do not re-upload this mod to other websites, in full or in part, and do not sell
it or put it behind paid links. Share the link to the original page instead:
https://github.com/dsvipeer/zVipeers-Fast-and-Furious-Pack-GTA6
Videos and screenshots are welcome.
The GTA VI conversion, texts, pictures and spawn menu are by zVipeer. The original 3D
models belong to their authors.

CREDITS
Assetto Corsa


==================================================
PORTUGUES
==================================================
Quatro carros novos (add-on): Toyota Supra, Mazda RX-7 VeilSide, Mitsubishi Lancer Evo
e Volkswagen Golf Mk5. Nao substituem nenhum carro do jogo.

RECURSOS
- Cada carro vem com a sua cor e o seu design, com qualquer spawner
- Interior completo com painel funcionando
- Farois, lanternas, luz de freio e setas funcionando
- Limpadores e vidros funcionam
- Capo, porta-malas e portas abrem
- Danos de batida
A cor e o design sao fixos, entao as pinturas do jogo nao mudam o carro.

VOCE PRECISA DE
- GTA VI versao 1.0.2.1
- Launcher VODKA ou LarpMoreBetter
- s21carloader 1.3 ou mais novo: https://github.com/Parricidium/s21carloader/releases
- Qualquer mod menu com spawner de veiculos que suporte carros add-on
Somente um jogador / offline.
Feito e testado no VODKA. Outras instalacoes tem mods diferentes e podem se comportar
de outro jeito.

INSTALACAO
1. Feche o jogo.
2. Instale o s21carloader, se ainda nao tiver.
3. Copie a pasta "mods" deste download para a pasta do seu launcher e aceite mesclar
   e substituir os arquivos. Deve ficar assim:
      <launcher>\mods\0-zvipeer-cars.dll
      <launcher>\mods\s21carloader.dll
      <launcher>\mods\s21carloader\s21build.exe
      <launcher>\mods\andfurious.dll
      <launcher>\mods\tokyodrift.dll
      <launcher>\mods\lancer.dll
      <launcher>\mods\tokyodr.dll
      <launcher>\mods\andfurious\s21car.json   (e assim por diante, uma pasta para cada carro)
4. Na aba Mods do launcher, confira se 0-zvipeer-cars, s21carloader, andfurious,
   tokyodrift, lancer e tokyodr estao ligados. Voce pode desligar os carros que nao quiser.
5. Abra o jogo pelo launcher. A primeira vez demora um pouco mais.
O 0-zvipeer-cars.dll acha a pasta do jogo e prepara os carros que estao ligados. Todos os
meus carros usam este mesmo arquivo.

ATUALIZAR
Feche o jogo e copie a pasta "mods" por cima da antiga. Substitua os arquivos.

COMO CRIAR OS CARROS
Carro                   Nome         Codigo do veiculo
Toyota Supra            andfurious   0x755844D242F63092
Mazda RX-7 VeilSide     tokyodrift   0xDF2D2772DBC1ED30
Mitsubishi Lancer Evo   lancer       0xF18BEFAEA37B67F8
Volkswagen Golf Mk5     tokyodr      0x4288E1B7D784FF94

COM OS MEUS OUTROS CARROS
Este download tem so estes quatro carros, e funciona junto com os meus outros carros. Copie as
pastas "mods" em qualquer ordem. O s21carloader tem espaco limitado: quando nem todos os
carros ligados cabem, os que cabem sao carregados e mods\zvipeer-cars.log diz quais ficaram
de fora. O meu Gol G4 (golg4) e o Golf (tokyodr) do meu Fast and Furious Pack nao cabem
juntos.

OPCIONAL: MENU PARA CRIAR OS CARROS (so se o seu mod menu nao mostrar os carros)  [BETA]
A pasta "optional-spawner" tem um menu pequeno que cria estes carros.
Precisa do VISE com o plugin Luau (0.7.1 ou mais novo): https://github.com/letilav0/VISE
1. Copie a pasta "scripts" de dentro de optional-spawner para a pasta do seu launcher
   (ao lado do vise.ini) e aceite mesclar.
2. Abra o menu de um destes jeitos:
      - aperte a tecla IGUAL  =
      - ou abra o app "FnF Cars" no celular do jogo (sem tecla)
3. Escolha um carro. Ele aparece na sua frente. Fique em um lugar aberto.

TROCAR A TECLA
Cada um tem mods diferentes, entao essa tecla pode estar ocupada ou bloqueada no seu jogo.
Abra scripts\lib\fnf_config.luau no Bloco de Notas, mude MENU_KEY e salve. O arquivo
lista todas as teclas que voce pode usar, com nome e codigo. La voce tambem pode desligar
a tecla ou o app do celular. O app precisa de um espaco livre no celular; se ele nao
aparecer, use a tecla.

REMOVER
Se voce tem um dos carros ou guardou em uma garagem, venda e salve antes. Senao esse save pode
parar em uma tela preta. Se acontecer, coloque o carro de volta.
Depois apague o .dll e a pasta do carro em mods, por exemplo mods\lancer.dll e mods\lancer.
Se nao tem outro carro meu: apague tambem mods\0-zvipeer-cars.dll.
Menu: apague scripts\fnf_spawner.luau, e fnf_config.luau e fnf_icon.png em
scripts\lib.

OS CARROS NAO APARECEM?
- Abra mods\zvipeer-cars.log. Ele diz, em ingles simples, quais carros foram carregados,
  quais nao, e por que.
- A pasta do jogo nao foi achada: crie mods\s21carloader\s21carloader.ini com uma linha:
      game=D:\caminho\do\seu\jogo
- Os ponteiros do painel nao mexem: outro mod substitui o data.rpf do jogo, onde fica a
  lista dos paineis. Desligue esse mod para eles funcionarem.

REPOSTAGEM
Por favor, nao reposte este mod em outros sites, inteiro ou em partes, e nao venda nem
coloque atras de links pagos. Compartilhe o link da pagina original:
https://github.com/dsvipeer/zVipeers-Fast-and-Furious-Pack-GTA6
Videos e capturas de tela sao bem-vindos.
A conversao para GTA VI, os textos, as imagens e o menu de spawn sao de zVipeer. Os
modelos 3D originais pertencem aos seus autores.

CREDITOS
Assetto Corsa
