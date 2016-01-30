Since CNet used MCI codes as well as a bunch of other BBSes, ANet should have them as well. The trick will be to map functions to the MCI commands and get the right output. SO we would need to wrote an interpreter and it would look at command and then execute it.

In CNet, MCI commands were differentiated buy a CTRL-Q or a CTRL-Y (^Q or ^Y) then the command. So our interpreter will need to go through display files, look for the control code, then see what command it's asking for, and the arguments being supplied, and then call that function. For example:

^Qc6}This is an example of an MCI code.

This would change the color of the text to Cyan, and then output the text after it. The color wouldn't change until another MCI color command was issued in the document it was displaying.

^Qc6}This is an example of an MCI code.^Qc7}

This changes the text color to cyan and displays the text, then sets it back to white.

While working on the interpreter I have in the code now, I never really dived into how to see a CTRL + Q or Y that denotes an MCI command, to show up in a textfile. On the Amiga in the CNet VDE editor, they showed up as either an open and close curly brace, '{}', or just a carrot with the letter after it, ^Q or ^Y. So instead, I decided to just use the curly braces to denote an MCI command. If you look at the function for MCI, you'll see that the Regular Expression is looking for a left curly brace followed by a alphanumeric character. This is more MCI commands can be added later. A full list will be posted later on from the CNet BBS manual. 

