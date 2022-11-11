The ASSIGNLIST command is an assignment statement. It can create new lists or update existing ones. There are two different modes of using it; one is a regular assignment and the other is a subset.

The syntax in both cases is:   
ASSIGNLIST *newnames* = ...

You can put any number of new variable names on the left hand side of the = sign for the new list. This is helpful if you want to create it under multiple different names. The more typical use case is just to have one new variable name.

## Regular assignment syntax

To use with regular assignment syntax, use ASSIGNLIST newnames = *assignment-expression*

Where *assignment-expression* involves one or more lists and/or string literals; if more than one item is on the right hand side, then + or - signs indicate what is being added and what is being subtracted. The order of operations on *assignment-expression* is from left to right. Duplicates are removed from the resultant list to ensure only unique items remain.

**Nested double quotes are allowed in string literals;** see examples below

Some examples:
```
ASSIGNLIST list1 = list2 
ASSIGNLIST list1 = list3 - ""Hello", he said." + "another string literal" - list4
ASSIGNLIST list1 otherlist = list5 + "a string literal"
ASSIGNLIST list1 = list1 - "yet another string literal"
```

### Caveat
String literals within an ASSIGNLIST command may not contain a plus sign with a space on either side of it, nor a minus sign with a space on either side of it. If such a sequence of characters is desired within a string literal, put it in a file for the auto-read functionality to grab, where this string can be used without repercussions.

## Subset assignment syntax
### Current version
Subset assignment syntax in the latest version has an additional feature which is absent from v 1.0.x. This is the ability to assign lists from subsets of catalogs (not just from subsets of lists).

Subset assignment syntax is designed for creating a list which has random subset of unique items from an existing list or catalog. In this case, the syntax is:   

ASSIGNLIST newnames = *ExistingListOrCatalog* *number*  

where *number* refers to how many are in the subset (must be greater than zero).  If multiple variable names are on the left hand side of the = sign, they will hold identical contents to each other after this assignment; the results are not re-randomized for each variable assignment.

#### Subsets of a list
When *ExistingListOrCatalog* is a list, then the command will result in a subset of unique items from that list (the number of items are specified by *number*).

#### Subsets of a catalog - new feature
When *ExistingListOrCatalog* is a catalog, then the command will select a certain number of lists from within that catalog (the number of lists is specified by *number*). Those lists are then combined together to form one longer list, which is the result of this command.

#### Some examples:
```
ASSIGNLIST randomtree randomtreeagain = trees 1
ASSIGNLIST rhymingwords = rhymingcatalog 1
ASSIGNLIST favecolors = colors 3
ASSIGNLIST person.items = loot 2
```
The last assignment in the example above shows assignment to a list that is part of a gen. Such an assignment would affect the current gen item only.

**Important note:** In the situation where a larger number of items are requested than exist in the original list, a smaller list will be returned than what was requested - this may be an empty list if the original list is empty.

***

> #### For older version: v 1.0.x - deprecated. Ignore this. Info is here only for documentation purposes.
>Subset assignment syntax is designed for creating a random subset of unique items from an existing list. In this case, the syntax is:   
ASSIGNLIST newnames = *existinglist* *number*

>where *number* refers to how many are in the subset (must be greater than zero). If multiple variable names are on the left hand side of the = sign, they will hold identical contents to each other after this assignment; the results are not re-randomized for each variable assignment. 

>Some examples:
```
ASSIGNLIST randomtree randomtreeagain = trees 1
ASSIGNLIST favecolors = colors 3
ASSIGNLIST person.items = loot 2
```
>The last assignment in the example above shows assignment to a list that is part of a gen. Such an assignment would affect the current gen item only.

***

## Behind the scenes
ASSIGNLIST (and indeed all the ASSIGN statements) in the regular assignment syntax mode works by: 

1. evaluating the right hand side of the = sign working from left to right, and then 

2. assigning that result to each of the variable names on the left hand side.

## Related commands
ASSIGNCATALOG, ASSIGNGEN, WORDJOIN, RECITE, REFGENDER
