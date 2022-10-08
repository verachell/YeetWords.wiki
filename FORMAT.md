The FORMAT command allows the user to specify what style of formatting should be applied to each sentence to be written in subsequent WRITE commands. 

FORMAT parameters may be changed whenever desired.

## Syntax

FORMAT *lettercodes*

example:

FORMAT ACPS

FORMAT accepts one or more lettercodes, which correspond to the formatting styles below. Lettercodes are case-insensitive. YeetWords applies the formatting in Markdown.

When a sentence is formatted, each lettercode in the FORMAT parameters is applied in the order it was written. For example, you probably wouldn't want to put ```FORMAT SP``` because then the space would be applied before the period.

The same lettercode may be specified twice within a format command, in which case it will be applied twice. It is difficult to think of a use case for this, but it is available if needed.

If unspecified (i.e. if a WRITE command is encountered before a FORMAT command), then the default FORMAT lettercodes of ACPS are applied (= a/an substitution, capitalization of first letter, period at end, space at end).

**Note:** Users are not forced into applying a FORMAT; if desiring to do something where the user retains full control, then FORMAT X means no formatting.

## Lettercodes

C - capitalization of first letter  

A - a / an where needed  

G - single carriage return at end of sentence. **md vs html** In MarkDown, this does not automatically result in a new line. In html it does result in a new line (but not a new paragraph).

N - this sentence starts on a new paragraph  

Z - new paragraph after this sentence  

T - blockquote/ indentation - this sentence starts a new line with a blockquote. **md vs html** In MarkDown, blockquote operates on the paragraph level, and ends upon starting a new paragraph (not just a new line) without blockquotes. It is therefore the user's responsibility that if multiple consecutive sentences within the same blockquote are desired, then drop the T from the subsequent formatting, otherwise each blockquote sentence will start on a new line. By contrast, in html format, blockquote applies at the sentence level not the paragraph level. Each blockquote starts on a new paragraph. Therefore if multiple items are formatted via a blockquote, each will start on a new line in html format. This is just the way html works and is different to the blockquote application in md format. As a workaround, if multiple sentences are desired to form one blockquote in html, the user should stick these sentences together first (e.g. using WORDJOIN) before applying the WRITE command.

P - period at end  

S - space at end  

H - horizontal line after the sentence. This places a blank line by itself between the sentence and the horizontal line (otherwise it would get confused with markdown alternate heading syntax).  

J - horizontal line before the sentence  

Q - quotation marks surrounding the sentence  

M - comma at end  

K - question mark at end  

I - italics. **md vs html** for markdown, please note that this adds a space on either side of the sentence as well. This is to avoid stretches of subsequent sentences turning into bolded items from having 2 asterisks next to each other. Users who wish to avoid the spaces may add italic formatting marks through an ASSIGN statement before and after the set of consecutive italic sentences, instead of using FORMAT. For html, no space is added on either side of the sentence.

B - bold. **md vs html** for markdown, note that this adds a space on either side of the sentence as well. This is to avoid stretches of subsequent sentences turning into both bold and italics, or otherwise causing the markdown viewer confusion from multiple asterisks next to each other. Users who wish to avoid the spaces may add their own formatting marks through an ASSIGN statement before and after the set of consecutive italic sentences, instead of using FORMAT. For html, no space is added on either side of the sentence.

L - this sentence starts on a new line  

Y - new line after this sentence. **md vs html** For markdown, G and Y are NOT equivalent, but for html Y and G are equivalent.

E - exclamation mark  

D - heading beginning and ending with newline (similar to ```<h1>``` tag in HTML)  

F - subheading beginning and ending with newline(similar to ```<h2>``` tag in HTML)  

X - no formatting  

## Related commands
WRITE, NEWPARA, NEWLINE, NEWCHAPTER, OUTPUT