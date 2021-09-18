SLOWCASE stands for Start Lowcase, and this changes only the first letter of all words in a list to lowercase. 
## Syntax

LOWCASE *newlistnames* = *listorstring*

where *newlistnames* is one or more list names which will contain the case-converted words; the typical use case is just one new list name. If multiple names are used, the results will be identical for each new list.

*listorstring* is the name of a list, or a string literal surrounded by quotes.

## Example
SLOWCASE startlowcasemylist = mylist

## Related commands
UPCASE, SUPCASE, LOWCASE, WORDJOIN, ASSIGNLIST