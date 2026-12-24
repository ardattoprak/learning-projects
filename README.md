# Learning projects

The small apps I learned iOS development with, between November 2022 and January 2023, in one place. They are exercises from courses, books and university. The code is as I wrote it then, and the original commits are in the history with their dates.

For what I build now, see [Quiz Night](https://github.com/ardattoprak/quiz-night) and [Picnom](https://ardattoprak.github.io/picnom/).

## iOS · Swift, UIKit

| Project | What it does | What I practised |
|---|---|---|
| [**Art Book**](ios/ArtBook) | A small catalogue of artworks: photo, name, artist and year, kept on the phone. | Saving and loading with Core Data, picking a photo, passing data between screens. |
| [**Emoji Table**](ios/EmojiTable) | A list of emojis you can add to, edit, reorder and delete. | Designing my own table cell, editing mode, bringing data back with an unwind segue. |
| [**Apple Pie**](ios/ApplePie) | A word guessing game: every wrong letter costs the tree an apple. | Keeping the rules of the game in a struct of their own, apart from the screen. |
| [**System View Controllers**](ios/SystemViewControllers) | One photo, four buttons: share it, open Safari, take or pick a picture, send an e-mail. | Using the screens iOS already has, and the delegate pattern. |
| [**Simpsons Book**](ios/SimpsonsBook) | A list of characters with a detail page for each. | Table views, and handing the chosen item to a detail screen. |
| [**Apple Music Clone**](ios/AppleMusicClone) | The player screen of a music app; the cover and the buttons react to touch. | Animating views with transforms, and undoing them cleanly. |
| [**Practical Animation**](ios/PracticalAnimation) | A sandbox for scaling, rotating, moving and stretching a view. | `UIView.animate`, combining transforms, animating Auto Layout constraints. |

### Screenshots

**Art Book**

<img src="https://user-images.githubusercontent.com/113794954/202554475-2ff4d320-ac5a-4a6a-a603-38aa371b6a16.png" height="260" alt="ArtBook screenshot 1"> <img src="https://user-images.githubusercontent.com/113794954/202554483-1485fab7-9681-4391-b826-5e4ecc6028a1.png" height="260" alt="ArtBook screenshot 2">

**Emoji Table**

<img src="https://user-images.githubusercontent.com/113794954/213492984-2e1cc035-fd1a-4a3e-ba54-5728952729e5.png" height="260" alt="EmojiTable screenshot 1"> <img src="https://user-images.githubusercontent.com/113794954/213492974-c3872c55-6141-49e7-8e46-fc7c8ab4de9a.png" height="260" alt="EmojiTable screenshot 2">

**Apple Pie**

<img src="https://user-images.githubusercontent.com/113794954/205114112-49f35a9f-ff8a-45b2-b58f-bd49ebdb82db.png" height="260" alt="ApplePie screenshot 1"> <img src="https://user-images.githubusercontent.com/113794954/205114137-92ae5582-4e08-4652-888b-5892e1394b9f.png" height="260" alt="ApplePie screenshot 2">

**System View Controllers**

<img src="https://user-images.githubusercontent.com/113794954/213495342-7b28ef21-a137-4bfd-b7db-a76458dfc61f.png" height="260" alt="SystemViewControllers screenshot 1"> <img src="https://user-images.githubusercontent.com/113794954/213494972-0b7c8c09-4f5b-44bb-90f8-3a73c4faa82c.png" height="260" alt="SystemViewControllers screenshot 2">

**Simpsons Book**

<img src="https://user-images.githubusercontent.com/113794954/213795354-30eaecae-c251-44f3-81d8-07e7dd945a81.png" height="260" alt="SimpsonsBook screenshot 1"> <img src="https://user-images.githubusercontent.com/113794954/213795370-739bddf6-4e11-464d-b46a-6562875d2344.png" height="260" alt="SimpsonsBook screenshot 2">

## Java

| Project | What it does | What I practised |
|---|---|---|
| [**Doubly Linked List**](java/DoublyLinkedList) | A console program that reads students from a file, then sorts, adds, deletes and compares them by grade. | Writing a generic linked list from scratch, `Comparable`, reading files. |

## Running them

**iOS:** open the `.xcodeproj` in the project's folder with Xcode and press Run. There is nothing to install. All seven were built with Xcode 27.3 in December 2026.

**Java:**

```bash
cd java/DoublyLinkedList
javac -d out src/*.java
java -cp out Main
```
