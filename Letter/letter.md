# CTF Writeup: OSINT Time
 
By Hexckur · Category: OSINT · Platform: TryHackMe
 
## Challenge
 
A battered envelope holds a torn newspaper clipping and a handwritten note in French. The goal is to find the full name and age of the person mentioned in the note.
 
Flag format: `THM{Name_Surname_age}`
 
## Files
 
- `letter.png`: a water-damaged envelope
- `Newspaper_clipping.png`: the front page of *L’Ouest-Éclair*
- `Note.txt`: a letter from Audette to Édouard
- Files starting with `_`: macOS metadata, not needed
 
## Step 1: Read the note
 
Audette found an old clipping about Édouard’s great-grandfather. It gives these clues:
 
- He was not yet old enough for a driving licence.
- He was the youngest of a team, and distinguished himself by his courage.
- The event is linked to the sea.
 
## Step 2: Examine the envelope
 
The envelope is addressed to “Édouard G.” at the **SNSM**, the French sea rescue society. Most of the address is destroyed, but the orange postal barcode at the bottom is intact.
 
Each digit is a group of six marks: four bars and two dots. Using the [dCode French postal barcode table](https://www.dcode.fr/french-postal-barcode), and setting aside the one extra bar in the leftmost cluster:
 
| Group, left to right | Marks    | Digit |
|----------------------|----------|-------|
| 1                    | `..IIII` | 0     |
| 2                    | `I.II.I` | 6     |
| 3                    | `II..II` | 7     |
| 4                    | `III..I` | 9     |
| 5                    | `.II.II` | 2     |
 
The code is read right to left, giving **29760**, the postal code of Penmarc’h in Finistère.
 
## Step 3: Date the clipping
 
The clipping mentions a disaster off the coast of Finistère. A neighbouring headline asks whether Amundsen has reached the North Pole, which points to May 1925. Together with the postal code, this leads to the **Penmarc’h disaster of 23 May 1925**, in which two fishing boats and two lifeboats capsized.
 
## Step 4: Search the crew lists
 
Search in French, for example:
 
```
naufrage Penmarc'h 23 mai 1925 sauvetage équipage mousse
```
 
A [local history site](https://kbcpenmarch.franceserv.com/la-catastrophe-du-23-mai-1925-selon-la-presse-locale.html) reprints the newspaper articles of the time, including the medals awarded to rescuers. It lists **Yves Marie Gourlaouen**, ship’s boy, aged 15, of the fishing boat *Arche-d’Alliance*. A note on the page says he was born in 1910.
 
He matches every clue, including the initial “G.” on the envelope.
 
## Answers
 
- Postal code: `29760`
- Flag: `THM{Yves-Marie_Gourlaouen_15}`
 
## Takeaways
 
- Check postal markings: a barcode can survive when the written address does not.
- Use every headline on a clipping to narrow down the date.
- Search in the language of the source material.
- Do not stop at the obvious group: the answer was on a fishing boat that went to help, not on a lifeboat.
