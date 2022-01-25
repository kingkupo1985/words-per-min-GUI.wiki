A crude GUI has been made with a button to start the typing test

Currently in v1.5 

Start Button working - Generates first line of words, and shows user entry sets focus to user entry and starts timer
User entry works - grabs users typed entry and matches it to the generated string
Error and Char Counter - Returns a tuple (Error Count, Total Char Count) and updates on GUI under user entry
Currently, Infinite loop will continually grab new text lines and compare them to user entry

Plans for v2.0
Have typing test quit after 100 words have been typed, show total errors, total char count, accuracy %, and a retry button