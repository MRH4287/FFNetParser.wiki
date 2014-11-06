The Filters are the main feature of this extension. 

With those filters, you can change the look and feel of the **Story-List**, it basically helps you organize this page so you can easily find what you want.
By **Story-List**, I mean the list of stories that it appears after you've selected the specific category you want to read. I will be also calling **Listed-Story** to each story that appears listed.

## What is a Filter?

As I was saying, a filter is a customizable element that allows you, for example: to manipulate how **Listed-Stories** are shown and organize the Story-List.
Bellow there is a more complete list of what a filter can do.

## How to create a new Filter?

After installing the extension, you will see that three new options are now available at the top gray menu. These three new options would be **Rerun Filter**, **Menu** and **Filter Collection**

To create a Filter go to **Menu** and then find the **Add new Filter** Button. Once you click on it the new Filter is created and you can customize it right there.

## How does a Filter work?

When creating a filter, one of the setting that you have to fill is **Keywords**. Why? Because it's the base, the foundation, of your filter. You give the Filter certain keywords to search and then customize what happens with the stories that match that keywords that you selected.

## What can a Filter do?

A filter can do the following:

* Hide specific Stories: If you want to hide all the stories that contain certain key words you have to create a filter with those keywords and uncheck the option **Display Found entires**. That Way, all the stories that match those keywords will be hidden.

* Change the Background-Color: This configuration option is very important. It colors the entire rescangle of the **Listed-Story** including the summary and all, thus helping you spot very quickly the stories that have matched your filter.

* Change the Color of the Info-Text: This is setting is to change the color of the text that goes below the summary of the story in the **Story-List** section. It is useful when due to the Background color of the Filter you chose, this text becomes hard to read. This way you can make it more legible by changing its color.

* Add an Image to the Element: It lets you add an image to all those stories that matched the filter keyword.

* Add a Tag to the Element: It lets you add an tag to all those stories that matched the filter keyword.

## Every configuration step explained

* **Name**: Here is where you name your Filter, remember that is with this name that you are going to identifiy and distinguish this filter from others on the Story-List so what you want is a short name so It does not take much screen space but that it also reminds you of what that filter is for.

* **Display found entries**: If it's enabled, it'll show all the stories found on the Story-List. However, if dissabled, it will completely hide those stories. So if you want to hide all the stories that contain a particular word you should create a filter with that keyword and leave this option unchecked.

* **Keyword**: Here is where you enter the Keyword or Keywords, even phrases that you want to be searched. To separate the words or phrases that you want to be searched you just separate them with a comma. Normal spaces are used to separate the words in the phrase you want to be searched.
*For advanced Users:* [[FilterRegExp]] 

* **Ignore when**: If the keyword that you want to be searched has other common uses followed by other words and that's not what you are looking for. You can add exeptions here. This way if a Keyword is found but it matches what you entered in this secction then it will be ignored.

* **Priority**: This options allows you to set the priority of a certain Filter. Please check the Chapter [[Priorities]] for more information.

* **Color**:  The color option allows you to change the Background color of the found element. To easily modify the color, you can click on the Input-Field.

* **Mouse Over Color**: This option allows you to change the color of the element, after you put your Cursor on it.

* **Info Text Color**: A common problem can be, that the Info-Text on the bottom of the element isn't readable anymore. This option allows you to change the color of that Text.

* **Highlight Color**: *Not Implemented yet*

* **Background Image**: If you want to add an Image to every found element, you can do that. This option adds an Background Image to every found entry. You have to insert a valid URL to your Image that can be accessed by your browser. This can either be a Web-URL or a local URL.
If you want to know what the local URL of an Image is, Drag & Drop a image from your computer on the Browser. 
(Example: `file:///E:/images/2.gif` )

* **Search in Stories**: This option allows you to search within the Story. With this option enabled, my script is going to request a certain ammount of chapters of each story. If one or more Keywords are found, the story is matching the Filter.

* **Mark Chapter**: This Options adds a Note on the Headline of the Story. This note contains the name of the Filter and the Chapter in which the Filter was triggered.
(Example: `[Cool Stories-2]` - The Filter `Cool Stories` found a match in Chapter `2`)
If you put your cursor over those elements, you will get the sentence which triggered this filter.

* **List Story**: Every Filter with this option enabled creates a List on top of every page. This List contains the name of the Filter and every matched Story / Chapter.

* **Keep Searching**: This Option only matters if the `Search in Stories` Option is activated. With this deactivated, the script will stop searching for new matches after one match was found. If this option is activated, the script will keep searching.

* **Mention in Headline**: For every Filter with this option activated, there will be an entry in the Summary top of every page

* **Info Image**: This option allows you to add a little icon to the Headline of a story. This field is simmilar to the `Background Image` field. It also needs a valid URL. You can use the icons on the button to set this image.
But you can also use your own images!

* **Note**: *Not Implemented yet*


# Where do i get Filters?

The easiest way to get Filter-Settings is here: http://filter.mrh-development.de/

It's a page i created for the sharing of Filter.

Feel free to add your own to the List!