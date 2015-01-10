Displays Information about visited Chapters.

## What does it do?

This feature does two things:
1. It displays the amount of chapters already read of a story.
2. Displays what chapters you've read.

* In the Story-List:

   ```Chapters: _2_/5```

* In the Chapter-View:

  ```- Last Read Chapter: 5 -``` 

* In the Chapter Dropdown:

  ```[R] 1. Chapter 1```

## Config

Beside the Option to enable and disable this Feature ([[#|Layout-Settings#enable-read-chapter-info]]), you can also change the Text that is displayed in the Chapter Dropdown ([[#|Layout-Settings#read-chapter---chapter-name-template]]).

The default Value is `[R] {Name}`. Which means, that the Text in the Dropdown is replaced with this: `[R] 1. Chapter 1` (Or any other Chapter Name)

If you want to disable this, just insert `{Name}` in the Input-Box.


## How does that work?

If this Feature is activated, it uses my Web-Service to save the requests you made.
Those information are used to save the Story-ID and the Chapter.



