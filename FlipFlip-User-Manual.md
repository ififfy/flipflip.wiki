# What is FlipFlip?

FlipFlip shows a slideshow of randomly chosen images, with lots of bells and whistles.

# Getting started

Download the latest release from here: https://github.com/ififfy/flipflip/releases/latest

## Mac-specific notes

Right-click the app and pick "Open". Click through all the dumb prompts until it opens.

## Your first scene

A _scene_ is a collection of settings: which images to show, what timing to use, what effects, and more.

Click "Add Scene" on the main screen.

# Scenes

The interface for editing a scene looks like this:

![](https://github.com/ififfy/flipflip/raw/master/screenshot2.png)

## Sources

The section at the top, labeled "Sources," is a list of all the places FlipFlip will find images to show. There are two kinds of sources: local files, and URL lists.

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