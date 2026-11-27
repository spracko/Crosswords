# Science Hangman: how to tailor it for your year

This hangman game is one HTML file, **Life and Mixtures Hangman.html**. Students guess a science word one letter at a time. Each wrong letter makes a seedling drop a leaf. They can choose to show a clue, and a **Report card** button tracks how many words they were asked, how many they solved, and whether they needed the clue. Everything you need to change is at the very top of the file, so you never have to touch the game code itself.

## What you need
- A copy of the HTML file.
- A plain text editor: Notepad (Windows), TextEdit in plain-text mode (Mac), or VS Code. Don't use Word, because it adds hidden formatting.

## Steps

1. **Make your own copy** of the file and rename it, for example `Year 8 Forces Hangman.html`.

2. **Open it in your text editor.** Near the top you'll see a banner saying *HOW TO TAILOR THIS GAME*. Only edit what's between that banner and the line `</script>` at the end of the word list.

3. **Change the title.** Line 1 is `<title>Life &amp; Mixtures Hangman</title>`. Change the words between the tags (write `&` as `&amp;`). This is the name shown on the browser tab.

4. **Edit GAME SETTINGS.** Keep the quote marks and the comma at the end of each line.
   - `title`: the big heading on the page.
   - `subtitle`: the small line under it, for example `"Year 8 Science"`.
   - `groupWord`: what you call your sections, such as Chapter, Topic, Unit or Week.
   - `groups`: one line per section. `id` is a short code you'll use in the word list, `name` is what students see, and `about` is a short description. Add or delete lines as needed. With only one group, the choice is hidden.
   - `keyTermLabel`: the tag shown on words you mark as key terms.
   - `lives`: wrong guesses allowed per word, from 3 to 7.
   - `saveName`: give every copy its own name, for example `"y8forceshangman"`. This stops scores from two games mixing on the same computer.

5. **Replace the WORD LIST.** Put one word on each line, in this format:

   ```
   group id | K or - | answer | clue
   ```

   For example:

   ```
   F1 | K | friction | a force that opposes motion between two surfaces that touch
   F1 | - | newton | the unit used to measure force, symbol N
   F2 | K | gravity | the force that pulls objects towards the centre of the Earth
   ```

   - **group id** must match an `id` from `groups`.
   - **K** marks a textbook key term, and **-** marks any other word. Students can then choose to play key terms only or all words. If no line has a K, that choice is hidden.
   - **answer** can use letters, spaces, hyphens and apostrophes. Multi-word answers such as `cell wall` work fine. Don't use numbers or symbols.
   - **clue** is the hint students can choose to show. Don't put the answer inside its own clue. For phrases, `_____` works well, as in `surface _____ makes water act like it has a skin` for **tension**.
   - Lines starting with `#` are notes for you and are ignored. Blank lines are fine.

6. **Save and test.** Double-click the file to open it in Chrome or Edge. If a line of the word list has a mistake, the "Choose your words" box shows a **Teacher note** with that line number so you can fix it.

7. **Share it.** You can share the HTML file directly, put it on your class page or LMS, or ask Claude to publish it as a link.

## Good to know
- Scores are saved in each student's own browser on that device. They aren't sent to you, so ask students to show or screenshot their Report card.
- The **Reset** button (and "Start a new report card" inside the Report card) clears that device's scores and reshuffles the words.
- Use as many words as you like. The game goes through every word once, in a random order, before it repeats any.
- A quick way to build a word list is to give Claude your textbook pages and ask for lines in the `group | K or - | answer | clue` format.
