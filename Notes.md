# Notes
## Brainstorm
* The text that’s being typed is on the top line
* After that line is completed, the text scrolls up
* Always a space after a word or punctuation
* CPM to WPM: divide CPM by 5 +/- 0.1
* Need career average accuracy so we can mess up
* Random value between 0.????? Should be 0.1 ish according to the AEIOU checker (CPM / 5 = WPM). Also need like a small chance it’ll be large delay. Maybe like 15% chance it doubles or something
* 60 * (1/CPM) = delay in seconds, pass to time.sleep(delay) 
* I think we have to give PyTesseract the whole image to decode, so the screencap process has to be fast and have that capability
* mss is fast but we’d need to trim (https://stackoverflow.com/questions/44140586/imagegrab-grab-method-is-too-slow)

## Modules
* Optical Character Recognition (ORC): PyTesseract
* Screencap: MSS
* Keypress: PyInput

# Pseudocode
## General Idea
1) Screencap text box
2) Parse text
3) Start typing text while processing next line

Markdown and this pseudocode style do not really match up well, so please excuse the dashes.

### TypeText(Text)
1. For character in Text do
2. ---While true:
3. ------Let delay = 60 * {1 / [Global:WPM * (5.0 +/- random value between 0.????? and 0)]}
4. ------Wait(delay)
5. ------If 100%-Global:Accuracy chance:
6. --------Success: Send wrong keystroke
8. ------Else break
9. ---Send correct keystroke (character)     

### TextifyLine(Area)
1. Screencap the window and return the desired Area
2. text = call PyTesseract on the image
3. Return text


### ProcessLine(Area)
1. lineText = TextifyLine(Area)
2. TypeText(lineText)

### NTBot
1. ProcessLine(FirstLine)
2. Do
3. ---ProcessLine(SecondLine)
4. While SecondLine exists



