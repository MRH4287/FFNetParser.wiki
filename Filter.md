The Filters are the main feature of this Script. 

With those filters, you can change the look and feel of the elements in the Story-List in some major aspects.


## What is a Filter?

A Filter is an element, that tells the Script how to manipulate an element in the Story-List.


## What can a Filter do?

A filter can do the following:

* Hide a specific Story
* Change the Background-Color
* Change the Color of the Info-Text
* Add an Image to the Element
* Add a Tag to the Element

## How does it work?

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

_Pissible Values: Thunder-Shipping, Cloudshipping, Sunshipping, etc._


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