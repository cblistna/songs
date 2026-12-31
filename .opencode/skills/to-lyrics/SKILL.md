---
name: to-lyrics
description: Convert a photographed or scanned song sheet into a lyrics/*.txt file in this repo. Use when the user attaches an image of a song and asks to add it to the songbook. Strips chords, capo notes and other musician annotations, and keeps the repo's section/outline format.
---

# Image to lyrics conversion

Convert a song sheet image into `lyrics/<name>.txt` using the same structure as the rest of the songbook.

## Workflow

1. **Read the song sheet**
   - Transcribe the title and every lyric line exactly as printed, keeping the original language and diacritics (e.g. `Po celý svoj život`, `Svätý`, `Tvoja`).
   - Ignore everything intended for musicians: capo notes (`KAPO 1`), chord letters and progressions (`F, C`, `Am, G`), chord-only instrumental lines (`F, G, C, Am, F, G, Am`), and labels such as `2x` when they are performance notes. Never put chords inline or in brackets in the lyrics.
   - Do not translate, paraphrase, or "fix" the lyrics beyond joining lines split only by layout. Preserve capitalization and punctuation from the sheet.
   - Group the text into sections by meaning and repetition: verses, chorus, bridge. Treat repeated song-sheet stanzas as the same section (e.g. two stanzas under `:V2` separated by a blank line).

2. **Choose the file name**
   - Use the title with diacritics stripped and lowercase, e.g. `Po celý svoj život` -> `lyrics/Po cely svoj zivot.txt`.
   - Match the naming of nearby files in `lyrics/`; no leading/trailing/double spaces, and keep the `.txt` extension.
   - Check for an existing file first so you do not overwrite a different version of the song.

3. **Write the file**
   - Line 1: title as printed, with diacritics.
   - Line 2: presentation outline using section IDs separated by spaces. Repeat IDs in the order the song is sung (e.g. `V1 V1 C V1 C C V2 V2 C C B B`). Every ID used in the outline must exist as a section below.
   - Blank line, then sections in this form:
     ```text
     :V1
     first stanza lines...

     :C
     chorus lines...

     :V2
     first stanza...

     second stanza...
     ```
   - Use IDs like `V1`, `V2`, `C`, `B` (and `C2`, `V3` if needed). A blank line inside a section starts a new slide; a blank line between sections is required.
   - No chords, capo text, or instrumental lines anywhere.

4. **Validate**
   - Parse the file with the repo's parser to catch format mistakes, for example:
     ```sh
     deno eval 'import {parseText} from "./song.ts"; import {readFileSync} from "node:fs"; console.log(JSON.stringify(parseText(readFileSync("lyrics/Po cely svoj zivot.txt","utf8")),null,2))'
     ```
   - Confirm `outline` references only existing section IDs and that no chord/capo text remains.

## Template from the reference conversion

Input sheet: title `PO CELÝ SVOJ ŽIVOT`, `KAPO 1`, chord columns beside lyrics, an instrumental chord line, verses, chorus, and repeated ending.

Output: `lyrics/Po cely svoj zivot.txt`

```text
Po celý svoj život
V1 V1 C V1 C C V2 V2 C C B B

:V1
Svätý, svätý, svätý
jeden Boh a Pán
Si nad všetkým a všetko prenikáš
Tvoja láska nemá hraníc
tvoja moc je nesmierna
veď kto sa tebe vyrovná?

:C
Po celý svoj život teba chváliť
len jeden pohľad tvojich očí uzdraví mi srdce
Veď je len jedno meno, čo život dá mi
Ježiš, Ježiš, všetko dám ti

:V2
Veď ty si vzduch, čo dýcham
každý môj dych je tvoj
na tvoju slávu chcem žiť
aj keď slabý som

Veď ten, čo vo mne žije
a nikdy nevzdal boj
vo mne pôsobí, pôsobí
a ženie ma vpred

:B
Ježiš, Ježiš, všetko dám ti
Ježiš, Ježiš, všetko dám ti
```

Notable choices in the example:
- The `KAPO 1` line, all right-hand chord columns (`F, C`, `Am, G`, ...), and the chord-only instrumental line were dropped.
- `V1` holds the opening verse; `C` holds the four-line chorus.
- The two four-line stanzas under `:V2` are separated by a blank line, making them separate slides of the same section.
- The final repeated two lines became `:B` rather than repeating the whole chorus.
- The outline encodes the sheet's repetition order; adjust section IDs and outline to match each song's actual structure.
