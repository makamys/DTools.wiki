# _general

Features marked as (Cheat feature) are only available in creative mode, or in a dev environment.

### dtoolsCommand
Enables the /dtools command, used to access various features. Invoke it in-game for additional information. [default: true]

# automation

In addition to these settings, there are some tweaks that are activated via JVM flags:

* -Ddtools.launchWorld=WORLD : Automatically loads the world with the folder name WORLD once the main menu is reached. WORLD can be left blank, in this case the most recently played world will be loaded. Hold down shift when the main menu appears to cancel the automatic loading.

* -Ddtools.launchMinimized : Launch Minecraft minimized. Only implemented on Windows at the moment.

* -Ddtools.launchOnDesktop=NUMBER : Launch Minecraft on the virtual desktop with ordinal NUMBER. Only implemented on Linux at the moment. xprop has to be installed for it to work. Only tested on Openbox.

### autoLoadDingOnWorldEntry
Ding once auto-loaded world is loaded. [default: true]

### autoLoadPauseOnWorldEntry
Pause some ticks after auto-loaded world is loaded.\nDelaying the pausing can be useful because some initialization like chunk updates won't happen while the game is paused. [default: true]

### autoLoadPauseWaitLength
How many ticks to wait before pausing an auto-loaded world. [range: 0 ~ 2147483647, default: 20]

### freezeInputKey
Press F to freeze input.

(Cheat feature) [default: false]

# debug

### crasher
Enables debug feature that crashes the game when pressing certain key combinations. [default: false]

### positionDeltaPrint
Print change in XYZ coordinates every tick [default: false]

### wireframe
Render world in wireframe mode. Toggle using /dtools wireframe.

(Cheat feature) [default: false]

### wireframeStartEnabled
Enable wireframe at startup [default: false]

# profiling

### extraRamInfo
Show extra RAM info in F3 overlay. [default: false]

### forgeBarProfiler
Creates a report of how long each step of startup loading took in ./dtools/out/fml_bar_profiler.csv. [default: false]

### frameProfilerHooks
Insert hooks that lets the frame profiler profile various parts of frame rendering. If this is disabled, the frame profiler will only be able to show very limited information. [default: false]

### frameProfilerPrint
Print render tick times to log periodically. [default: false]

### frameProfilerStartEnabled
Automatically start frame profiler as soon as the game starts. [default: false]

### methodProfilerMethods
Comma-separated list of methods to profile. The results will be written to ./dtools/out/profiler-&lt;timestamp>.csv. Currently only the call count is measured. Method names have the syntax of `<canonical class name>.<method name>`, like `some.package.SomeClass.method`. [default: ]

### serverRunTimePrinter
Prints server run time. [default: false]

