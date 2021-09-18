The FORMAT command allows the user to specify what style of formatting should be applied to each sentence to be written in subsequent WRITE commands. 

FORMAT parameters may be changed whenever desired.

## Syntax

FORMAT *lettercodes*

FORMAT accepts one or more lettercodes, which correspond to the formatting styles below. Lettercodes are case-insensitive. YeetWords applies the formatting in Markdown.

When a sentence is formatted, each lettercode in the FORMAT parameters is applied in the order it was written. For example, you probably wouldn't want to write ```FORMAT SP``` because then the space would be applied before the period.

The same lettercode may be specified twice within a format command, in which case it will be applied twice. It is difficult to think of a use case for this, but it is available if needed.

If a WRITE command is encountered before a FORMAT command, then the default FORMAT lettercodes of ACPS are applied (= a/an substitution, capitalization of first letter, period at end, space at end).

**Note:** Users are not forced into applying a FORMAT; if desiring to do something where the user retains full control, then FORMAT X means no formatting.

## Lettercodes

C - capitalization of first letter  

A - a / an where needed  

G - single carriage return at end of sentence (in MarkDown, this does not automatically result in a new line)  

N - this sentence starts on a new paragraph  

Z - new paragraph after this sentence  

T - blockquote/ indentation - this sentence starts a new line with a blockquote. Note that blockquote operates on the paragraph level, and ends upon starting a new paragraph (not just a new line) without blockquotes. It is therefore the user's responsibility that if multiple consecutive sentences within the same blockquote are desired, then drop the T from the subsequent formatting, otherwise each blockquote sentence will start on a new line.   

P - period at end  

S - space at end  

H - horizontal line after the sentence. This places a blank line by itself between the sentence and the horizontal line (otherwise it would get confused with markdown alternate heading syntax).  

J - horizontal line before the sentence  

Q - quotation marks surrounding the sentence  

M - comma at end  

K - question mark at end  

I - italics - please note that this adds a space on either side of the sentence as well. This is to avoid stretches of subsequent sentences turning into bolded items from having 2 asterisks next to each other. Users who wish to avoid the spaces may add italic formatting marks through an ASSIGN statement before and after the set of consecutive italic sentences, instead of using FORMAT.  

B - bold - please note that this adds a space on either side of the sentence as well. This is to avoid stretches of subsequent sentences turning into both bold and italics, or otherwise causing the markdown viewer confusion from multiple asterisks next to each other. Users who wish to avoid the spaces may add their own formatting marks through an ASSIGN statement before and after the set of consecutive italic sentences, instead of using FORMAT.  

L - this sentence starts on a new line  

Y - new line after this sentence  

E - exclamation mark  

D - heading beginning and ending with newline (similar to ```<h1>``` tag in HTML)  

F - subheading beginning and ending with newline(similar to ```<h2>``` tag in HTML)  

X - no formatting  

## Related commands
WRITE, NEWPARA, NEWLINE, NEWCHAPTER