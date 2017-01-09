# Tasks and notes

## Infowerkstatt:
- Erste Zwischenpräsentation abgeben: 17. Jan., 10 Uhr
- Zweite Zwischenpräsentation: 24. Jan., 10 Uhr
- Poster: 26. Jan., Mitternacht
- Postermesse/Endpräsentation: 6. Feb.

## Github:
- minigame wiki guide: "how to create minigame from template class" or something (assigned: DW)
- recreate this todo via bugs/issue list?
- assign tasks to todo items
- transition of prototype repo, branch or clone
- all team members should have github account
- upload graphics and sound files to github main repo
- upload presentation files to github main repo
- split this doc into multiple wiki pages?

## Foundational stuff:
- libraries: libgdx, kryonet
	- something else for minigames like bullet2d physics?
	- extern classloader library that supports loading of classpath classes at boot instead of manually adding minigame names?
- max players: 4, 8, more?
- resolution and aspect ratio: nexus 7, 1920x1200, 16:10, fixed portrait mode 
	- stretch on 16:9 devices
	- letterbox or stretch on 4:3 and other devices
- length/time frame of individual minigame? couple of seconds, multiple minutes?

## Android:
- handle android pausing and resuming game app because of phone call or other events (relates to network handling of unavailable clients)
- handle android hardware/software keys like background, menu key, home button
- optional: retry implementing wifi direct p2p framework as fallback

## Sound and Music:
- Title music
- sound effects like "ready, set go!", "finished!", "winner is ..." etc; public domain sound available (see kenney on opengameart)
- every sound and music file should be the same volume level
- all sound and music files in public domain, free license or usable in non-commercial products?
- how to handle muting of sound and music, only on start screen?
- music only on host device and sound effect of minigames on all devices? music also on client in singleplayer mode or with headphones plugged in?

## Screens and graphics:
- all minigames should feature similar color palettes, characteristics (e.g. not mixing cellshading, clipart graphics and 3D reflection renders, five different shades of green)
- bitmap font used in all screens and minigames, a lot of free ones available
- all graphics in public domain, free license or useable in non-commercial products?
- handle buttons on startscreen: highscore, info (?), help (?)
- lobby: support back key on desktop and android for leaving lobby if players or host can't be found
- host/server settings (design and implementation):
	- num of minigames to play, or time to play in total
	- max players?
	- host/session name; maybe multiple people host game on local network, choose one
		- name of device instead of android keyboard implementation to input name?
- player settings (design and implementation):
	- personalization of inidvidual players: icon, color, nick, ...
		- when using nicks: add/implement software keyboard on android
- transitions between minigames, previous and next screens, e.g. fade to black, ...
	- lobby to minigame
	- minigame to winner screen/popup
	- winner screen to next minigame
	- minigame to end screen/result screen
- popup/winner screen after each minigame, showing who's won and assign points, e.g. 3 stars/points for 1st place, 2 stars for 2nd place, ...
- end screen with overall results, top player/top 3 players
- minigame interface design: top bar (progress), middle part (current minigame), bottom bar (indication games played and total)
	- e.g.: top 10%, bottom 10% and rest of screen height goes to minigame
- launcher icon
- credits?

## Rendering:
- projection: fixed orthographic camera vs aspect ratio specific viewports
- texture atlas and texture packer instead of countless single file textures; improves rendering performance
	- check maximum texture size on nexus 7 (2013 version?), 4096x4096? title image too big to fit on the same texture sheet?
- further hide/unify matrix/viewport stuff from minigames in parent abstract class
	- also batching?
- automatic packing of textures at compile time, if graphics folder has changed since last invokation
- scene2d.ui and tables

## Minigames:
- game dynamics idea regarding the game name, DoubleUp: every player can activate doubleup-button once a session, could double minigame speed or half remaining time
- title of minigame or task needs to be visible to player: collect red coins, click correct button, etc.
	- design: right after transition or part of transition?
	- design: popup while actual minigame is grey in background?
- mininum of one minigame per team member (including graphics, sound effects, etc) (0/5)
	- handle isFinished, progress (in percent) methods for network communication
- minigames should be pausable, feature option to exit game, back to lobby instead of hard game reset/exit
- additional minigame ideas:
	- simple jump 'n' run, think geometry dash: touch to jump, simple obstacles
	- bullet shooter/shoot 'em up: control space ship via finger movements, shoot and avoid obstacles
	- rapid mental math, calculation game
	- find waldo with icons or symbols; scroll, pan and zoom camera with finger gestures
	- navigate ball through obstacle course via android sensors
	- luck based game, guessing game
	- ...

## Networking:
- send progress updates to server, to all players
- rework implementation around finishedMessage, shoudl support multiple winners (two players have same amount of points after last minigame)
- handle client disconnecting, reconnecting, losing connection
	- should host ignore and drop score or let player rejoin next minigame and keep score?
	- should host notify other players and pause game for all players until disconnected player returns?
- check university wifi network:
	- reliable for live demo at presentation?
	- is host discovery working or blocked via firewall?
	- can devices talk to each other or blocked via firewall?
	- stable connections even if 50 people are connected to wifi access point (think pflichtveranstaltung präsentation, etc.)?
