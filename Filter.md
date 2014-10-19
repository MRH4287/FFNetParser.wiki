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

//## How does it work?

This System uses Filter settings based on RegularExpression.

Because of that, every text can be matched within the Story Element.

This includes:

* Description
* Title
* Username
* Information (like Characters, etc.)

There is also an option to search within the story itself. You can define how many chapters the Script is going to parse.

If the selected filter finds a match within the story itself, then the element is marked the same way.

These Regular expressions are using three Groups.

The first and last group is used for the marking the keywords in the description text of the main page.

It is not needed to have those, but it's good to have.

General a Filter looks this way:

`([^a-z]|^)(Your Filter Settings)([^a-z]|$)`

For example, you are looking for the word "School" then you have two options:

Write the Filter this way: School 
The problem with that is, that this filter will also match the Word "Highschool"
Write the Filter this way: `([^a-z]|^)(School)([^a-z]|$) `
This Filter will only match the Word "School" and displays the found match correctly
If you want to match the word "Highschool" too, you can do the following:

`([^a-z]|^)((?:High)?school)([^a-z]|$)`

If you don't understand what that means, you can search for RegExp Tutorials or use filters from other users.


# HowTo create a basic Filter

You can create a new Filter by pressing the Button `Add new Filter` at the bottom of the Menu.

When you click that, a new Box should appear. This is your Filter.
But in its current state, it doesn't know what to do.

The first thing to do, is to give the filter a Name.

The name is later used to identify a matching story, so give it a name you'll recognize.


The next thing to do, is to tell the Filter when it should activate.
To do so, you have to define one or more Keywords.

Every Keyword is parsed as something calles RegularExpression.

A RegularExpression (or short RegExp) is a way to define a specific combination of words.
It can do a lot of stuff but can get complex real fast.

**Example 1**

If you want to create a new Filter for your favorite Shipping (Relationship between two or more characters), you can do this.

Let's say the name of the Word you are searching for is `Thundershipping`.

You now have two options.
The easiest option is to simply insert the name `Thundershipping` in the Keywords list.

This works, but there is a better way. If you use the following "magic Text":

`([^a-z]|^)(Thundershipping)([^a-z]|$)`


If you use this style of Filter, my system can mark the corresponding elements in your Story-List.
Like i said, you don't have to use it, but it is the better way of doing it.

**Example 2** 

Let's say, you want to filter every appearance of the word shipping in combimation with another word.

_Possible Values: Thunder-Shipping, Cloudshipping, Sunshipping, etc._


For that, you'll need a little more Regular Expression. The completed Filter looks something like that:

`([^a-z]|^)([a-z]+-?shipping)([^a-z]|$)`


_Explaination:_ 
* The Block `[a-z]` defines the range of characters from A to Z
* The `+` says: At least once.
* The `-?` means: There can be a `-`, but there don't have to be one. 


After you created the Keywords, you can specify the "Ignore when" Conditions.
Those mean: Only trigger, if the Keywords match, but the Ignore Conditions **don't** match.

_You don't have to specifiy the "magic Text" for those._


Now you can modify the Filter for your needs.


# Where do i get Filters?

The easiest way to get Filter-Settings is here: http://filter.mrh-development.de/

It's a page i created for the sharing of Filter.

Feel free to add your own to the List!