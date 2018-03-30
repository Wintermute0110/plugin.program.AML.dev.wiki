If you followed the steps in the [installation](Getting-Started-Installation) you should have a up and running Advanced Emulator Launcher plugin. Now it is time to configure it.


#### Table of Contents
[Recommended directory layout](./Getting-Started#recommended-directory-layout)  
[Setting up MAME ROMs](./Getting-Started#setting-up-mame-roms)  

[Setting up AML (Easy mode)](./Getting-Started#setting-up-aml-easy-mode)  


### Recommended directory layout

This is the recommended MAME directory layout. You have to create all the directories yourself, AML does not create any directory automatically.

|  Directory  |  Notes     |
| :---------  | :--------- |
| `/home/kodi/AML-ROMs/`              | <sub>Place MAME arcade ROMs and BIOSes here</sub> |

Remember to update your `mame.ini` configuration file to point to the correct directories where you have placed your ROMs/CHDs. Otherwise MAME won't work at all.

You will need to modify your `mame.ini` like in this example:

```
#
# CORE SEARCH PATH OPTIONS
#
homepath                  .
rompath                   roms
```


### Setting up MAME ROMs

AML supports **merged**, **split** and **non-merged** ROM sets.

Place your compressed ROMs ZIP archives in the `/home/kodi/AML-ROMs/` directory.


### Setting up AML (Easy mode)

 1. Install and run AML for the first time.

 2. Open AML settings, in the tab Paths configure the MAME executable and the ROMs path.

 3. (Optional) Configure the MAME assets path, MAME CHDs path, Software Lists hash path, Software Lists ROMs path, Software Lists CHDs path, Samples path, Catver.ini path, Catlist.ini path, Genre.ini path, nplayers.ini, bestgames.ini, series.ini.

 4. In AML root window select any item, open the context menu, select "Setup plugin". Execute, in consecutive order:

     1. Extract MAME.xml ... extracts the MAME.xml database from MAME.

     2. Build all databases converts the MAME XML database into JSON format, strips out unneeded information to boost performance, generates the filter parent/clone lists and processes the Software List XML databases.

If everything is OK you are now able to navigate all MAME ROMs (arcade/computer machines and Software Lists).

