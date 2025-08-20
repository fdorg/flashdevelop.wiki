### Do I need Adobe Flash to use FlashDevelop (FD)?## # Do I need Adobe Flash to use FlashDevelop (FD)?
No, FlashDevelop (FD) is completely self contained; letting you make Flash .SWF files (and other target file formats) complete from itself.  It can, optionally, be used to call Adobe's Flash IDE for compilation.

### How do I use graphical assets created in Adobe Flash? 
You can also use Adobe Flash to create graphics or UI skins, for your AS3 FD projects. Such graphics can be pulled in by:
#Compiling an SWF or SWC (File > Publish Settings > SWF > Export SWC)
#Dynamically loading such assets using the [http://help.adobe.com/en_US/FlashPlatform/reference/actionscript/3/flash/display/Loader.html Loader] or [http://help.adobe.com/en_US/FlashPlatform/reference/actionscript/3/flash/net/URLLoader.html URLLoader] AS3 classes
#Statically including the SWC into your project (right-click the SWC in your FD Project pane, choose "Add to Library")
#Statically including individual MovieClips using the <code>[Embed]</code> directive.

### What operating system(s) does FD run on? 

All Windows based OSs since Windows XP should be able to run FlashDevelop.  This includes Windows XP, Windows Vista, Windows 7 and 8.<br>
It is currently possible to run FlashDevelop under Linux or OSX via virtualization software such as [http://www.parallels.com Parallels], [http://www.vmware.com VMWare] or [http://www.virtualbox.org/ VirtualBox] (free).<br>
Other operating systems (such as Linux, and OSX) are not officially supported, but there are multiple community efforts to add native support. (See forum discussions on: [http://www.flashdevelop.org/community/viewtopic.php?f=9&t=3782&start=0 OSX], [http://www.flashdevelop.org/community/viewtopic.php?f=9&t=3756&start=0 Linux])

###  Does FD run in 64-bit systems? 

Yes, but requires Java 1.6+ 32-bits to be installed.
# You need to install [http://filehippo.com/download_jre_32/3868/ Java JRE 1.6 32-bit]
# Add the following environment variable : <br><code>JAVA_HOME = C:/Program Files (x86)/Java/jre6/</code>
# Add the following into your PATH variable : <br><code>C:/Program Files (x86)/Java/jre6/bin/;</code>
# Restart your PC for the environment variables to get updated

###  Why does FD generate SWFs of a larger size than Adobe Flash Professional? 

Be sure you are compiling for release mode.  Debug mode adds code.  (Original [http://www.flashdevelop.org/community/viewtopic.php?f=9&t=4316 forum post])


###  How can external SWC files be used with FlashDevelop? 

# Put SWCs in the project, for instance under a \lib directory
# In the Project panel, right-click the SWC file > "Add to Library"
# The SWC's default linking mode is usually fine, but you can change it in the Project panel, right-click the SWC file > "Options"

Known issues:
* When a SWC is output in the same directory as a FLA, this is an Adobe bug which creates potential instabilities. (Original [http://www.flashdevelop.org/community/viewtopic.php?f=9&t=4135&p=19091 forum post]).
* If the SWC is located outside the project you'll have to add it manually in ''Project Properties > Compiler Options > SWC Libraries'' (or ''External Libraries'' or ''Included Libraries'', depending on the linking mode you need). Fill in either an absolute path, or a path relative to your project root.


###  How to trace/debug in AS3

See, how to configure & troubleshoot tracing/debugging: [[AS3:Debugging]]

###  How can the Adobe controls from fl.controls.* be used in FlashDevelop?

An official copy of Flash is needed.  Export all controls you want to use into a SWC and reference the SWC. (Original [http://www.flashdevelop.org/community/viewtopic.php?f=13&t=4344 forum post])<br>
Step-by-step:
# Create an FLA in Flash
# Drag all the components you need onto the stage
# Go to the SWF publish settings and make sure that "Publish SWC" is checked
# Publish
# Make sure the SWC is inside the folder for your FlashDevelop project
# In FlashDevelop right-click the SWC and select "Add As Library"
# Create new components using the <code>button = new fl.controls.Button()</code> syntax, and don't forget to <code>addChild()</code>

###  Is it possible to modify default key bindings?

Key bindings can be modified by Tools-> Keyboard Shortcuts... or manually editing MainMenu.xml. This is found in the FD install settings directory.<br> (e.g., On Vista this is C:\Program Files (x86)\FlashDevelop\Settings\MainMenu.xml)

###  How can the editor's font or colors be changed? 

To change the contents (your code): From the menu: ''Tools > Syntax Coloring''<br>
Settings are written to the file in the user's FD directory<br>
<code>.../FlashDevelop/Settings/AS3.xml</code><br>
<code>.../FlashDevelop/Settings/AS2.xml</code><br>
<code>etc...</code>
<br>
To change FlashDeveloper's UI itself, go to the menu "Tools > Program Settings > Main: FlashDevelop > Display > UI Console Font and UI Default Font"

###  How can a global directory be used with SWC and/or AS files? 

FlashDevelop supports a global directory for .SWC and .AS files; meaning any project created will look to the directory for matching classes/functions. (Original [http://flashdevelop.org/community/viewtopic.php?f=9&t=7788 forum post])<br>
Step-by-step:
# From menu: "Tools" > "Global Classpaths"
# Add the path(s) you want accessible to every project opened up with FD
# To always show the paths, change: "Tools" > "Program Settings" > "ProjectManager" > "Show Global Classpaths"

###  How can pre-build or post-build commands be added to a project?

There are options to add Pre-Build and Post-Build command lines through the menus: "Project" > "Properties..." > "Build" tab
If you wish to execute DOS commands reference cmd.exe<br> 
Example, copying a file to the directory the project's SWF is being created in:<br>
<code>c:\windows\system32\cmd.exe /C copy "C:\source\projects\foo\bar.xml" "$(OutputDir)\bar.xml"</code><br>
See [http://www.flashdevelop.org/community/viewtopic.php?f=13&t=2319 forum thread] for a discussion on this.

###  After moving a project why am I getting errors? 

You may need to give local "trust" access to the parent folder of the project.<br>
See [http://www.flashdevelop.org/community/viewtopic.php?f=9&t=8177 forum thread] for more.

###  How do I change auto-generated code? 

You can change the "snippets" that are generated by modifying the files they are read from:
# From Menu: "Tools" > "User Config Files..."
# Then from the explorer folder that opens go to: "\Snippets\as3\generators\"
If you want to modify a snippet for a language other than ActionScript 3, go to the appropriate folder.  (e.g., for Haxe go to \Snippets\Haxe\generators\ )

###  When I try to debug I receive a "Unable to load DLL 'jvm.dll'" or "BadImageFormatException" error==

This is due to how Java registers its dependencies and how FlashDevelop resolves the path to Java. 

See our Java page for more info: http://www.flashdevelop.org/wikidocs/index.php?title=Java


###  How do I fix a crash that occurs when I load a specific project? 

There might be bad data in the file cache.  In which case you can go to the user files area from the FD menu: "Tools" > "User Config Files..." and then delete the files found in "Data/ASCompletion/FileCache".  For more see the [http://flashdevelop.org/community/viewtopic.php?f=6&t=11520 forum thread]


###  What needs to be done to use an .ANE (Adobe Native Extension) with FD? 
Look up the real extensionId by unpacking the ANE; reading META-INF/ANE/extension.xml. Leave the extension in a folder unzipped for the run.bat to execute on it.  A [http://fermmm.wordpress.com/2014/01/04/working-tutorial-to-install-air-native-extensions-in-flash-develop-4-windows-desktop-project/ tutorial on setting up .ANEs] was written by [http://flashdevelop.org/community/memberlist.php?mode=viewprofile&u=8500 fermmm].
Also there is a conversation on this at [http://flashdevelop.org/community/viewtopic.php?f=9&t=9049 this forum thread].

###  Why do I get a "Could not generate timestamp" error when creating an AIR app?

This is a known issue. Change packager.bat so this:
<br><code>call adt -package %OPTIONS% %SIGNING_OPTIONS% %OUTPUT% %APP_XML% %FILE_OR_DIR%</code><br>
becomes this:
<br><code>call adt -package -tsa none %OPTIONS% %SIGNING_OPTIONS% %OUTPUT% %APP_XML% %FILE_OR_DIR%</code><br>
Details on the [http://www.flashdevelop.org/community/viewtopic.php?f=13&t=9332 forum thread].


###  Why do I receive an error creating a certificate for AIR mobile app or am unable to connect the debugger?

(Original [http://www.flashdevelop.org/community/viewtopic.php?f=13&t=8821 post 1], [http://www.flashdevelop.org/community/viewtopic.php?f=13&t=8744 post 2] )<br>
Many of these errors are due to the latest Java 1.7 release or Java 64bits runtimes. Java 1.7 or 64bits is not compatible with the latest Flex SDK. To fix, uninstall it and install Java 1.6 32bits instead.<br>
If you have the correct version of Java installed but FlashDevelop isn't able to run Java, make sure the path to Java's /bin directory is in your PATH: http://java.com/en/download/help/path.xml


###  How do I use versions of AIR the FD doesn't automatically list yet? 

Use APPMan to download the latest, set the appropriate configurations to use the new SDK, and be sure to have the correct swf-version # in the compiler options.  See [http://francescomaisto.wordpress.com/blog/tutorial-how-to-change-air-sdk-in-flashdevelop/ this tutorial] for details.

You can also directly download the [http://www.adobe.com/devnet/air/air-sdk-download.html AIR SDK] from Adobe, and add the path under the "InstalledSDKs" option in FD Settings.

###  How do I compile SWFs with the latest ASC2 compiler?

If you are using AIR SDK 15 or higher then you already are using ASC2 compiler. You can check your version in FlashDevelop settings > AS3 > InstalledSDKs.

If not, then download and install the latest FlashDevelop, it comes with an installer that downloads ASC2 + AIR SDK from Adobe's site automatically.

If you wish to use your existing FD installation, then simply download the latest [http://www.adobe.com/devnet/air/air-sdk-download.html AIR SDK], which contains ASC2 by default. You no longer need to merge Flex SDK + AIR SDK if you are only using Flash Player/AIR. You only need Flex SDK if you are using the Flex UI components. You will need to instruct FD to use your newly downloaded SDK, by going to the InstalledSDKs section (see note above) and adding your new SDK. If you remove the older SDKs, then FD will use only the new SDK for all projects.

== How do I build video games with FD? ==

There are hundreds of online tutorials such as [http://gamedevelopment.tutsplus.com/articles/how-to-learn-flash-and-as3-for-game-development--gamedev-636 this one], that teach you how to use various frameworks (Starling, Flixel, Away3D, Flare3D) to build 2D, isometric, platform, or even 3D games. Adobe has a [http://www.adobe.com/devnet/games/gaming.html game development site] as well as [http://www.adobe.com/devnet/flashplayer/stage3d.html devnet content] for 3D game dev.

You can typically use AS3 (ActionScript3) or Haxe to build Flash-based games, and such games will run fine on PCs, in web browsers, and even on mobile devices. Games written in Haxe compile faster and run faster.