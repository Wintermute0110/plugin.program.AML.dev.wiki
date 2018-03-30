If you followed the steps in the [installation](Getting-Started-Installation) you should have a up and running Advanced Emulator Launcher plugin. Now it is time to configure it.


#### Table of Contents
[Recommended directory layout](./Getting-Started#recommended-directory-layout)  
[Setting up MAME ROMs](./Getting-Started#setting-up-mame-roms)  
[Setting up MAME CHDs (Optional)](./Getting-Started#setting-up-mame-chds-optional)  
[Setting up MAME Samples (Optional)](./Getting-Started#running-ael-for-the-first-time)  
[Setting up MAME INI files (Optional)](./Getting-Started#running-ael-for-the-first-time)  
[Setting up MAME DAT files (Optional)](./Getting-Started#running-ael-for-the-first-time)  
[Setting up MAME Assets (Optional)](./Getting-Started#running-ael-for-the-first-time)  
[Setting up Software Lists ROMs (Optional)](./Getting-Started#running-ael-for-the-first-time)  
[Setting up Software Lists CHDs (Optional)](./Getting-Started#running-ael-for-the-first-time)  
[Setting up Software Lists Assets (Optional)](./Getting-Started#running-ael-for-the-first-time)  

[Setting up AML (Easy mode)](./Getting-Started#running-ael-for-the-first-time)  
[Setting up AML (Advanced mode)](./Getting-Started#running-ael-for-the-first-time)  

### Recommended directory layout

This is the recommended MAME directory layout. You have to create all the directories yourself, AML does not create any directory automatically.

|  Directory  |  Notes     |
| :---------  | :--------- |
| `/home/kodi/AML-ROMs/`            | <sub>Place MAME arcade ROMs and BIOSes here</sub> |
| `/home/kodi/AML-assets/`          | <sub>(Optional) Place MAME and Software Lists assets here</sub> |
| <sub>/home/kodi/AML-assets/samples/</sub>    | <sub>(Optional) MAME sample ZIPs</sub> |
| <sub>/home/kodi/AML-assets/artwork/</sub>    | <sub>(Optional) MAME artwork ZIPs</sub> |
| <sub>/home/kodi/AML-CHDs/</sub>              | <sub>(Optional) Place the CHDs here</sub> |
| <sub>/home/kodi/AML-SL-ROMs/</sub>           | <sub>(Optional) Place the Software Lists ROMs here</sub> |
| <sub>/home/kodi/AML-SL-CHDs/</sub>           | <sub>(Optional) Place the Software Lists CHDs here</sub> |
| `/home/kodi/AML-DATs/bestgames.ini` | <sub>(Optional) Best games catalog</sub> |
| `/home/kodi/AML-DATs/catlist.ini`   | <sub>(Optional) Catlist</sub> |
| `/home/kodi/AML-DATs/catver.ini`    | <sub>(Optional) Catver</sub> |
| <sub>/home/kodi/AML-DATs/command.dat</sub>   | <sub>(Optional) Command DAT</sub> |
| <sub>/home/kodi/AML-DATs/gameinit.dat</sub>  | <sub>(Optional) Gameinit DAT</sub> |
| <sub>/home/kodi/AML-DATs/genre.ini</sub>     | <sub>(Optional) Genre</sub> |
| <sub>/home/kodi/AML-DATs/history.dat</sub>   | <sub>(Optional) History DAT</sub> |
| <sub>/home/kodi/AML-DATs/mameinfo.dat</sub>  | <sub>(Optional) MAME Info DAT</sub> |
| <sub>/home/kodi/AML-DATs/nplayers.ini</sub>  | <sub>(Optional) Number of players</sub> |
| <sub>/home/kodi/AML-DATs/series.ini</sub>    | <sub>(Optional) Series catalog</sub> |

Remember to update your `mame.ini` configuration file to point to the correct directories where you have placed your ROMs/CHDs. Otherwise MAME won't work at all.

You will need to modify your `mame.ini` like in this example:

```
#
# CORE SEARCH PATH OPTIONS
#
homepath                  .
rompath                   roms
hashpath                  hash
samplepath                samples
artpath                   artwork
ctrlrpath                 ctrlr
inipath                   .;ini;ini/presets
fontpath                  .
cheatpath                 cheat
crosshairpath             crosshair
pluginspath               plugins
languagepath              language
swpath                    software
```


### Setting up MAME ROMs

Supported MAME ROM sets: AML currently supports split and non-merged sets. Merged sets are not supported at the moment.


### Setting up MAME CHDs (Optional)


### Setting up MAME Samples (Optional)


### Setting up MAME INI files (Optional)

`Catver.ini`, `Catlist.ini`, `Genre.ini`, `NPlayers.ini`, `Bestgames.ini` and `Series.ini` are optional but recommended.

 * If you configure `Catver.ini` then filter **Machines by Category (Catver)** becomes available. You can download `catver.ini` from [progretto-SNAPS]().

 * If you configure Catlist.ini then filter Machines by Category (Catlist) becomes available. You can download catver.ini from [progretto-SNAPS]().

 * If you configure Genre.ini then filter Machines by Category (Genre) becomes available. You can download catver.ini from [progretto-SNAPS]().

 * If you configure Nplayers.ini then filter Machines by Number of players becomes available. You can download this file from [Arcade Belgium]().

 * If you configure Bestgames.ini then filter Machines by Score becomes available. You can download this file from [progretto-SNAPS]().

 * If you configure Series.ini then filter Machines by Series becomes available. You can download this file from [progretto-SNAPS]().

 
### Setting up MAME DAT files (Optional)

AML supports History.dat, MAMEInfo.dat, Gameinit.dat and Command.dat. All these files are optional.

 * You can download History.dat from Arcade History.

 * You can download MAMEInfo.dat from MASH's MAMEINFO.

 * You can download Gameinit.dat from progretto-SNAPS.

 * You can download Command.dat from progretto-SNAPS.


### Setting up MAME Assets (Optional)

Place MAME assets/artwork in the following directories:

|  Directory  |  Notes     |
| :---------  | :--------- |
| <sub>`/home/kodi/AML-ROMs/`</sub>            | <sub>Place MAME arcade ROMs and BIOSes here</sub> |

/home/kodi/AML-assets/artpreviews/   --> MAME artpreview PNG files
/home/kodi/AML-assets/artwork/       --> MAME artwork ZIP files
/home/kodi/AML-assets/cabinets/      --> MAME cabinets
/home/kodi/AML-assets/clearlogos/    --> MAME clearlogos/wheels
/home/kodi/AML-assets/cpanels/       --> MAME control panels
/home/kodi/AML-assets/fanarts/       --> AML will create MAME Fanarts here
/home/kodi/AML-assets/flyers/        --> MAME flyers
/home/kodi/AML-assets/manuals/       --> MAME machine PDF/CBZ/CBR manuals
/home/kodi/AML-assets/marquees/      --> MAME marquees
/home/kodi/AML-assets/PCBs/          --> MAME PCBs
/home/kodi/AML-assets/samples/       --> MAME Sample ZIP files
/home/kodi/AML-assets/snaps/         --> MAME in-game screenshots
/home/kodi/AML-assets/titles/        --> MAME title screenshots
/home/kodi/AML-assets/videosnaps/    --> MAME trailers (MP4 format)


Note that the Software List artwork collections ZIP or Torrent files follow this naming scheme so you only have to decompress or copy the ZIP file/torrent in the appropiate directory.

AML doesn't have (and never will have) asset/artwork scrapers. You can however download full MAME artwork collections from here:

 * Progretto SNAPs MAME Artwork The definitive place in the universe for MAME (and Software Lists) assets.

 * Internet Archive: The Internet Archive is full of treasures! Make sure you do a comprehensive search!

 * Pleasuredome Look for the MAME EXTRAs torrent. It includes a complete and up-to-date MAME artwork collection based on the contents of Progretto SNAPs (*).

 * EmuMovies Has some good artwork collections for MAME (*).

 * HyperSpin Media Forum for HyperSpin users containing artpacks. Clearlogos are called 'Wheels' in HyperSpin parlance (*).

(*) Registration Required


### Setting up Software Lists ROMs (Optional)


Software Lists hash path is a subdirectory inside the MAME installation directory which contains the Software Lists XML databases.

 * Linux users in Debian/Ubuntu it is typically located in /usr/share/games/mame/hash/.

 * Windows users if you installed MAME in E:\MAME then the Software Lists hash path would be located in E:\MAME\hash\.


The Software Lists ROMs/CHDs must be in a subdirectory whose name must match each Software List name, like in the following example:
Code:
/home/kodi/AML-SL-ROMs/32x/game_1.zip      --> ROMs for 32x Software List
/home/kodi/AML-SL-ROMs/32x/game_2.zip      
...
/home/kodi/AML-SL-ROMs/megadriv/game_1.zip --> ROMs for megadriv Software List
/home/kodi/AML-SL-ROMs/megadriv/game_2.zip
...


### Setting up Software Lists CHDs (Optional)



### Setting up Software Lists Assets (Optional)


|  Directory  |  Notes     |
| :---------  | :--------- |
| <sub>`/home/kodi/AML-ROMs/`</sub>            | <sub>Place MAME arcade ROMs and BIOSes here</sub> |
/home/kodi/AML-assets/covers_SL/     --> Software Lists covers/boxfronts
/home/kodi/AML-assets/fanarts_SL/    --> AML will create SL Fanarts here
/home/kodi/AML-assets/manuals_SL/    --> SL items PDF/CBZ/CBR manuals
/home/kodi/AML-assets/snaps_SL/      --> Software Lists in-game screenshots
/home/kodi/AML-assets/titles_SL/     --> Software Lists in-game screenshots
/home/kodi/AML-assets/videosnaps_SL/ --> Software Lists trailers (MP4 format)


MAME machines have a broad range of assets, including Cabinets, Clearlogos, Control Panels, Flyers, PCBs, in-game snaps and title screenshots. Software Lists, however, only have Covers/Boxfronts, in-game snaps and title screenshots. The covers, snaps and titles of each software list must be in their own subdirectory like in this example:

Code:
/home/kodi/AML-assets/covers_SL/32x/       --> Covers for 32x Software List
/home/kodi/AML-assets/covers_SL/megadriv/  --> Covers for megadriv Software List
...
/home/kodi/AML-assets/snaps_SL/32x/        --> Snaps for 32x Software List
/home/kodi/AML-assets/snaps_SL/megadriv/   --> Snaps for megadriv Software List
...


### Setting up AML (Easy mode)

 1. Install and run AML for the first time.

 2. Open AML settings, in the tab Paths configure the MAME executable and the ROMs path.

 3. (Optional) Configure the MAME assets path, MAME CHDs path, Software Lists hash path, Software Lists ROMs path, Software Lists CHDs path, Samples path, Catver.ini path, Catlist.ini path, Genre.ini path, nplayers.ini, bestgames.ini, series.ini.

 4. In AML root window select any item, open the context menu, select "Setup plugin". Execute, in consecutive order:

     1. Extract MAME.xml ... extracts the MAME.xml database from MAME.

     2. Build all databases converts the MAME XML database into JSON format, strips out unneeded information to boost performance, generates the filter parent/clone lists and processes the Software List XML databases.

     3. Scan everyting scans your MAME machine ROMs, CHDs and Samples, Software Lists ROMs and CHDs, and MAME machines and Software Lists assets/artwork. Sets all tags having a ? to the appropriate value.

If everything is OK you are now able to navigate all MAME ROMs (arcade/computer machines and Software Lists).


### Setting up AML (Advanced mode)

The `Setup plugin`, `Step by step ...` menu allows you to execute the AML database setup process step by step, as opposed to automatically. For example, if you install/copy new MAME assets you can execute `Scan MAME assets/artwork ...` to bring the MAME machine artwork database up-to-date. Alternatively, you can run Scan everyting to bring all ROMs/assets databases up-to-date but it will take much longer.
