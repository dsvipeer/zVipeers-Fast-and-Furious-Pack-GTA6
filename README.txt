ZVIPEER'S FAST AND FURIOUS PACK - add-on cars for GTA VI
by zVipeer
Version 1.0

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
      <launcher>\mods\s21carloader.dll
      <launcher>\mods\s21carloader\s21build.exe
      <launcher>\mods\andfurious.dll
      <launcher>\mods\tokyodrift.dll
      <launcher>\mods\lancer.dll
      <launcher>\mods\tokyodr.dll
      <launcher>\mods\andfurious\s21car.json   (and so on, a folder for each car)
4. In the launcher's Mods tab, check that s21carloader, andfurious, tokyodrift, lancer and
   tokyodr are on. You can turn off the cars you do not want.
5. Start the game through the launcher. The first start takes a little longer.

SPAWN
Car                     Name         Vehicle code
Toyota Supra            andfurious   0x755844D242F63092
Mazda RX-7 VeilSide     tokyodrift   0xDF2D2772DBC1ED30
Mitsubishi Lancer Evo   lancer       0xF18BEFAEA37B67F8
Volkswagen Golf Mk5     tokyodr      0x4288E1B7D784FF94

WITH MY OTHER CARS
The pack works together with my Constellation and my GT-R.
- With my Gol G4, turn off either the Gol (golg4) or the Golf (tokyodr) in the Mods tab.
  s21carloader has no room for both, and loads no add-on car while both are on.
- The small golg4, conste and nissang folders in the download let those cars share the list
  of live dials with the pack. If you install one of them after the pack, copy the pack's
  "mods" folder once more.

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
Spawn menu: delete scripts\fnf_spawner.luau, and fnf_config.luau and fnf_icon.png
in scripts\lib.

THEY DO NOT SHOW UP?
- Open mods\s21carloader\s21build_sortie.txt. It says what went wrong.
- "the game's folder is not found": create mods\s21carloader\s21carloader.ini with one line:
      game=D:\path\to\your\game
- "would run past the archive": the loader has no room for all your add-on cars together,
  and then loads none of them. Turn another add-on car off in the Mods tab.
- "an entry another car gives differently": copy the "mods" folder of this pack once more
  and replace the files.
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
      <launcher>\mods\s21carloader.dll
      <launcher>\mods\s21carloader\s21build.exe
      <launcher>\mods\andfurious.dll
      <launcher>\mods\tokyodrift.dll
      <launcher>\mods\lancer.dll
      <launcher>\mods\tokyodr.dll
      <launcher>\mods\andfurious\s21car.json   (e assim por diante, uma pasta para cada carro)
4. Na aba Mods do launcher, confira se s21carloader, andfurious, tokyodrift, lancer e tokyodr
   estao ligados. Voce pode desligar os carros que nao quiser.
5. Abra o jogo pelo launcher. A primeira vez demora um pouco mais.

COMO CRIAR OS CARROS
Carro                   Nome         Codigo do veiculo
Toyota Supra            andfurious   0x755844D242F63092
Mazda RX-7 VeilSide     tokyodrift   0xDF2D2772DBC1ED30
Mitsubishi Lancer Evo   lancer       0xF18BEFAEA37B67F8
Volkswagen Golf Mk5     tokyodr      0x4288E1B7D784FF94

COM OS MEUS OUTROS CARROS
O pack funciona junto com o meu Constellation e o meu GT-R.
- Com o meu Gol G4, desligue o Gol (golg4) ou o Golf (tokyodr) na aba Mods. O s21carloader
  nao tem espaco para os dois, e nao carrega nenhum carro add-on com os dois ligados.
- As pastas pequenas golg4, conste e nissang do download servem para esses carros dividirem
  a lista dos paineis com o pack. Se voce instalar um deles depois do pack, copie a pasta
  "mods" do pack mais uma vez.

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
Menu: apague scripts\fnf_spawner.luau, e fnf_config.luau e fnf_icon.png em
scripts\lib.

OS CARROS NAO APARECEM?
- Abra mods\s21carloader\s21build_sortie.txt. Ele diz o que deu errado.
- "the game's folder is not found": crie mods\s21carloader\s21carloader.ini com uma linha:
      game=D:\caminho\do\seu\jogo
- "would run past the archive": o loader nao tem espaco para todos os seus carros add-on
  juntos, e entao nao carrega nenhum. Desligue outro carro add-on na aba Mods.
- "an entry another car gives differently": copie a pasta "mods" deste pack mais uma vez e
  substitua os arquivos.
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
