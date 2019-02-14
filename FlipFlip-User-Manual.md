# What is FlipFlip?

FlipFlip shows a slideshow of randomly chosen images, with lots of bells and whistles.

# Setup
Download the latest release from here: https://github.com/ififfy/flipflip/releases/latest. No installation necessary, just run `FlipFlip`.

##### Mac-specific notes
Right-click the app and pick "Open". Click through all the dumb prompts until it opens.

# Getting Started
When you first open FlipFlip, you should see a screen like this:
![](https://github.com/ififfy/flipflip/raw/master/doc_images/flipflip_home_numbered.png)
_Note: Some of these features (3 & 7) will be disabled until they are relevant_

## 1. Adding Scenes

A **Scene** is the main component of FlipFlip. Each Scene consists of collection of slideshow settings: which images to show, what timing to use, what effects, and more.

To create your first Scene, click "+ Add Scene" (1).

### Scenes

The interface for editing a scene looks like this:

![](https://github.com/ififfy/flipflip/raw/master/doc_images/scene_details.png)

## Sources

The section at the very bottom, labeled "Sources," is a list of all the places FlipFlip will find images to show. Currently, there are two kinds of sources: local files, and URL lists.

### Local files

The simplest way to use FlipFlip is to click `Add local files` and pick a directory on your computer that contains images. FlipFlip will search the entire directory, including subfolders, each time you click `Play`.

### URL lists

If you want to load images from the web, you'll need to create a text file containing one URL per line, like this:

```
https://cdn-images-1.medium.com/max/2000/0*vnYtP9N80SQ0pOOD.png
https://cdn-images-1.medium.com/max/2000/0*P1UL5C8Lkyq7wd5P.png
https://cdn-images-1.medium.com/max/2000/0*vnYtP9N80SQ0pOOD.png
```

Then you can either save that file to your computer, or uploaded it to a text file hosting service like [Hastebin](https://hastebin.com) if you want to share it with others.

Once you've created this file, click `Import URL`. You'll see a text field where you can either paste the URL where your text file is hosted online, or browse your computer for where you saved it locally.

![](https://github.com/ififfy/flipflip/raw/master/doc_images/import_url_modal.png)

#### Bonus: Gooninator import

If you have some saved links from the beloved, retired web app Gooninator, as well as local backups of the blogs you used, you can switch over to the Gooninator tab of this dialog. Paste the Gooninator URL, and select the directory where you kept your blog backups.

![](https://github.com/ififfy/flipflip/raw/master/doc_images/gooninator_import_modal.png)

## Timing

This section determines how long each image is displayed for. You can either type a custom constant value in milliseconds, or choose one of the "variable" options that transition between fast and slow speeds over time.

## Effects

### Cross-fade

When showing a new image, fade it in slowly instead of blinking it in quickly.

### Zoom/Translate

Images can zoom in, out, or not at all. The duration of the zoom is configurable. If images appear to zoom too quickly, simply make the zoom length longer.

Images can also be translated horizontally and vertically to create custom Ken Burns effects.

### Overlay

You can overlay the images from another scene on top of the scene you're in. If you have a scene showing photos of puppies, and another scene with photos of kittens, you can show the kittens over the puppies at (for example) 50% transparency. Audio and text from overlay scenes is ignored; only images are used.

## Playback Controls

Timing and Effect options can also be changed while playing a slideshow by mousing over the sidebar on the left

![](https://github.com/ififfy/flipflip/raw/master/doc_images/player_options.png)

## Images

Instead of all images, you can choose to display only animated gifs or only still images. In addition, the "Play Full GIF animations" option will prevent the slideshow from continuing until the entire gif animation has played (Note: If your timing delay is _longer_ than the gif animation, it will loop until that delay is reached)

## Text

Text can be displayed over the image slideshow. Text comes from text files on your computer or on the web. If the text is hosted on Hastebin, you can simply use the ID, but you could also use the raw URL.

[How to create caption scripts](https://github.com/ififfy/flipflip/wiki/Caption-script-format)

## Audio

If you choose a web-compatible audio file, it will be looped while the slideshow is playing. If you pause and unpause, the file will be resumed from where you left off.

## Scene Loading

While a scene (or it's overlay) is loading, a progress indicator will display showing the current source being loaded and the progress so far. If a scene finishes loading before its overlay, you will see a separate overlay loading indicator as well. When both the scene and overlay have loaded, the slideshow will begin

![](https://github.com/ififfy/flipflip/raw/master/doc_images/scene_loading.png)

## Image Info

While a scene is playing, you can right click on an image to get its URL. In addition, there are options to copy this URL or Open it (will use your system's default app for opening that type of link). If the URL is for a local file, you are given options to view it in Explorer/Finder or delete it from the system (handy for pruning images you don't want in FlipFlip)

![](https://github.com/ififfy/flipflip/raw/master/doc_images/image_context_menu.png)