This page describes how to configure AML with all the features and options available. Depending on the features you need, you may choose which of the optional features you want although it is recommended that you setup everything.

#### Table of Contents
[Recommended directory layout](#recommended-directory-layout)  
[Notes for Windows users](#notes-for-Windows-users)  

[Setting up MAME ROMs](#setting-up-mame-roms)  
[Setting up MAME CHDs (Optional)](#setting-up-mame-chds-optional)  
[Setting up MAME Samples (Optional)](#running-ael-for-the-first-time)  
[Setting up MAME INI files (Optional)](#running-ael-for-the-first-time)  
[Setting up MAME DAT files (Optional)](#running-ael-for-the-first-time)  
[Setting up MAME Assets (Optional)](#running-ael-for-the-first-time)  
[Setting up Software Lists ROMs (Optional)](#running-ael-for-the-first-time)  
[Setting up Software Lists CHDs (Optional)](#running-ael-for-the-first-time)  
[Setting up Software Lists Assets (Optional)](#running-ael-for-the-first-time)  

[Configuring AML](#configuring-AML)  
[Setting up AML](#setting-up-aml-easy-mode)  
[Setting up AML (Advanced mode)](#setting-up-aml-advanced-mode)  
[Getting started with AML](#getting-started-with-AML)  

### Recommended directory layout

This is the recommended MAME directory layout. You have to create all the directories yourself, AML does not create any directory automatically.

|  Directory  |  Notes     |
| :---------  | :--------- |
| `/home/kodi/AML-ROMs/`              | <sub>Place MAME arcade ROMs and BIOSes here</sub> |
| `/home/kodi/AML-assets/`            | <sub>(Optional) Place MAME and Software Lists assets here</sub> |
| `/home/kodi/AML-assets/samples/`    | <sub>(Optional) MAME sample ZIPs</sub> |
| `/home/kodi/AML-assets/artwork/`    | <sub>(Optional) MAME artwork ZIPs</sub> |
| `/home/kodi/AML-CHDs/`              | <sub>(Optional) Place the CHDs here</sub> |
| `/home/kodi/AML-SL-ROMs/`           | <sub>(Optional) Place the Software Lists ROMs here</sub> |
| `/home/kodi/AML-SL-CHDs/`           | <sub>(Optional) Place the Software Lists CHDs here</sub> |
| `/home/kodi/AML-DATs/bestgames.ini` | <sub>(Optional) Best games catalog</sub> |
| `/home/kodi/AML-DATs/catlist.ini`   | <sub>(Optional) Catlist</sub> |
| `/home/kodi/AML-DATs/catver.ini`    | <sub>(Optional) Catver</sub> |
| `/home/kodi/AML-DATs/command.dat`   | <sub>(Optional) Command DAT</sub> |
| `/home/kodi/AML-DATs/gameinit.dat`  | <sub>(Optional) Gameinit DAT</sub> |
| `/home/kodi/AML-DATs/genre.ini`     | <sub>(Optional) Genre</sub> |
| `/home/kodi/AML-DATs/history.dat`   | <sub>(Optional) History DAT</sub> |
| `/home/kodi/AML-DATs/mameinfo.dat`  | <sub>(Optional) MAME Info DAT</sub> |
| `/home/kodi/AML-DATs/nplayers.ini`  | <sub>(Optional) Number of players</sub> |
| `/home/kodi/AML-DATs/series.ini`    | <sub>(Optional) Series catalog</sub> |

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

### Notes for Windows users

The instructions in this guide focus on Linux because it is the operating system used for development and testing. Windows users just need to transform the Linux paths and filenames to configure their setup. For example:

| Linux path            | Windows path  |
|-----------------------|---------------|
| `/home/kodi/AML-ROMs` | `E:\AML-ROMs` |

### Setting up MAME ROM ZIPs

AML supports **merged**, **split** and **non-merged** ROM sets.

Place your compressed ROMs ZIP archives in the `/home/kodi/AML-ROMs/` directory.


### Setting up MAME CHDs (Optional)

AML supports **merged** and **split** CHD sets.

Place you CHD files in the `/home/kodi/AML-CHDs/` directory. The CHD of a machine must be in a subdirectory with the same name as the machine. For example:

```
/home/kodi/AML-CHDs/sfiii/chd_name.chd
```


### Setting up MAME Samples (Optional)

Place the compressed Samples into the `` directory.


### Setting up MAME INI files (Optional)

All INI files are optional and enable additional MAME filters.

 * If you configure `Catver.ini` then filter **Machines by Category (Catver)** becomes available. You can download `catver.ini` from [progretto-SNAPS](http://www.progettosnaps.net/catver/).

 * If you configure Catlist.ini then filter Machines by Category (Catlist) becomes available. You can download catver.ini from [progretto-SNAPS](http://www.progettosnaps.net/catver/).

 * If you configure Genre.ini then filter Machines by Category (Genre) becomes available. You can download catver.ini from [progretto-SNAPS](http://www.progettosnaps.net/catver/).

 * If you configure Nplayers.ini then filter Machines by Number of players becomes available. You can download this file from [Arcade Belgium](http://nplayers.arcadebelgium.be/).

 * If you configure Bestgames.ini then filter Machines by Score becomes available. You can download this file from [progretto-SNAPS](http://www.progettosnaps.net/bestgames/).

 * If you configure Series.ini then filter Machines by Series becomes available. You can download this file from [progretto-SNAPS](http://www.progettosnaps.net/series/).

 
### Setting up MAME DAT files (Optional)

AML supports History.dat, MAMEInfo.dat, Gameinit.dat and Command.dat. All these files are optional.

 * You can download History.dat from [Arcade History](https://www.arcade-history.com/?page=download).

 * You can download MAMEInfo.dat from [MASH's MAMEINFO](http://mameinfo.mameworld.info/).

 * You can download Gameinit.dat from [progretto-SNAPS](http://www.progettosnaps.net/gameinit/).

 * You can download Command.dat from [progretto-SNAPS](http://www.progettosnaps.net/command/).


### Setting up MAME Assets (Optional)

Place MAME assets/artwork in the following directories:

|  Directory  |  Notes     |
| :---------  | :--------- |
| `/home/kodi/AML-assets/artpreviews/`   | <sub>MAME artpreview PNG files</sub> |
| `/home/kodi/AML-assets/artwork/`       | <sub>MAME artwork ZIP files</sub> |
| `/home/kodi/AML-assets/cabinets/`      | <sub>MAME cabinets</sub> |
| `/home/kodi/AML-assets/clearlogos/`    | <sub>MAME clearlogos/wheels</sub> |
| `/home/kodi/AML-assets/cpanels/`       | <sub>MAME control panels</sub> |
| `/home/kodi/AML-assets/fanarts/`       | <sub>AML will create MAME Fanarts here</sub> |
| `/home/kodi/AML-assets/flyers/`        | <sub>MAME flyers</sub> |
| `/home/kodi/AML-assets/manuals/`       | <sub>MAME machine PDF/CBZ/CBR manuals</sub> |
| `/home/kodi/AML-assets/marquees/`      | <sub>MAME marquees</sub> |
| `/home/kodi/AML-assets/PCBs/`          | <sub>MAME PCBs</sub> |
| `/home/kodi/AML-assets/samples/`       | <sub>MAME Sample ZIP files</sub> |
| `/home/kodi/AML-assets/snaps/`         | <sub>MAME in-game screenshots</sub> |
| `/home/kodi/AML-assets/titles/`        | <sub>MAME title screenshots</sub> |
| `/home/kodi/AML-assets/videosnaps/`    | <sub>MAME trailers (MP4 format)</sub> |


Note that the Software List artwork collections ZIP or Torrent files follow this naming scheme so you only have to decompress or copy the ZIP file/torrent in the appropiate directory.

AML doesn't have (and never will have) asset/artwork scrapers. You can however download full MAME artwork collections from here:

 * [Progretto SNAPs MAME Artwork](http://www.progettosnaps.net/) The definitive place in the universe for MAME (and Software Lists) assets.

 * [Internet Archive](https://archive.org/details/MameArtwork) The Internet Archive is full of treasures! Make sure you do a comprehensive search!

 * [Pleasuredome](http://www.pleasuredome.org.uk/) Look for the MAME EXTRAs torrent. It includes a complete and up-to-date MAME artwork collection based on the contents of Progretto SNAPs (*).

 * [EmuMovies](http://emumovies.com/) Has some good artwork collections for MAME (*).

 * [HyperSpin Media](http://www.hyperspin-fe.com/files/category/2-hyperspin-media/) Forum for HyperSpin users containing artpacks. Clearlogos are called 'Wheels' in HyperSpin parlance (*).

(*) Registration Required


### Setting up Software Lists ROMs (Optional)


Software Lists hash path is a subdirectory inside the MAME installation directory which contains the Software Lists XML databases.

 * Linux users in Debian/Ubuntu it is typically located in `/usr/share/games/mame/hash/`.

 * Windows users if you installed MAME in E:\MAME then the Software Lists hash path would be located in `E:\MAME\hash\`.

The Software Lists ROMs/CHDs must be in a subdirectory whose name must match each Software List name, like in the following example:

```
/home/kodi/AML-SL-ROMs/32x/game_1.zip      --> ROMs for 32x Software List
/home/kodi/AML-SL-ROMs/32x/game_2.zip      
...
/home/kodi/AML-SL-ROMs/megadriv/game_1.zip --> ROMs for megadriv Software List
/home/kodi/AML-SL-ROMs/megadriv/game_2.zip
...
```

### Setting up Software Lists CHDs (Optional)



### Setting up Software Lists Assets (Optional)

|  Directory  |  Notes     |
| :---------  | :--------- |
| `/home/kodi/AML-assets/covers_SL/`     | <sub>Software Lists covers/boxfronts</sub> |
| `/home/kodi/AML-assets/fanarts_SL/`    | <sub>AML will create SL Fanarts here</sub> |
| `/home/kodi/AML-assets/manuals_SL/`    | <sub>SL items PDF/CBZ/CBR manuals</sub> |
| `/home/kodi/AML-assets/snaps_SL/`      | <sub>Software Lists in-game screenshots</sub> |
| `/home/kodi/AML-assets/titles_SL/`     | <sub>Software Lists in-game screenshots</sub> |
| `/home/kodi/AML-assets/videosnaps_SL/` | <sub>Software Lists trailers (MP4 format)</sub> |

MAME machines have a broad range of assets, including Cabinets, Clearlogos, Control Panels, Flyers, PCBs, in-game snaps and title screenshots. Software Lists, however, only have Covers/Boxfronts, in-game snaps and title screenshots. The covers, snaps and titles of each software list must be in their own subdirectory like in this example:

|  Directory  |  Notes     |
| :---------  | :--------- |
| `/home/kodi/AML-assets/covers_SL/32x/`      | <sub>Covers for 32x Software List</sub> |
| `/home/kodi/AML-assets/covers_SL/megadriv/` | <sub>Covers for megadriv Software List</sub> |
| `/home/kodi/AML-assets/snaps_SL/32x/`       | <sub>Snaps for 32x Software List</sub> |
| `/home/kodi/AML-assets/snaps_SL/megadriv/`  | <sub>Snaps for megadriv Software List</sub> |


### Setting up AML (Easy mode)

 1. Install and run AML for the first time.

 2. Open **AML addon settings**, in the tab **Paths** configure the **MAME executable** and the **ROM path**.

 3. **Path configuration** Configure the MAME assets path, MAME CHDs path, Software Lists hash path, Software Lists ROMs path, Software Lists CHDs path and Samples path
 
 4. **INI files path configuration** Catver.ini path, Catlist.ini path, Genre.ini path, nplayers.ini, bestgames.ini, series.ini.

 5. **DAT files path configuration** History.dat, Mameinfo.dat, Gameinit.dat, ar.dat.

 6. **Artwork path configuration** Catver.ini path, Catlist.ini path, Genre.ini path, nplayers.ini, bestgames.ini, series.ini.

 7. In AML root window select any item, open the context menu, select "Setup plugin". Execute, in consecutive order:

     1. **Extract MAME.xml ...** extracts the MAME.xml database from MAME.

     2. **Build all databases** converts the MAME XML database into JSON format, strips out unneeded information to boost performance, generates the filter parent/clone lists and processes the Software List XML databases.

     3. **Scan everyting** scans your MAME machine ROMs, CHDs and Samples, Software Lists ROMs and CHDs, and MAME machines and Software Lists assets/artwork. Sets all tags having a ? to the appropriate value.

If everything is OK you are now able to navigate all MAME ROMs (arcade/computer machines and Software Lists).


### Setting up AML (Advanced mode)

The `Setup plugin`, `Step by step ...` menu allows you to execute the AML database setup process step by step, as opposed to automatically. For example, if you install/copy new MAME assets you can execute `Scan MAME assets/artwork ...` to bring the MAME machine artwork database up-to-date. Alternatively, you can run Scan everyting to bring all ROMs/assets databases up-to-date but it will take much longer.
