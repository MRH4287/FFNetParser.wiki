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


# Where do i get Filters?

The easiest way to get Filter-Settings is here: http://filter.mrh-development.de/

It's a page i created for the sharing of Filter.

Feel free to add your own to the List!
