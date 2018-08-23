# The Curious Reader Content Creation Guide (CR:CCG)

<img src="https://github.com/curiouslearning/Media/blob/master/Curious%20Reader/sam_waves.gif" height="160" width="300"/>

## Getting Started

In creating your own Curious Reader book, it's dangerous to go alone, so we've put together a guide to walk you through the creation basics. Along the way, we'll be providing demo book content with which to play around to better understand the process.

Please note that this guide is a work in progress and all feedback is very much welcome! Don't hesitate in reaching out to us in the [Google Group](https://groups.google.com/forum/#!forum/curious-reader-qa). 

For helpful guidelines in authoring an effective script for your book, you can reference our handy Book Authoring Guide (TO DO).

### Prerequisites

What you'll need on your journey:

- Unity.
- An IDE of your choosing.
- A cloned or forked version of the [Curious Reader repo](https://github.com/curiouslearning/TinkrTeam) (includes demo books).
- An authored manuscript of your story.
- Graphics as layered .png files.
- Audio as either .wav or .mp3 files (Note: It is recommended to have BOTH full page narrative recordings as well as individually enunciated words).
- (optional) Animations as sequences of .png files.
- (optional) [Gentle](https://lowerquality.com/gentle/) for easily generating timestamps to use for forced-alignment of audio (i.e. matching text highlights to spoken word).

### Setting Up The Environment

1. Start by cloning or forking the main [Curious Reader repo](https://github.com/curiouslearning/TinkrTeam) locally.
2. Open Unity and choose to open the CuriousReader folder. When the project loads, go to Assets -> Build AssetBundles from the menubar.
3. After the Asset Bundle is built, open the "shelf" scene within the Assets folder and play the scene. You should be able to select any of the levels 0 through 5 of the demo books. 

Take some time to play around in the books to get a feel for how they work and for the types of interactive features that are available to use!

## Building A Book

For the next part of the guide, you will want to follow along with our demo collection of books, called "A Cat Tale", located in CuriousReader -> Assets -> Books -> Decodable -> CatTale or [follow along on the web here](https://github.com/curiouslearning/TinkrTeam/tree/master/TinkrShelf/Assets/Books/Decodable/CatTale).

### Basic Structure

Next, let's go into the basic structure of a book. 

As you may have seen playing around with "A Cat Tale", there are 6 unique levels of the story, all of which utilize the same pool of assets but vary the presentation. This variability taking the form of the complexity of what text is written based on the proficiency of the reader-- which in turn also affects the spoken audio and what graphics may or may not be shown on a page.

Taking a look at the root level of the "CatTale" folder, one will notice that the content is split into two main parts:

1. Common elements that are openly shared between levels (e.g. the "Common" folder).
2. Level-specific content (e.g. the "catstorylevelX" folders).

#### Common Shared Elements

Our common shared elements in "A Cat Tale" consist of a mix of assets including:

- Layered .png files for graphics.
- Sequences of .png files for animations.
- All enunciated single word audio.
- Curious Reader UI setup items (including content navigation overlay and background color configuration).

The way we have chosen to package all of the graphical, audio, and JSON format for ease of delivery and import into Unity is through Unity's AssetBundle. We will go into more detail about AssetBundles later. 

#### Level-Specific Elements

Whereas our level-specific elements consist of:

- A detailed JSON file describing the structure, layout, and contents of the book. Think of this as the basic blueprint of your book. 
- Scene specific scripts (for pages of your book that may be too complex to be solely described by your book's JSON file for basic layout and interactivity).
- The font of the level. // TO DO: this should be thrown into "Common" instead-- oops!

#### Content Layout (Understanding the JSON file)

Let's start by taking a deeper dive into how a level's JSON file acts as a basic blueprint for the layout of the story and also helps to define basic interactivity and associations between pieces of content.

We'll start off with the easiest to understand JSON file which is [CatStoryLevel1.json](https://github.com/curiouslearning/TinkrTeam/blob/master/TinkrShelf/Assets/Books/Decodable/CatTale/catstorylevel1/Resources/CatStoryLevel1.json).

At its core, a book's JSON file is divided into two main parts:

- General book information fields.
- Pages.


First let's take a look at the fields starting off our JSON file before getting into the pages themselves which are the basic buildings blocks of our book content.

```
{
	"id":2, // this is a basic integer identifier of what the book is-- in the future, this should really be a string
	"language": "english", // setting meta information about what language the book is in
	"textStartPositionX": -70.0, // setting the horizontal distance of where all text will start
	"textStartPositionY": 132.0, // setting the vertical distance of where all text will start
	"textFontSize":60, // setting the size of our font

	/* the next block of items are not implemented in the Player to date */
	"fontFamily": "helvetica", // setting our font
	"backgroundColor": "blue", // setting our background color of the book
	"arrowColor": "red", // setting the color of our navigation arrows
	"storyImageFile": null, // not sure this is needed anymore
	
	... // our page definitions are next

}

```

Then we get into our "pages" which are further subdivided into:

- Meta information about the page.
- Audio definitions.
- Graphic or animation definitions.
- Text definitions.
- Association, or trigger, definitions.

Let's dive into an example page...

```
{ 

	... // our general information fields we just went over

		/* We're going to start defining all of our pages of the book */
		"pages": 
		[

		{
			"pageNumber": 0, // the page number
			"script":"GSManager", // whether the script to use in rendering our scene is our regular generic GSManager or if a scene specific script needs to be loaded instead
			
			/* This next section defines non-narrative audio, such as background music or sound effects */
			"audio": {
				"audioName": "audio-name", // defined as the name of the audio file as a string
				"isAnim": true, // this is to link the piece of music or sound effect to a page animation that plays automatically on page start
				"objectId": 1 // this is the gameObject ID that links to a particular piece of audio, such as tapping a graphic to hear a sound effect (do not use this section to link narrative audio to graphics-- that comes later)
			},

			/* This next section defines our graphics and animations */
            "gameObjects":
            [
				{
					"id": 0, // an ID of our gameObject
					"posX": 35, // the horizontal positioning of the graphic
					"posY": -65, // the vertical positioning of the graphic
					"scaleX": 40, // the X scale of the graphic
					"scaleY": 40, // the Y scale of the graphic
					"imageName": "A01-1", // the name of the graphic to display as placed in the "Common" assets folder
					"orderInLayer": 1, // our Z-positioning information for foreground/background layering. The higher the number, the closer to the foreground the graphic will be.
					"label": "cat", // a string label to identify the graphic
					"destroyOnCollision": "NIL", // this field is used to tell which object, using the object’s “label”, should be destroyed on collision with the gameObject we are defining now. An example of this in use is on page 7 when the cat walks over to the plate of ham and starts to eat the ham
					"draggable": false, // whether the graphic can be dragged around the screen

					/* If our graphic is actually an animation, let's define that in this section. */
                    "anim": 
                    [
						{
							"id": 0, // an ID of our animation
							"animName": "A01", // the name of the animation file as a string
							"startX": 35, // our starting horizontal position
						    "startY": -65, // our starting vertical position
						    "startIndex": 0, // our starting animation frame
						    "endIndex": 3, // our ending animation frame-- in this example we have a 4 frame animation
                            "onTouch":true, // whether to play the animation when the graphic is touched
                            "onStart":false, // whether to play the animation automatically when the page is loaded
							"secPerFrame":[0,0.2,0.2,0], // an array holding the amount of delay time (in seconds) that an animation frame will hold before moving onto the next animation frame
							"sequences":
							[
								{ "startFrame":0, // our starting frame
									"endFrame":3, // our ending frame
									"noOfLoops":1, // how many times does the animation play
									"movable": // if the animation moves around the screen in a specified way we can define how it does that here
									{
										"speed":0 // the speed at which the animation will move
									}
									
								}

							]
						}
				    ]
				}
			],
			
			/* Next we can define the text on our entire page as broken up into “stanzas” or lines of text */	
			"texts":
			[
				{
					"id": 0, // an ID of the text on the page (later known as stnzaID-- TO DO: we need to standardize this as this is confusing right now)
					"text": "cat" // what the text of the page is (in this example we only have one word but can be a full sentence like “The cat in the hat”)
				}
			],

			/* In this next portion we are going to be defining our narration audio file for the page and splitting the text into individual words with timestamps to allow for forced-alignment of text highlighting and narration */
			"audioFile": "Cat.mp3", // the name of the audio file for the ENTIRE page narration
			"timestamps": // our timestamps section provides information of when a word should highlight during auto-narration so that it is force-aligned with the spoken word
			[
				{
					"start": 50, // time in milliseconds that the word begins in the full page narration audio file
					"wordIdx": 0, // a numerical ID starting at 0 of the first word on our page, auto-increment this for each additional word on the page
					"audio":"Cat.mp3", // the enunciated word audio file that plays when a reader taps on the word on the page
					"end": 801, // time in milliseconds that the word ends in the full page narration audio file
					"starWord": "Yes" // a special designation that an animation should be triggered when this word is highlighted and spoken during auto-narration
				}
				
			],

			/* Finally, let's setup our "triggers" which are associations or links between graphics or animations and words (in this example below it is the animation of the cat and the word "cat"). */
			"triggers": 
			[
				{
					"stnzaId": 0, // the same as the “id” of the line of text as defined in the “texts” section above
					"textId": 0, // the ID of which word to associate with a graphic or animation. The ID of the word was defined above in the "timestamps" section. TO DO: make this field name less confusing and more indicative of being associated with a word.
					"timestamp": null, // was this for getting something to trigger after a set period of time??? Would this be in milliseconds if it had something filled? I'm not sure what else this could be.
					"animId":0, // the ID of the animation to play based on the animations defined above in the "anim" section.
					"sceneObjectId": 0, // what gameObject or graphic to associate with the word as defined in the "gameObjects" section.

					/* When creating the link or association, we have 3 different types of how a linking can be defined between objects. 1 & 2 are uni-directional linking whereas 3 indicates bi-directional linking. 1 = when touching a word, a graphic or animation will play. 2 = when touching a graphic, a word will highlight. 3 = when touching a graphic, a word will highlight and on touching that same word, the same graphic will play. */
					"typeOfLinking": 3 
				}
			]
		},

	... // more pages!

	]
}
```

It is recommended to play around first by editing existing pages to get a feel for how everything works. When testing the book, make sure to compile the asset bundle by going to Assets -> Build AssetBundles first for your changes to show up. 

If you are adding new assets, such as graphics, audio, or a new JSON file while playing around with the demo books-- make sure to read the next section in how to add your assets to an AssetBundle.

#### Adding New Content Assets To An AssetBundle

When adding a new JSON file or graphical or audio content, you will need to make sure each piece of content is linked to a Unity AssetBundle. In this case, we have an AssetBundle already created named "catstory".

To add new content to the "catstory" AssetBundle, simply browse to the new content in the Unity project browser and switch to the Inspector tab. There will be a dropdown menu for you to select that this asset belongs to the "catstory" AssetBundle.

If you are creating an entirely new story and would like to add assets, this same Inspector section dropdown will allow you to create a new AssetBundle and start assigning assets to the new AssetBundle you create.

## Adding Your New Book To The Shelf

Finally let's finish up with our final task of being able to add a new book to the Shelf. 

First, we need to make a quick change to the code that prevents our server JSON file from overwriting your local changes by commenting out a section of code.

Open up the ShelfManager.cs code located in the Assets -> Scripts folder.

You will want to navigate to the function: `private void LoadShelfData()`

Inside this function is a call to overwrite the local manifest. Find the following else statement below and comment it out as follows:

```
else
 {
     /* 
     //use server manifest
     Debug.Log("using server json");
     dataAsJson = responseJson;

     // overwrite local manifest with server manifest
     string path = Application.dataPath + "/Resources/Manifests/manifest.json";
     System.IO.File.WriteAllText(path, dataAsJson);

     //Debug.Log("Write complete  " + dataAsJson);
     */
 }
```

TO DO: Make a development branch that has this done for the developers in the future.

With that taken care of, the Shelf population is controlled by a local JSON manifest file which is located in Resources -> Manifests -> manifest.json.

Let's open that up and let's step through what it all means:

```
{
    "manifestName": "cats_tale", // first we are starting by naming the manifest-- this is purely descriptive
    "books":[
    {
        "bookId": 1, // next we are giving a book ID-- this is only used on the Shelf

        /* Next we get into some book meta data */
        "title": "Cat's Tale (level 1)", // the title of the book
        "author": "Tinsley Galyean", // the author's name
        "language": "English (U.S.)", // the language the book is written in
        "readingLevel": 1, // what's the reading level of the book
        "tags" : [ // a collection of meta tags that we would want to associate with the book
                "cat", 
                "A words",
                "Sam"
        ],
        "fileName": "CatStoryLevel1", // this is the name of the JSON file that powers the book
        "pathToThumbnail": "Thumbnail/cat", // this is an image thumbnail that appears both on the cover of the book in the Shelf as well as the image that appears in a larger form when that book is centered while browsing the Shelf
        "version": 1 // a version code for the book
    },

    ... // more book definitions!

}

```


## Running the Project

At this point, once you have made all your changes to the book content and added the appropriate assets to an AssetBundle, make sure you have built your AssetBundle by going to Assets -> Build AssetBundles.

Next navigate to the "shelf" scene at the "Assets" folder of the project and press the Unity play button to boot up the Shelf with your new book in it!

If all went well, you should be able to read your new story!


## Getting Help/Giving Feedback

If you run into any issues or see things you would like changed, in this documentation or the Player itself, [don't hesitate to reach out in our Google Group](https://groups.google.com/forum/#!forum/curious-reader-qa). 

Thank you again for giving the Curious Reader a try and we look forward to hearing your feedback!


## Documentation TO DO
1. Section on using scene specific scripts to extend the capabilities of a story
2. Section on further modifying the Shelf