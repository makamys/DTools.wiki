
# automation
In addition to these settings, there are some tweaks that are activated via JVM flags:

> * -Ddtools.launchWorld=WORLD : Automatically loads the world with the folder name WORLD once the main menu is reached. WORLD can be left blank, in this case the most recently played world will be loaded. Hold down shift when the main menu appears to cancel the automatic loading.

> * -Ddtools.launchMinimized : Launch Minecraft minimized. Only implemented on Windows at the moment.

> * -Ddtools.launchOnDesktop=NUMBER : Launch Minecraft on the virtual desktop with ordinal NUMBER. Only implemented on Linux at the moment. xprop has to be installed for it to work. Only tested on Openbox.
* **autoLoadDingOnWorldEntry**<br>Ding once auto-loaded world is loaded. [default: true]
* **autoLoadPauseOnWorldEntry**<br>Pause some ticks after auto-loaded world is loaded.<br>Delaying the pausing can be useful because some initialization like chunk updates won't happen while the game is paused. [default: true]
* **autoLoadPauseWaitLength**<br>How many ticks to wait before pausing an auto-loaded world. [range: 0 ~ 2147483647, default: 20]
* **freezeInputKey**<br>Press F to freeze input.<br>(Cheat feature) [default: false]

# debug

* **crasher**<br>Enables debug feature that crashes the game when pressing certain key combinations. [default: false]
* **dumpSpawnTables**<br>Adds a command to dump mob spawn tables [default: true]
* **logClassLoading**<br>Log class loading. Useful for determining the cause of 'mixin was loaded too early' issues. (You should always try adding Mixingasm first though.) [default: false]
* **logScreenshotPosition**<br>Writes the camera coordinates and world seed of each screenshot into `.minecraft/dtools/wherewasi/<world_name>.hjson` [default: false]
* **positionDeltaPrint**<br>Print change in XYZ coordinates every tick [default: false]
* **wireframe**<br>Render world in wireframe mode. Toggle using /dtools wireframe.<br>(Cheat feature) [default: false]
* **wireframeStartEnabled**<br>Enable wireframe at startup [default: false]

# profiling

* **extraRamInfo**<br>Show extra RAM info in F3 overlay. [default: false]
* **forgeBarProfiler**<br>Creates a report of how long each step of startup loading took in ./dtools/out/fml_bar_profiler.csv. [default: false]
* **frameProfilerHooks**<br>Insert hooks that lets the frame profiler profile various parts of frame rendering. If this is disabled, the frame profiler will only be able to show very limited information. [default: false]
* **frameProfilerPrint**<br>Print render tick times to log periodically. [default: false]
* **frameProfilerStartEnabled**<br>Automatically start frame profiler as soon as the game starts. [default: false]
* **methodProfilerMethods**<br>Comma-separated list of methods to profile. The results will be written to ./dtools/out/profiler-&lt;timestamp>.csv. Currently only the call count is measured. Method names have the syntax of `<canonical class name>.<method name>`, like `some.package.SomeClass.method`. [default: ]
* **serverRunTimePrinter**<br>Prints server run time. [default: false]

# tweaks

* **devWorldSetup**<br>Adds a button to the world creation GUI for convenient setup of test worlds. This can be customized in `devsetup.ini`. [default: true]
* **doWeatherCycle**<br>Backports the doWeatherCycle game rule. From Et Futurum Requiem.<br>Compatibility note: Will be disabled if Et Futurum Requiem is present. [default: true]
* **gamemodeSwitcher**<br>Switch gamemode between survival and creative when pressing F3+F4.<br>Compatibility note: Will be disabled if Et Futurum Requiem is present. [default: true]
* **sprintFlying**<br>Increase fly speed while sprinting. From Et Futurum Requiem.<br>Compatibility note: Will be disabled if Et Futurum Requiem is present. [default: true]
* **worldDeleter**<br>Adds keyboard combinations to quickly delete worlds: Pressing Alt+D in the world selection GUI will delete only the world region data, Shift+D will delete the world completely forever (a long time!) [default: false]
* **thaumcraft**<br>
    * **unlockAllAspects**<br>Show aspects for all items without having to scan them if player is in creative mode. [default: true]
