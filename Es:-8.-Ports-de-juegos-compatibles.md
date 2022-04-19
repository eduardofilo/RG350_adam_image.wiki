por @neilswann80

<details><summary>Introducción - click para expandir/colapsar</summary><p>

Una lista de mis ports independientes favoritos que juego regularmente y funcionan bien en la imagen Adán; y debajo una lista creciente de ports de juegos que también se ha confirmado que funcionan.

Si tienes sugerencias para otros ports compatible que no aparezcan en la lista, indica los enlaces a ellos en la Discussion [#191](https://github.com/eduardofilo/RG350_adam_image/discussions/191) por favor.

***TRUCO: Para todos los ports que requieren la colocación de datos del juego en el directorio home `/media/data/local/home/`, los directorios pueden ser instalados en la tarjeta interna y enlazados con un symlink al directorio. Es mucho más rápido restaurar los enlaces simbólicos después de un re-flash que todos los archivos del juego y los savegames, etc.***
</p></details>

<details><summary>Ports Recomendados - click para expandir/colapsar</summary><p>

[Tomb Raider - OpenLara](https://github.com/plrguez/OpenLara/releases)
Colocar datafiles en: `/media/sdcard/OpenLara` (también el directorio savegame)
> Android/PC/PSX/Saturn Data Files: `/media/sdcard/OpenLara/DATA/`<br>
> Opcional - PSX/Saturn Load Screen Images: `/media/sdcard/OpenLara/{BINDATA or DECDATA or DELDATA}/`<br>
> Opcional - PC FMV Files: `/media/sdcard/OpenLara/FMV/`<br>
> Opcional - PC/PS1/Saturn Audio Files: `/media/sdcard/OpenLara/audio/` (con nombre track_XX.ogg, desde 02 a 60)

[Diablo - DevilutionX](https://github.com/diasurgical/devilutionX/releases)
Colocar datafiles en ***(diabdat.mpq)*** en: `/media/data/local/home/.local/share/diasurgical/devilution` (también el directorio savegame)
TRUCO: Para automatizar el backup de savestates, añade esta línea al fichero de configuración de PY Backup:
`Diablo,True,/media/data/local/home/.local/share/diasurgical/devilution`

[Duke Nukem - EDuke32](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/EDuke32.opk)
Colocar datafiles ***(duke3d.grp)*** en: `/media/data/local/home/.eduke32`
Aquí hay un fichero de configuración [eduke32.cfg](https://github.com/eduardofilo/RG350_adam_image/files/8250402/eduke32.cfg.txt) para el mapeo de los controles (funciona en mi RG350M). Sólo borra el `.txt` del final del nombre del fichero.

[Super Mario 64 - sm64-port](https://retrogamecorps.com/2020/10/26/super-mario-64-port-for-rg350-devices/)
Sigue la guía de @retrogamecorps para crear `sm64-port.opk` de tu copia personal del juego.
Directorio de savestates: `/media/data/local/home/.sm64-port`
TRUCO: Para automatizar el backup de savestates, añade esta línea al fichero de configuración de PY Backup:
`SM64,True,/media/data/local/home/.sm64-port`

[Manic Miner](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Manic%20Miner)
Sólo porque es uno de los primeros juegos que jugué.  Me gustan los gráficos y el audio mejorados de este port, también se juega ligeramente más rápido, lo cual es un reto.
</p></details>

# Todos los ports funcionales - 167 juegos por ahora

Con agradecimiento para:

* @JORGETECH - Ver su hoja de cálculo con todos los ports probados [AQUÍ](https://github.com/JORGETECH/od-beta-ports-compat-list-spreadsheet)
* @Juanmote - Ver su lista de los ports funcionales que él ha encontrado [AQUÍ](https://github.com/eduardofilo/RG350_adam_image/discussions/191#discussioncomment-2360523)
* @a-dekker - Ha recompilado varios juegos para ODbeta [AQUÍ](https://github.com/a-dekker/repackaged-opks/branches/active)

Muchos de los juegos fueron encontrados gracias a los siguientes repositorios:

* [retrogamehandheld - Jakz](https://github.com/retrogamehandheld/OpenDingux)
* [SeongGino](https://github.com/SeongGino/RetroGame350-AppRepo)
* [RafaVico](https://github.com/RafaVico/RG350_APPREPOSITORY/tree/master/Games)

`~/` se refiere al directorio home, es decir `/media/data/local/home/` - Imágenes de preview para casi todos los juegos pueden encontrarse  [AQUÍ](https://github.com/neilswann80/RG350_adam_image/raw/master/previews.zip)
1.    [Abbaye des Morts - aka Abbey of the Dead](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Abbaye%20des%20Morts.opk) 
1.    [Abbey of Crime, the - v1.0](https://github.com/Samuel85/Abbey/releases/download/RG350_v1.0/abbey_v1.0.opk)
1.    [Abu Simbel Profanation Deluxe](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Abu%20Simbel%20Profanation%20Deluxe.opk)
1.    [Airball](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Airball.opk)
1.    [Alert](https://github.com/uncletrunks/alert_od/releases/download/r1/alert-1631805358.opk)
1.    [Alter Ego](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Alter%20Ego.opk)
1.    [Another World](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/AnotherWorld.opk)  - copiar MEMLIST.BIN y todos los ficheros BANK* a `~/.aw`
1.    [Apricots](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Apricots.opk)
1.    [Arkanoid](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Arkanoid.opk)
1.    [Art Shot](https://github.com/a-dekker/repackaged-opks/raw/geca_games/ArtShot.opk)
1.    [BallOmania](https://github.com/a-dekker/repackaged-opks/raw/o-mania/ballomania.opk)
1.    [Bathyscaphe - 20191114](https://github.com/RafaVico/RG350_APPREPOSITORY/blob/master/Games/batiscafo_20191114.opk)  - Juego de submarinos
1.    [Bermuda Syndrome](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Bermuda%20Syndrome.opk)  - Poner datafiles en `~/.bermudasyndrome/DATA` y para la música ver [ESTO](https://github.com/eduardofilo/RG350_adam_image/files/8407368/Bemuda_Syndrome_music.txt)
1.    [Biniax2](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Biniax2.opk)
1.    [Blob Wars Metal - Blob Solid](https://drive.google.com/file/d/0BwYi4RGX-HSaZ08xb3QtRjYxTVE/edit)
1.    [Blockling](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Blockling.opk)
1.    [Blockrage](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Blockrage.opk)
1.    [Brickomania](https://github.com/a-dekker/repackaged-opks/raw/o-mania/brickomania.opk)
1.    [Cannonball - aka OutRun](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Cannonball.opk)  - colocar  TOS OutRun (sitdown/upright, Rev B) en `~/.cannonball/rom`
1.    [Cannon Fodder](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Cannonfodder.opk)
1.    [Cave Story](https://github.com/retrofw/cavestory/releases/download/2020-01-15/cavestory.opk)
1.    [C-Dogs SDL](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/C-Dogs%20SDL.opk)
1.    [Chinese Paladin](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Chinese%20Paladin%20(PAL)%20SDL.opk)
1.    [Chocolate Doom](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Chocolate%20Doom%20(Explorer).opk)
1.    [Circuit Dude](http://www.crait.net/download.php?file=CircuitDudeOPK.zip)
1.    [Commander Genius - 1.8.3-v2](https://github.com/goldmojo/Commander-Genius/releases/download/v1.8.3-v2_rg350/cgenius-1.8.3-v2.opk)
1.    [Coppergreen](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Coppergreen.opk)
1.    [Deadly Eye](https://github.com/a-dekker/repackaged-opks/raw/geca_games/DeadlyEye.opk)
1.    [Descent 1 Rebirth](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Descent%201%20Rebirth.opk)  - (Opcional) Descent 1 Data Files `~/.d1x-rebirth` se utilizarán los ficheros Shareware que van incluidos si no se encuentran datafiles instalados manualmente.
1.    [Descent 2 Rebirth](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Descent%202%20Rebirth.opk)  - (Opcional) Descent 2 Data Files `~/.d2x-rebirth` se utilizarán los ficheros Shareware que van incluidos si no se encuentran datafiles instalados manualmente.
1.    [Devilutionx - aka Diablo](https://github.com/diasurgical/devilutionX/releases/download/1.3.0/devilutionx-rg350.opk)  - copiar datafiles (diabdat.mpq) a: `~/.local/share/diasurgical/devilution`
1.    [Digger](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Digger.opk)
1.    [Dink Smallwood](https://github.com/RafaVico/RG350_APPREPOSITORY/raw/master/Games/dinksmallwood.opk)
1.    [DIV Frogger](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/DIV%20Frogger.opk)
1.    [Dog Poo Game](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Dog%20Poo%20Game.opk)
1.    [EasyRPG](https://gitlab.com/gameblabla/gameblabla-releases/-/raw/master/opk/gcw0/EasyRPG_gcw0_rg350.opk)
1.    [EchoGame](https://github.com/RafaVico/RG350_APPREPOSITORY/raw/master/Games/echogame.opk)
1.    [EDuke32 - aka Duke Nukem](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/EDuke32.opk)  - copiar datafiles (duke3d.grp) a `~/.eduke32`
1.    [Escape from Minos](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Escape%20from%20Minos.opk)
1.    [Evil Australians](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Evil%20Australians.opk)
1.    [Falling Time](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Falling%20Time.opk)
1.    [Finite](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Finite.opk)
1.    [Free Heroes 2](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Free%20Heroes%202.opk)  - copiar los ficheros *.agg del juego original a `~/.fheroes2/data` y los ficheros *.mp2 de mapa a `~/.fheroes/maps`
1.    [FreeBlocks](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/FreeBlocks.opk)
1.    [FreeDink](https://rs97.bitgala.xyz/RG-350/localpack/extra_games/freedink.opk) - port de: Dink Smallwood
1.    [FreeDoom](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/FreeDoom.opk)
1.    [Fruit'Y](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Fruit'Y.opk)
1.    [Ganbare Natsuki-San!](https://gitlab.com/gameblabla/gameblabla-releases/-/raw/master/opk/gcw0/gnp.opk)
1.    [Geca Blaster 2](https://github.com/a-dekker/repackaged-opks/raw/geca_games/GecaBlaster2.opk)
1.    [Giana's Return](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Giana's%20Return.opk)
1.    [Ghouls n Ghosts Remix](https://github.com/a-dekker/repackaged-opks/raw/some_more_odbeta_fixed/ggr_056.opk) - Para usuarios de RG350M: ajustar la resolución a 640x480 en el menú de vídeo y reiniciar el juego
1.    [Griel's Quest for the Sangraal](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Griel's%20Quest%20for%20the%20Sangraal.opk)
1.    [HACX - v1.1](https://drive.google.com/file/d/18T2PP2aUD71PNVgkw7Qtq8fgk63XIkxa/view?usp=drivesdk)
1.    [Hamsters Escape](https://github.com/RafaVico/RG350_APPREPOSITORY/raw/master/Games/HamstersEscape.opk)
1.    [Hardcore fight](https://github.com/a-dekker/repackaged-opks/raw/geca_games/HardcoreFight.opk)
1.    [Hase](http://ziz.openhandhelds.org/hase/hase.opk)
1.    [Heart of Darkness](https://github.com/eduardofilo/RG350_adam_image/files/8283080/Heart.opk.zip) - copiar datafiles (hod.paf, setup.dat y todos los ficheros *.dem, *.lvl, *.sss, *.mst) a `~/hode`
1.    [Heart of The Alien - Redux](https://github.com/a-dekker/repackaged-opks/raw/hota/hota.opk)
1.    [Hex-A-Hop](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Hex-A-Hop.opk)
1.    [Hexen II](https://github.com/JohnnyonFlame/gcw0-hexen2/releases)  - copiar datafiles (Config.cfg, pak0.pak, pak1.pak, PROGS.DAT, PROGS2.DAT, Strings.txt) a `~/.hexen2/data1`
1.    [Hocoslamfy (Flappy Bird clon)](https://github.com/fgl82/hocoslamfy/releases/download/RG350-1.1/hocoslamfy-od.opk)
1.    [Homing Fever](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Homing%20Fever.opk)
1.    [Hydra Castle Labyrinth](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Hydra%20Castle%20Labyrinth.opk)
1.    [Jet Set Willy II (Remake)](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/JET%20SET%20WILLY%20II%20(Remake))
1.    [Journey to the Center of the Earth](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Journey%20to%20the%20Center%20of%20the%20Earth.zip)
1.    [Jump n Blob](https://github.com/a-dekker/repackaged-opks/raw/Jump-n-Blob/jnb.opk)
1.    [Kobo Deluxe](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Kobo%20Deluxe.opk)
1.    [KOF - Flames of Courage - v5](https://drive.google.com/open?id=1HlGJIwxKIPYay5vPuiZ89_Kh_cgyytGh)
1.    [Koules](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Koules.opk)
1.    [Last Mission](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Last%20Mission.opk)
1.    [Legend of Edgar](https://drive.google.com/file/d/0BwYi4RGX-HSadktLNS15VlNWV2M/edit)
1.    [Liero](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Liero.opk)
1.    [Manic Miner](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Manic%20Miner)
1.    [Marathon 1](https://github.com/a-dekker/repackaged-opks/raw/Marathon/Marathon_20191109.opk)
1.    [Marathon 2](https://github.com/a-dekker/repackaged-opks/raw/Marathon2_and_infinity/Marathon%202_20191109.opk)
1.    [Marathon Infinity](https://github.com/a-dekker/repackaged-opks/raw/Marathon2_and_infinity/Marathon%20Infinity_20191109.opk)
1.    [Masteries Runners](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Masteries%20Runners.opk)
1.    [MazezaM](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/MazezaM.opk)
1.    [Meritous](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Meritous.opk)
1.    [Meteroid 3D](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Meteroid3d.opk)
1.    [Metro-Cross Remake](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Metro-Cross%20Remake.opk)
1.    [Midnight Wild](http://www.crait.net/download.php?file=MidnightWildOPK.zip)
1.    [MineSweeper](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/MineSweeper.opk)
1.    [MiniSlug](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/MiniSlug.opk)
1.    [Mr. Drillux](https://github.com/jbanes/rs97-mrdrillux/releases/download/v1.1/mrdrillux.opk)
1.    [Mr. Sitwell in Turbo WC Magical Adventure](https://github.com/a-dekker/repackaged-opks/raw/geca_games/Sitwell.opk)
1.    [nCrafti](https://gitlab.com/gameblabla/gameblabla-releases/-/blob/master/opk/gcw0/ncrafti_gcw0.opk)
1.    [Nicky Boum](https://github.com/a-dekker/repackaged-opks/raw/nicky_boum/nicky_boum.opk)  - copiar datafiles (*.BLK *.CDG *.REF *.SPR *.SQX) a `~/.nicky_boum/data`
1.    [nKaruga](https://github.com/gameblabla/nKaruga/releases)
1.    [Noiz2sa](https://pdroms.de/?__df=2b0a0c1f5716043a13544b553a4d2226323a3f00170a4c4b1f0c151b191b565657521b191b5055525d56)
1.    [NXEngine](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/NXEngine.opk)  - port de: Cave Story
1.    [Odamex](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/odamex.opk)
1.    [Open Sonic](https://github.com/a-dekker/repackaged-opks/raw/some_more_odbeta_fixed/opensonic.opk)  - Para usuarios de RG350M: ajustar la resolución a "normal" en el menú de opciones.
1.    [OpenBOR - 3.0_r4165](https://drive.google.com/file/d/0BwYi4RGX-HSaNXZSWWJONktXS3c/view?resourcekey=0-PurgPpTvJb0g1mK0u0BSWg)  - copiar ficheros OpenBOR Pak en `/usr/local/share/OpenBOR/Paks/`
1.    [OpenJazz - aka Jazz Jackrabbit](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/OpenJazz.opk)  - Colocar datafiles en `~/.openjazz` con los nombres en mayúsculas excepto los ficheros `*.psm` de música que tienen que estar en minúsculas
1.    [OpenLara - aka Tomb Raider](https://github.com/plrguez/OpenLara/releases/download/20220201-od-v1.0.2/OpenLara_gles2.opk)  - Colocar datafiles en: `/media/sdcard/OpenLara`; más información en la sección Ports Recomendados
1.    [OpenTitus - aka Titus the Fox](https://drive.google.com/file/d/0BwYi4RGX-HSabWNXbF9YSHZOY2s/edit?usp=sharing)  - copiar [datafiles](https://abandonwaregames.net/download.php?game=titus%20the%20fox&os=pc&sid=0&uuid=) a `~/.titus`
1.    [OpenTyrian](https://github.com/a-dekker/repackaged-opks/raw/OpenTyrian-ODBeta-RG350M/Open%20Tyrian.opk)  - En la primera ejecución ajustar la pantalla seleccionando: `OpenTyrian -> Scaler: hq2x`
1.    [Overheated](https://github.com/a-dekker/repackaged-opks/raw/overheated/overheated.opk)
1.    [Passage](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Passage.opk)
1.    [Power Manga](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Power%20Manga.opk)
1.    [Powder](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/POWDER.opk)
1.    [PRBOOM+](https://github.com/Ninoh-FOX/PrBoom-plus-for-RG350/releases/download/v0.3bis/prboom+.opk)
1.    [Prince of Persia](https://github.com/Poligraf/sdl-pop-rg350-stock-od/releases/download/1/prince_rg350_stock_od.opk)
1.    [Puzzletube](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Puzzletube.opk)
1.    [QuarterMaster](https://github.com/hi-ban/quartermaster/releases)
1.    [Ranita (juego tipo Frogger)](https://www.mediafire.com/file/gd6yw4d3hsd9sxc/Ranita.opk/file)
1.    [REminiscence - aka Flashback](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/REminiscence.opk)  - copiar datafiles a `~/.REminiscence/data`
1.    [Ri-Li](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Ri-Li.opk)
1.    [Roadfighter](https://rs97.bitgala.xyz/RG-350/localpack/extra_games/roadfighter.opk)
1.    [Rock Rain 2](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Rock%20Rain%202.opk)
1.    [Rookie Hero - 20191120](https://github.com/RafaVico/RG350_APPREPOSITORY/raw/master/Games/rookiehero_20191120.opk)
1.    [Sabre](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Sabre.opk)
1.    [SameGoo](https://github.com/a-dekker/repackaged-opks/raw/SameGoo/SameGoo.opk)
1.    [SDL Sand](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/SDL%20Sand.opk)
1.    [SDL Scavenger](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/SDL%20Scavenger.opk)
1.    [Shadow Warrior](https://github.com/a-dekker/repackaged-opks/raw/Shadow-Warrior/Shadow%20Warrior.opk)  - copiar datafiles a `~/.jfsw/sw.grp`
1.    [Shisen-Seki](https://rs97.bitgala.xyz/RG-350/localpack/extra_games/Shisen-Seki.opk)
1.    [Shooter Game](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Shooter%20Game.opk)
1.    [Skull](https://github.com/a-dekker/repackaged-opks/raw/some_more_odbeta_fixed/Skull.opk)
1.    [Slappa!](https://github.com/a-dekker/repackaged-opks/raw/slappa/Slappa!.opk)
1.    [Snowman](https://github.com/a-dekker/repackaged-opks/raw/snowman/Snowman.opk)
1.    [Sonic Robo Blast 2](https://drive.google.com/open?id=1Lgg-sNFN8zPFdkbuk5te2CWc9iUY7rF8)
1.    [Sonic Robo Blast 2 Kart](https://gitlab.com/gameblabla/gameblabla-releases/-/raw/master/opk/gcw0/srb2kart_gcw0.opk)
1.    [Spartak Chess](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Spartak%20Chess.opk)
1.    [Spout](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Spout.opk)
1.    [Sqrxz 1](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Sqrxz.opk)
1.    [Sqrxz 2](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Sqrxz%202.opk)
1.    [Sqrxz 3](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Sqrxz%203.opk)
1.    [Sqrxz 4](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Sqrxz%204.opk)
1.    [Strange Adventure in Infinite Space](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Strange%20Adventure%20in%20Infinite%20Space.opk)
1.    [Streets of Rage Remake - v51](https://drive.google.com/open?id=1cKkZOzmYBQoocJadpLo2i8eDItSNAwCU)  - Se recomienda ajustar 'Video Options -> Shadow' de 'Reflected' a 'SOR type' para minimizar cuelgues.
1.    [Streets of Rage Remake - v52](https://ufile.io/w83ymi6o)
1.    [Super Mario 64](https://retrogamecorps.com/2020/10/26/super-mario-64-port-for-rg350-devices)  - Seguir la guía de @retrogamecorps para crear `sm64-port.opk` de tu propia copia del juego.
1.    [Super Mario War ](https://gitlab.com/gameblabla/gameblabla-releases/-/raw/master/opk/gcw0/smw_gcw0.opk?inline=false)
1.    [Super Methane Brothers](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Super%20Methane%20Brothers.opk)
1.    [Super Transball 2](https://github.com/a-dekker/repackaged-opks/raw/stransball2/stransball2.opk)
1.    [Supertux](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/SuperTux.opk)
1.    [Syobon Action](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Syobon%20Action.opk)
1.    [Tappy Plane](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Tappy%20Plane.opk)
1.    [Tecnoballz](https://github.com/RafaVico/RG350_APPREPOSITORY/raw/master/Games/tecnoballz-fixed.opk)
1.    [Tic Tac Toe](https://github.com/RafaVico/RG350_APPREPOSITORY/raw/master/Games/tic_tac_toe.opk)
1.    [Tile Word](https://github.com/a-dekker/repackaged-opks/raw/TileWorld/Tile%20World.opk)
1.    [Toki 2 - Revenge of Juju](https://www.mediafire.com/?2wckl457tcoomlf)
1.    [TomyTronic-Sky3D](https://retrogamecorps.files.wordpress.com/2020/11/tomytronic-sky_rg350_20201022.zip)
1.    [Total Devastation 2 Rebirth](https://github.com/a-dekker/repackaged-opks/raw/some_more_odbeta_fixed/TotalDevastation2R.opk)
1.    [Treasure Chasers](http://www.crait.net/download.php?file=TreasureChasersOPK.zip)
1.    [Triplane Turmoil](https://github.com/a-dekker/repackaged-opks/raw/triplane/Triplane.opk)
1.    [Triple Trapled](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Triple%20Trapled.opk)
1.    [Tron-clone](https://github.com/jamesofarrell/tron-clone/releases)
1.    [Tux Football](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Tux%20Football.opk)
1.    [UMG Demo](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/UMG%20Demo.opk)
1.    [Vectoroids](https://github.com/a-dekker/repackaged-opks/raw/vectoroids/vectoroids.opk)
1.    [Vorton](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Vorton.opk)
1.    [VVVVVV](https://github.com/jamesofarrell/VVVVVV/releases/download/1.0.0/vvvvvv.opk)  - Colocar [data.zip](https://thelettervsixtim.es/makeandplay/data.zip) en: `~/.local/share/VVVVVV/data.zip`
1.    [Wetspot 2](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Wetspot%202.opk)
1.    [Witching Hour](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Witching%20Hour.opk)
1.    [Worship Vector](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Worship%20Vector.opk)
1.    [XRick](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/XRick%20.opk)
1.    [Xump](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Xump.opk)
1.    [Yatka](https://github.com/uncletrunks/yatka/raw/master/yatka-1606088577.opk)  - Tetris klone
1.    [Zatackax](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Zatackax.opk)
1.    [Zelda - Picross](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Zelda%20-%20Picross.opk)
1.    [Zelda 1 - Return of the Hylian](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Zelda%20-%20Return%20of%20the%20Hylian.opk)
1.    [Zelda 2 - Onilink Begins](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Zelda%20-%20Onilink%20Begins.opk)
1.    [Zelda 3 - Time to Triumph](https://github.com/retrogamehandheld/OpenDingux/raw/master/Games%20%26%20Ports/Zelda%20-%20Time%20to%20Triumph%20.opk)
1.    [Zelda - Navi's Quest - v1.6](https://github.com/a-dekker/repackaged-opks/raw/Zelda-NSQ/Zelda%20-%20Navi's%20Quest%201.6.opk)

***Si tienes sugerencias para otros ports compatibles que no aparecen en la lista, por favor indica los enlaces a los mismos en la Discussion [#191](https://github.com/eduardofilo/RG350_adam_image/discussions/191)***