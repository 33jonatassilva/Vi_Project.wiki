# Circular Doubly Linked List Text Editor

## Description
This Java program implements a text editor with basic functionalities using a circular doubly linked list data structure. Users can perform various operations on a text file loaded into memory, such as editing, copying, cutting, pasting, and searching.

## Commands Implemented

1. **Open File**: `:e nameArq.ext`
   - Opens the specified file "nameArq.ext", reads its content, and stores each line in a circular doubly linked list.

2. **Save File**: `:w nameArq.ext`
   - Saves the content of the circular doubly linked list into a file named "nameArq.ext".

3. **Exit Editor**: `:q!`
   - Exits the editor without saving the modifications made. Asks for confirmation before exiting and provides a message to the user.

4. **Mark Text**: `:v LinIni LinFim`
   - Marks a text from line LinIni to LinFim for copying or cutting. Verifies if the interval [LinIni, LinFim] is valid. If not valid, informs the user. Otherwise, performs the operation and displays the marked content.

5. **Copy Text**: `:y`
   - Copies the marked text to a clipboard list and displays an appropriate message to the user.

6. **Cut Text**: `:c`
   - Cuts the marked text and displays an appropriate message to the user.

7. **Paste Text**: `:p LinIniPaste`
   - Pastes the marked text starting from the initial line LinIniPaste. Verifies if LinIniPaste is valid. If not valid, informs the user. Otherwise, displays an appropriate message to the user.

8. **Display File**: `:s`
   - Displays on the screen the entire content of the source code, 10 lines at a time.

9. **Display Lines**: `:s LinBeg LinEndzn`
   - Displays on the screen the content of the source code from the initial line "LinBeg" to the final line "LinEndzn", 10 lines at a time. Line numbers are displayed beside each line.

10. **Delete Line**: `:x Lin`
    - Deletes the line at position "Lin" from the list and displays an appropriate message.

11. **Delete Lines To End**: `:xG Lin`
    - Deletes from line "Lin" to the end of the list and displays an appropriate message.

12. **Delete Lines To Beginning**: `:XG Lin`
    - Deletes from line "Lin" to the beginning of the list and displays an appropriate message.

13. **Search/Replace**: `:/ element` or `:/ elem elemRepl`
    - Shows the lines where a certain word or letter occurs, or replaces occurrences of a certain word or letter with another word.

14. **Insert Line(s)**: `:a posLin`
    - Inserts one or more lines at any position.

15. **Insert Line by Index**: `:i posLin [new line content]`
    - Inserts a new line at the specified position with optional content.

16. **Display Help**: `:help`
    - Displays a list of available commands with descriptions.

## Example Usage of Circular Doubly Linked List


