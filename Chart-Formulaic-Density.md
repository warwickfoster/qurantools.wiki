### File: [app/ajax\ajax_instant_parse.php ]https://github.com/andygbannister/qurantools/tree/main/app/ajax/ajax_instant_parse.php 
 
**Purpose**

The code snippet you provided is part of a PHP script that generates a tooltip for a word in a verse browser application. It is responsible for displaying information about the word, including its Arabic rendering, transliteration, gloss, parsing information, and search links.

**Functionality**

- Retrieves the word data for the current word being hovered over.
- Displays the word number, Arabic rendering, transliteration, and audio playback option (if available).
- Shows the gloss if available and not "???".
- Provides parsing information, including state, mood, tense, person, number, and voice.
- Offers search links based on the root, lemma, gloss, and exact inflection of the word.

**Key Features**

- Provides comprehensive information about the word, including its linguistic and morphological features.
- Facilitates navigation to related words and passages in the verse browser.
- Offers audio playback for auditory support.

**Technical Details**

- Uses a database to store and retrieve word data.
- Implements HTML and CSS for presentation.
- Includes JavaScript for audio playback.

**Usage**

This code snippet is included in a PHP script that is triggered when a user hovers over a word in the verse browser. It dynamically generates the tooltip content based on the word's data in the database.

**Additional Notes**

- The code assumes that the user has session variables set, such as `administrator`.
- The audio files are stored in the `../audio/words` directory.
- The `return_arabic_word()` and `transliterate_new()` functions are assumed to be defined elsewhere in the script.

