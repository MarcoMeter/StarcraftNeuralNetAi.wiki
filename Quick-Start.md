In order to execute my Ai module, follow these steps:

1. Install Starcraft Broodwar version 1.16.1
2. Download and install [BWAPI](https://github.com/bwapi/bwapi/releases/tag/v4.1.2) version 4.1.2 using the exe
3. (Optional) Make sure that everything works by running the 'ExampleAiModule.dll' which comes with BWAPI (check BWAPI repository for further instructions)
4. Create the folder Starcraft/bwapi-data/AI if it doesn't exist already
5. [Download](louisendorf.de/marco/StarcraftAi.zip) my file package
5. Paste the binaries inside the previously created AI folder
6. Paste the map file 'blank10Mvs10M.scm' inside the maps folder (create a subdirectory if desired)
7. Run the 'Chaoslauncher - MultiInstance' (located inside the BWAPI folders)
8. Check 'BWAPI 4.1.2 Injector [Release]' and if desired 'W-Mode 1.02' (enables windowed mode)
9. Configure 'bwapi.ini' by selecting 'BWAPI 4.1.2 Injector [Release]'
10. Replace the line 'ai     = bwapi-data/AI/ExampleAiModule.dll' with 'ai     = bwapi-data/AI/cs/BroodwarLoader.dll, bwapi-data/AI/cs/BroodwarLoader.dll'
11. Launch two instances of Starcraft and navigate to the Multiplayer Local Pc menu
12. Create a game and select the previously downloaded map, make sure to use 'Custom Map Settings'
13. Connect the second Starcraft instance

The BroodwarLoader.dll injects the build bot. The binary of that bot has to be referenced inside the BroodwarLoader.config. 