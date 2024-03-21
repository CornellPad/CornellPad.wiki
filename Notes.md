Notes store all of the [[Note Entries]] that you create while listening to a tutorial or lecture. The note keeps all of your individual note entries in a collection view that can be any length (so long as your device and the storage and RAM, of course), and these are organized by the order that they are added. In the image below, you can see the note view on Android:

<img src="https://github.com/CornellPad/CornellPad/assets/49669874/8c73b3f3-4d64-4b25-85d6-3fd35b636555" height="600" alt="Note view on Android">

To add a new note to a topic, tap/click the red page with a plus in it to bring up the note creation popup. This is a simple popup that prompts you for a title for your new note. Once you've entered a title and pressed `OK`, your new note will be added to the topic's collection view. The popup can be seen in the image below, which features the app on Windows set to the dark theme:

<img src="https://github.com/CornellPad/CornellPad/assets/49669874/a57628e0-67ae-4578-8158-54184d401fd4" height="600" alt="Note creation popup on Windows with dark theme active">

As with the other views, the note view will be empty when you first enter it. The way to add a new note entry is obvious; press the button at the top, of course. This will add a new (blank) note entry to the collection view. Tap/click into one of the editors for the note entry to begin adding text.

Once you've finished taking your notes, simply send the app to the background, press the back button, or close the app to save your data. The data isn't saved to the database as you type, due to the high cost of sending data to the database on each key stroke. There are plans to add a button to the toolbar for this page to manually save the data, if it doesn't interfere with the ability to add new note entries quickly.

Once your class/lecture/tutorial is over and you've reviewed your notes, you can write your summary for the lecture in the editor at the bottom of the view. Data saving follows the same rules as outlined above.

## Page UI Design
A fair amount of thought was given to the layout of this view. Because CornellPad was originally envisioned to be used on a phone or tablet, it was expected that the user would be typing with their thumbs on the virtual keyboard. The button to add new note entries was placed at the top of the view, in a stationary position, to facilitate quick addition of new note entries. It is hoped that once that user gets accustomed to the UI layout of this view, they will be able to add a new note entry without looking away from the lecture that they are taking notes on.

The delete button was intentionally made fairly small, and placed in between the editors for cues and notes, in an attempt to minimize the likelihood of an accidental tap/misclick that would require the user to take their attention away from their lecture to deal with the resulting deletion popup warning.

Every attempt was made to get the UI out of the user's way and allow them to take their notes as seamlessly as possible.

Because CornellPad was created in .NET MAUI, and this framework doesn't allow access to UI elements without a lot of coding shenanigans' that reportedly unsafe or/or unstable, the user must tap/click each new note entries editor that they want to enter text into. The cursor can't automatically be placed in the newly added note entry. This goes against the basic concept for this view, but there is no reasonable way around this.