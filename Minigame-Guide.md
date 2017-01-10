This is not a step-by-step guide, more of an overview of what is required to get your own individual minigame running. For an introduction to git, Github and libgdx check these blogposts and articles:
* [Github Guide: Hello World](https://guides.github.com/activities/hello-world/)
* [GitHub Guide: Understanding the Github flow](https://guides.github.com/introduction/flow/)
* [Git, the simple guide](http://rogerdudler.github.io/git-guide/)
* [GitHub for beginners](http://readwrite.com/2013/09/30/understanding-github-a-journey-for-beginners-part-1/)
* [LibGDX wiki help](https://github.com/libgdx/libgdx/wiki)
* [LibGDX wiki, a simple game](https://github.com/libgdx/libgdx/wiki/A-simple-game)

Just remember to fetch the latest changes from the github repository before committing your own modifications via git.

## Android Studio and DoubleUp Github repo
* Get your Github credentials ready. Open an empty Android Studio project if you haven't checked-out the GitHub repo yet and go to `Menu -> VCS -> Checkout from Version Control -> GitHub` and follow the procedure.
* Next, let Grade build your project: `Menu -> Build -> Make project`, all necessary libraries should be downloaded by gradle.
* Go to the dropdown menu next to the green run button and make sure the `Desktop` configuration instead of the `android` one is selected. This will be used for testing your minigames since the screen aspect ratio is the same as the one of class' nexus device.
* Once the game runs (first launch could take longer), click the host option under the join button and join afterwards. Check out the two included sample/testing minigames.
* Report back if you encounter any kind of problem.

## How to add your minigame files and resources
There are specific locations within the project structure to which you have to add your files, folders and other resources. Otherwise the game engine will not be able to pick them up, or simply crash.
* `android -> assets` and the subfolders `fonts`, `images`, `music`, `sounds`: In there go all the application's resources that will be packaged to an *.apk for android to run. The desktop configuration will also rely on this folder structure.
* `android -> assets -> images`: Libgdx will create texture atlases/sheets out of all subfolders and the contained graphics. These sheets will only be created when running the desktop configuration or when modification changes inside the image folder were detected. This is due to the creation process taking quite some time to complete and would be unacceptable on handheld devices without further optimization/workarounds. Before exporting the final build to android, make sure that the atlas and sheet files are up-to-date, since android is not validating them. You can also force an rebuild of these sheets by deleting the `textures.atlas` file and restarting the application.
    * `minigames`: create a folder matching your minigame name in here, e.g. `PickColor` for the sample minigame `PickColor.java`.
    * `ui`: holds all image files regarding the user interface like background, buttons, etc. These elements can be reused in your game, let's say you want the startscreen's backgroud image, too.

* `core -> java -> tuc.werkstatt.doubleup -> minigames`: This is the folder containing all the available minigames (as well as an testing instance that shouldn't bother you for now). Copy and paste the `MiniGameTemplate` class inside parent directory into this very folder here. Rename your copy of that file to your game's name, matching the `images/minigames/MINIGAME_NAME` folder above, and also make sure that all occurrences of `MiniGameTemplate` within your copy match your filename, otherwise you won't be able to compile it. Your newly created class further contains comments and hints, explaining the required methods and is giving an concise overview of the class at hand. But beware that some functionality of stock libgdx is slightly changed to ease maintenance and to simplifying the creation process by hiding some details in the abstract parent class, e.g. `draw` and `update` methods instead of `render`, or not needing to provide openGL clear calls and camera touch position updates.
* `core -> java -> tuc.werkstatt.doubleup -> DoubleUp`: This is the main game class and needs to modified in order for it to pick up your minigame addition. Near the top of that file you'll find the following code: `Array<String> minigames = new Array<String>(new String[]{ "PickColor", "PumpBalloon"});` Add your your exact game name there. It needs to match your java class filename above. (We can hopefully automate this some time in the future.)

## Testing your minigame
In order to test your minigame without needing to go through the startscreen and playing other games in between, you can pass your game's name to the desktop app, so that upon start only your game will be run and relaunched once finished (default is three runs). To enable testing mode: go to `Menu -> Run -> Edit configurations ... -> Desktop (left panel) -> Configuration (right panel, tab) -> program arguments` and enter your exact game name, matching, once again, your java class's name as above. If your minigame isn't being launched, recheck some of the previous steps or contact your peers.

## Feedback
Report back, if you encounter problems. Or try to fix and clarify sections of this guide directly.