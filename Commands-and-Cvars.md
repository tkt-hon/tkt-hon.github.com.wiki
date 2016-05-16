`Ctrl+F8` opens console.

# Development Cvars

* `set host_dynamicResReload true`
* `set con_notify true`
* `set con_notifyLines 20`
* `set cg_botDebug true`
* `set sv_botDebug true`
* `set cg_drawSelectedPath true`
* `set host_timeScale <0.1 ... 100.0>`
* `set lua_warningsAsErrors true`

# Development commands

* `ReloadBots`
* `ReloadRes`
* `ReloadTeamBots`
* `LuaFunctions [<key word>]`

# Custom modes from tournament utils

* `set teambotmanager_legion <team name>`
* `set teambotmanager_hellbourne <team name>`

    `BindImpulse game SPACE Cmd "ServerPause"`
    `BindImpulse game SHIFT+SPACE Cmd "\"ServerUnpause\""`
    `BindImpulse game SUBTRACT Cmd "\"LevelMax"`
    `BindImpulse game NUM0 Cmd "\"go\""`
    `BindImpulse game NUM4 Cmd "host_timescale 0.1;cam_scrollSpeed 30000.0000"`
    `BindImpulse game NUM7 Cmd "host_timescale 0.5;cam_scrollSpeed 6000.0000"`
    `BindImpulse game NUM8 Cmd "host_timescale 1;cam_scrollSpeed 3000.0000"`
    `BindImpulse game NUM9 Cmd "host_timescale 10;cam_scrollSpeed 300.0000"`

# Replay recording

* To start replay write: `ReplayRecordStart <name_of_replay.honreplay>`
* To enable autosave: `set sv_autosaveReplay true`
* To manually stop replay recording and save it: `ReplayRecordStop`

# Fun etc

* `set _microStore_tauntUnlocked true`

# Useful stuff from forums:

http://forums.heroesofnewerth.com/showthread.php?491207-Recommendations-on-bot-testing-development