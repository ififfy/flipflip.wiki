# Getting Started
When you first open FlipFlip, you should see a screen like this:
![](https://github.com/ififfy/flipflip/raw/master/doc_images/v2.2/flipflip_home_numbered.png)
_Note: Some of these features (3 & 7) will be disabled until they are relevant_

1. [Add Scene](#1-scenes)
2. [Library](#2-library)
3. [Add Scene Generator](#3-scene-generators)
4. Scenes (Drag'n'drop to manually order)
5. Scene Generator (bold border)
6. Sort Scenes (Alphabetically ↕️, by Date Added ↕️, by Type)
7. Open Random Scene (Appears when at least 2 Scenes exist)
8. [Export/Import Library & Scenes](#8-exportimport-library-and-scenes)
9. [FlipFlip Config](#9-flipflip-config)

## 1. Scenes
A **Scene** is the main component of FlipFlip. Each Scene consists of collection of slideshow settings: which images to show, what timing to use, what effects, and more.

To create a Scene, click "+ Add Scene" (1). You will be brought to the Scene Detail page. 

![](https://github.com/ififfy/flipflip/raw/master/doc_images/v2.2/scene_details.png)
When you return to the Home page, you will see your new scene in the list of Scenes (4).

### Sources
The most important part of any Scene is its **Sources**. This is simply a list of all the places FlipFlip will find images to show. FlipFlip supports sources from (1) Local Directories, (2) A text document with a list of image URLs, or (3) one of the [currently supported remote sources](#currently-supported-remote-sources).

* Sources can be ordered Alphabetically (either their full URL or their parsed name), by Date Added, or by Type.
* Sources can also be manually ordered by drag'n'dropping them.
* To edit a source, click the <img src="https://github.com/ififfy/flipflip/raw/master/src/renderer/icons/pencil.svg" alt="Edit" width="20" height="20"> and then make your desired changes. _Note: Blank and duplicate sources will be automatically removed_
* To clear the cache for a source, click the <img src="https://github.com/ififfy/flipflip/raw/master/src/renderer/icons/clean.svg" alt="Clear cache" width="20" height="20">
* To delete a source, click the <img src="https://github.com/ififfy/flipflip/raw/master/src/renderer/icons/delete.svg" alt="Remove" width="20" height="20">
* To clear _all_ sources in a scene, click "- Remove All" and confirm.

For information about adding from the Library, see the [Library section](#importing-library-sources-in-scene) section below. For information about exporting/importing a Scene, see the [Export/Import](#8-exportimport-library-and-scenes) section below.

#### Local Directory
The simplest way to use FlipFlip is to click "+ Add local files" and pick a directory on your computer that contains images. FlipFlip will search the entire directory, including subfolders.

#### Image List
If you want to load specific images from the web, you can create a text file containing one URL per line, like this:
```
https://cdn-images-1.medium.com/max/2000/0*vnYtP9N80SQ0pOOD.png
https://cdn-images-1.medium.com/max/2000/0*P1UL5C8Lkyq7wd5P.png
https://cdn-images-1.medium.com/max/2000/0*vnYtP9N80SQ0pOOD.png
```
Then you can either save that file to your computer, or uploaded it to a text file hosting service like [Hastebin](https://hastebin.com) if you want to share it with others.

Once you've created this file, click "+ Add URL". Simply type or paste the path to your text file (remote or local).

#### Currently Supported Remote Sources

* Tumblr Blog
* Reddit Subreddits/Users
* ImageFap Gallery/Organizer
* Sex.com Gallery/User
* Imgur Album
* Twitter Profile
* DeviantArt User
* Instagram Profile

#### Configuring your own Tumblr API Keys
Due to high traffic, Tumblr throttles FlipFlip's use. A number of keys have been provided, but we recommend configuring your own for seamless use. 

1. Login to Tumblr
1. Go to https://www.tumblr.com/oauth/apps
1. Click "+ Register Application"
    * Application Name: **FlipFlip**
    * Application Website: **https://github.com/ififfy/flipflip**
    * Application Description: **FlipFlip**
    * Default callback URL: **https://github.com/ififfy/flipflip**
1. Click Register
1. Copy the "OAuth Consumer Key" into the FlipFlip Config
1. Click "Show secret key" and copy the secret into the FlipFlip Config
1. Return to FlipFlip and click "Authorize FlipFlip on Tumblr"
1. Click "Allow" when the prompt appears in your browser
1. Return to FlipFlip and you should see a confirmation!

#### Secret: Gooninator Import
If you have some saved links from the beloved, retired web app Gooninator, you can import them into FlipFlip either as Tumblr blogs (as they were before) or as local directories (to use your backups).

To access this tool, click in the "Sources" area and then press **Alt+P**. You should then see a popup appear. Paste the Gooninator URL, and select whether you'd like to import these sources as Tumblr blogs or Local directories. If you choose to import as local directories, you must also configure the directory where you kept your blog backups.

![](https://github.com/ififfy/flipflip/raw/master/doc_images/v2.2/gooninator_import_modal.png)

### Scene Effects
This section controls how the scene will play out.
* Choose either a constant value (ms) or one of the "variable" options that transition between fast and slow speeds over time.
* Choose a scene to overlay over this one (or none). Control overlay opacity.
* Choose a scene to transition to after this one (or none). Control timing of next scene (sec).

_The "Next Scene" will pre-load in the background and start after the configured time has passed. Effects, audio, text, etc. will also change as configured_

### Image Effects
This section controls the background and fade effects.
* Choose either a blurred or solid color background.
* Choose whether to cross-fade images. Control fade duration (ms).

### Zoom/Move
This section controls image movement.
* Choose zoom on/off. Control start/end scale.
* Choose move horizontally left/right (or none). Control distance (%).
* Choose move vertically up/down (or none). Control distance (%).
* Control zoom/move time (ms).

### Strobe
This section controls the strobe effect.
* Choose strobe on/off. Control color, strobe time (ms).
* Choose delay on/off. Control delay time (ms).
* Control strobe layer. If at "Behind All", control opacity.

### Images
This section controls which images are displayed and in what order.
* Choose to show all images, only gifs (animated only), or only stills.
* Choose to play the full length of any animated gif.
* Weight images by source or by image.
  * Weighting by source means each source will be used an even amount (regardless of number of pictures).
  * Weighting by image means each image will be used an even amount (regardless of source).
* Choose to randomize playback.
* Choose to show all images before looping.

### Audio
This section controls the scene's audio component.
* Choose a web-compatible audio file. It will be looped while the slideshow is playing.
  * If you pause and unpause, the file will be resumed from where you left off.

### Text
This section controls the caption program.
* Choose a text file that follows the [caption script format]((https://github.com/ififfy/flipflip/wiki/Caption-script-format)).
  * If the text is hosted on Hastebin, you can simply use the ID, but you could also use the raw URL.
* Click "Font Options" to customize caption font typeface, size, and color. 
  * Captions display in 4 types: `blink`, `caption`, `captionBig`, and 'count'.
  * You can customize the font for each of these separately.

[How to create caption scripts](https://github.com/ififfy/flipflip/wiki/Caption-script-format)

### Playing Your Scene
After you have added at least 1 source and configured your chosen effects, click the "Play" button ( <img src="https://github.com/ififfy/flipflip/raw/master/src/renderer/icons/play.svg" alt="Play" width="20" height="20"> ) to start the show!

#### Scene Loading
While a Scene (or its overlay) is loading, a progress indicator will display showing the current source being loaded and the progress so far. If a Scene finishes loading before its overlay, you will see a separate overlay loading indicator as well. When both the Scene and overlay have loaded, the slideshow will begin. To avoid lag and janky playback, it's recommended to let loading finish, but if you want to start early anyway, click "Start Now" when it appears.

![](https://github.com/ififfy/flipflip/raw/master/doc_images/v2.2/scene_loading.png)

#### Playback Controls
All scene options (except the image filter) can also be changed while playing a slideshow by hovering over the sidebar on the left.

![](https://github.com/ififfy/flipflip/raw/master/doc_images/v2.2/player_options.png)

#### Image Info
While a Scene is playing, you can right click on an image to get more information about it. The image's source and individual URL are always shown (click to copy to the clipboard). You can also choose to open the source or image directly (will use your system's default app for opening that type of link). If the URL is for a local file, you are given options to view it in Explorer/Finder or delete it from the system (handy for pruning images you don't want in FlipFlip). If it is for a remote file and you have enabled caching, a link to the caching directory is also provided.

![](https://github.com/ififfy/flipflip/raw/master/doc_images/v2.2/image_context_menu.png)

## 2. Library
The **Library** is a place for you to collect and manage all your sources. If you had previously used FlipFlip before v2.0, the Library will be automatically populated with all your Scenes' sources.
To access the Library just click "Library" (2) on the home page.

![](https://github.com/ififfy/flipflip/raw/master/doc_images/v2.2/library.png)

### Adding Sources
Sources are added to the Library and sorted just like in [a Scene](#sources). 

### Tagging Sources
The main power behind the Library (and driving force of [Scene Generators](#3-scene-generators)) is the tagging system.

The first step is to add some tags. Click the "Manage Tags" button ( <img src="https://github.com/ififfy/flipflip/raw/master/src/renderer/icons/tag.svg" alt="Manage Tags" width="20" height="20"> ) in the top right.

#### Manage Tags
From this screen, we can add, remove, and re-order our tags.

* To add a new tag click "+ Add" and then type the name of the tag
* To edit a tag, click on the tag and edit the name
* To remove tags, click "- Remove Tags" and click the tags you wish to delete. When done click "Done" or "Back"
* To manually re-order tags, simply drag'n'drop them. (This is the order which they will appear everywhere else)
* When you are done managing tags, click "Apply" or "OK" to save your changes.

![](https://github.com/ififfy/flipflip/raw/master/doc_images/v2.2/manage_tags.png)

#### Tagging a Source
To tag a source in the Library, click the name of the source. This will start a Scene with just that source. To modify the tags, hover towards the bottom of the screen and you will see your tags appear. Toggle tags on/off as desired by clicking on them. When you're done, click "Back" to return to the Library.

![](https://github.com/ififfy/flipflip/raw/master/doc_images/v2.2/tagging.png)

#### Batch Tagging
To begin batch tagging, click the "Batch Tag" button ( <img src="https://github.com/ififfy/flipflip/raw/master/src/renderer/icons/batch.svg" alt="Batch Tag" width="20" height="20"> ) in the top right. This will provide a checkbox next to each visible source. Select the sources you would like to batch tag and click "Batch Tag Selection". You will be presented with a pop-up and a number of options.

* Select tags and click "Overwrite" to force each selected scene to match those tags
* Select tags and click "- Remove" to remove those tags from each selected scene.
* Select tags and click "+ Add" to add those tags to each selected scene.

#### Search/Filter
Use the search bar to help find or filter the displayed sources. Tags appear with a number indicating how many of the displayed sources have that tag.

* Click on the search bar and select a tag, `<Offline>`, or `<Untagged>`.
  * Start typing to find a particular tag.
  * `<Offline>` shows only sources that have been determined to be offline by [Mark Offline](#mark-offline).
  * `<Untagged>` shows only sources which have no tags.
* Type any term and press "Enter" or "Search for `<>`" to search. This is not case sensitive.
* Type "-" and then any term or filter to _exclude_ those sources.

#### Mark Offline
As your Library grows, it's possible some sources will become unavailable. To aid in detecting this, click the "Mark Offline" button ( <img src="https://github.com/ififfy/flipflip/raw/master/src/renderer/icons/mark-offline.svg" alt="Mark Offline" width="20" height="20"> ) to check your sources. When this process completes, unavailable sources will be marked in red.

#### Mark Sources
Users may wish to visually highlight certain items. To do this, search/filter the displayed sources until they are the ones you wish to highlight, and then press **Alt+M**. These sources will be colored green and will remain that way after the search/filter is cleared. This may be useful for keeping track of a set of sources you are working on (for instance new sources you are tagging).

### Importing Library Sources in Scene
To import Library sources into a Scene click the "+ Add From Library" button from the scene detail page. This will bring you to a view of your Library with checkboxes next to each source. You can filter and sort this list to assist with locating sources. After you are done selecting the sources you want, click "Import Selected". Your selected sources will now appear in the scene.

## 3. Scene Generators
**Scene Generators** are a special kind of Scene that uses weighted tags and scenes to generate a randomly selected list of sources from the Library.

Once you have at least 1 Scene _or_ at least 1 source and 1 tag in the Library, you can click "+ Add Scene Generator" on the Home page to make a new Generator.

![](https://github.com/ififfy/flipflip/raw/master/doc_images/v2.2/generator.gif)

When you return to the Home page, you will see your new Generator in the list of Scenes (4), however, Generators are distinguished with a **bold** border (5).

### Weighting
Tags can be weighted in 1 of 3 ways:

#### Weight
This will be the most commonly used option. The weight value (modified with the slider) acts as a ratio for each tag in relation to other tag weights. _Weight is **not** the same as percentage_. The calculated percentage is shown next to the weight to help make results clear.

For example, if 3 tags each have weight 1, the ratio would be `1:1:1` or ~33% each. This would be _the same_ as if they were all weighted as 50 (i.e. `50:50:50` == `1:1:1`).

#### Require
This weight means that all sources _must have_ this tag.

#### Exclude
This weight means that all sources _must **not** have_ this tag.

#### Scenes
Scenes can _only_ be weighted (not required/excluded). Other required/excluded tags have no effect on sources from scenes.

### Generate Scene
Once you have weighted each tag/scene to your preference, click "Generate Scene". This will use the tag & scene weights you set up to generate a random selection of sources for your Scene. The default max number of sources is 200, but you can lower or raise this to meet your needs.

Any changes to Timing/Effects/etc. here will be persisted between generated Scenes (using this Generator). The only thing that gets overridden when you click "Generate Scene" is the list of sources. If you are particularly fond of a generated Scene, you can click "Save as New Scene" to save these sources as their own stand-alone Scene.

Once you have generated a Scene, you can click the "Previous Scene" button on the tag weights screen to go back to the last Scene generated (and not generate new sources).

## 8. Export/Import Library and Scenes
FlipFlip makes it easy to share your Library or Scenes with others!

### Export
Users may wish to export their Library to share with others. To do this, click the "Export" button ( <img src="https://github.com/ififfy/flipflip/raw/master/src/renderer/icons/export.svg" alt="Export" width="20" height="20"> ) in the top Left of the Library. Simply save the json file and share it as you'd like, or keep it as a backup. This file is just a long line of text which holds the data about your Scene's configuration. You can also just post this text online for someone to import with (you don't have to share the file directly).

To export a Scene, click the Scene you want to export and click the "Export Scene" button ( <img src="https://github.com/ififfy/flipflip/raw/master/src/renderer/icons/export.svg" alt="Export" width="20" height="20"> ) in the top left. Save the file and share just like the Library.

NOTE: _Due to the nature of FlipFlip scenes, we don't recommend you try and export/import Scenes with local directories. This will technically work, but the exporter/importer would have to have the same file paths (or will have to modify them manually). In addition, any exported Generators will be imported as regular Scenes._

### Import
To Import a Library, click the "Import" button ( <img src="https://github.com/ififfy/flipflip/raw/master/src/renderer/icons/import.svg" alt="Import" width="20" height="20"> ) and select the library .json file you'd like to import. Sources you already have will not be duplicated. However, if the imported Library has tags for that source and you do not, the tags will be imported. The tags for any new items will be created and added.

To import as Scene, click the Import arrow (8) on the Home page. You will be prompted to select a file to import from. If you have a `.json` export file, simply select it and your Scene will import. If you got a line of text from someone, paste it into a file and save it. Then pick that file during the import.

## 9. FlipFlip Config
FlipFlip allows you to configure default Scene effects and more! To access the Config page, click the little gear icon (9) on the Home page.

When you are done making changes to the Config, click "Apply" or "OK". Settings will only be saved if they are valid.

![](https://github.com/ififfy/flipflip/raw/master/doc_images/v2.2/config.png)

### Scene Defaults
Configure default settings for each Scene just like you would in the Scene itself. These preferences will be applied whenever you create a new Scene (or Generator).

### Player Settings
These scenes control various player options. Min Image/Video Size is the minimum number of pixels each dimension of an image/video must be (default: 200 - image must be larger than 200x200). Max in Memory is the maximum number of images to queue up for rendering. Max in History is the maximum number of images to keep in history (navigating backwards and forwards). Both of these lists are cleared when the slideshow is stopped. Be cautious increasing the Max Loading at Once as this will degrade performance. Likewise, lowering this number may improve performance.

### Caching
These settings control the caching abilities of FlipFlip. By default, FlipFlip caches 500MB of images in the `appData` directory. However, you can customize the caching dir and max size by changing values here. Turning caching off will prevent FlipFlip from reading from or writing to the cache.

### API Keys
These settings control how remote sources are used.

#### Tumblr
By default, Tumblr API keys are provided. However, if you are experiencing 429 responses from Tumblr, you may replace these with your own API keys to improve performance.

In order to import your Tumblr Following, you must first activate FlipFlip with your account. You should only ever have to do this once.

Tumblr has no Read-Only mode, so read AND write access are requested. FlipFlip does not store any user information or make any changes to your account.

* Click "Activate FlipFlip with Tumblr"
* Click "OK" on the confirmation dialog
* You will be directed to Tumblr.com in your browser
* Click "Allow" to give FlipFlip read permission
* Go back to FlipFlip
* You should see a Success! message

#### Reddit
In order to use Reddit Subreddits/Users as sources or import your Subscriptions, you must first activate FlipFlip with your account. You should only ever have to do this once.

FlipFlip does not store any user information or make any changes to your account.

* Click "Activate FlipFlip with Reddit"
* Click "OK" on the confirmation dialog
* You will be directed to Reddit.com in your browser
* Click "Allow" to give FlipFlip read permission
* Go back to FlipFlip
* You should see a Success! message

#### Twitter
In order to use Twitter Profiles as sources or import your Following, you must first activate FlipFlip with your account. You should only ever have to do this once.

FlipFlip does not store any user information or make any changes to your account.

* Click "Activate FlipFlip with Twitter"
* Click "OK" on the confirmation dialog
* You will be directed to Twitter.com in your browser
* Click "Allow" to give FlipFlip permission
* Go back to FlipFlip
* You should see a Success! message

#### Instagram
In order to use Instagram Profiles as sources, you'll need to provide your username and password. FlipFlip does not store any user information or make changes to your account. Your login information is stored locally on your computer and is never shared with anyone or sent to any server (besides Instagram, obviously).

### Backup
Backup your FlipFlip data or restore from a previous backup.

#### Backup Data
This creates a backup with all your current FlipFlip data (config, library, scenes, etc.)

#### Restore Backup
A dialog will appear with a list the your FlipFlip backups (by date/time). Select the backup you wish to restore and click "Confirm"

#### Clear Backups
Backups might build up over time. Click "Clear Backups" to delete all but the most recent backup.