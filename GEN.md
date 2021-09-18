The ```GEN``` command creates new gens. It's a command that takes up multiple lines, ending with ```GENEND``` or any of the other END-style commands ```LOOPEND, DESCEND, END```.

A gen is a user-generated structure, and there may be multiple different items in a gen, e.g. a set of 3 people. 

Each gen has its own lists inside it. A gen is used typically to create characters or cities but can be used for any purpose the user desires.

A gen can be thought of a bit like a special type of catalog, although there are differences. If that analogy is confusing, don't worry about it, just think of a gen as a way to create characters or places.

Some examples of gen commands are:

```
GEN character 4 human
carrying 2 item
favecolor 1 color
GENEND
```

and

```
GEN city 5--9
cityname 1 citynames allunique
attractions 1--3 touristattractions
GENEND
```

## First line syntax
The first line of a gen command has a syntax as follows: GEN *genname* *amount* *genderset-optional*

where *genname* is the variable name for your new gen, *amount* is how many you want to generate which must either be a number greater than zero, or a valid random range (e.g. 2--5). Optionally you can specify *genderset*. The typical use case for *genderset* is when you are wishing to generate characters. Valid *genderset* values are: male, female, nonbinary, robot, binary, human, and all (see Table 1 below for details). If you specify a valid *genderset* then you automatically gain some additional list variables inside that gen (see Table 2 below). 

### Gender information
*genderset* values that correspond to a mix of more than one gender are applied randomly, for example if you specify a ```GEN person 10 binary``` then each of those 10 has a random chance of being assigned male or female. 

The composition of gendersets and their corresponding list variable values are shown in the tables below:


**Table 1:** composition of genders in a genderset:


| genderset | genders in mix |
-----------|:---------------:|
|male    | male          | 
|female  |  female     | 
|nonbinary | nonbinary |
|robot      | robot   | 
| binary    | male, female |
|human     |  male, female, nonbinary  |
|all      | male, female, nonbinary, robot |



**Table 2:** built-in list variable values for genders:


| gender | heshe     | himher | hisher | manwoman | waswere | isare |
-----------|----------|------ |--------|----------|---------|-------|
|male    |  he       | him    | his    |man       | was     | is    |
|female  | she       | her    | her    | woman    |  was    |  is   |
|nonbinary |  they     | them | their  | person   | were    |  are  |
|robot      |   it   | it    |  its    | robot    |  was    | is    |


User-specified gender-specific names can also be assigned to each gender via the REFGENDER command (see separate Wiki page). The REFGENDER command should be specified before the GEN command. In the absence of a REFGENDER command, YeetWords will select from the 13 built-in starter name lists for each gender - one name will be selected to be in the ```name``` list for each gen item.

### Note
If you do not specify *genderset* then none of the above built-in list variables (including name) are assigned. Therefore *genderset* is helpful to specify for gens representing characters, while is not needed for places.

## Remaining syntax of the GEN command
The remainder of a GEN command consists of as many lines as the user desires (including none), followed by one of the END-style commands such as GENEND. The middle lines have the following syntax:

*variablename* *amount* *fromlist* *allunique-optional*

where *variablename* is the name of the list inside that gen, *amount* is how many you want to place into the new list of variablename - this must either be a number greater than zero, or a valid random range (e.g. 2--5), and *fromlist* is from where to randomly select the items to go into *variablename*. Optional is the ```allunique``` parameter, which ensures that items are unique across all gen items for that gen. This is likely to be relevant for city names, for example, where you want to ensure that 2 cities don't get the same name. 

The default is to be unique within the list in one gen item, but not across different gen items. For example, one character might be carrying a pen and a clipboard (items are unique within this one character), while another character might be carrying a clipboard and a USB drive (unique within this character but not unique across different characters). 

### Important caveat for *allunique*
If you specify the allunique command, be careful that you have enough vocabulary to allocate it. It is theoretically possible that you may try to assign more unique items than you have available. For example, imagine you have 10 characters and you've specified the allunique parameter for a list inside the gen, but your *fromlist* parameter only has 5 different choices. In that case, some lists will become empty once the GEN command has run out of items in the *fromlist* to allocate. An empty list inside a gen is allowable, but certainly not desirable, since if you attempt to use the WRITE command with an empty list then the program will halt with an error.

**Take-home message:** The ```allunique``` parameter should be thought of as meaning "I wish to override the system defaults and I am confident I have long enough *fromlist* lists to do so safely."

## Accessing lists inside a gen
Lists inside a gen can subsequently be accessed via the following syntax: *genname*.*variablename* e.g. ```city.cityname``` or ```character.name``` or ```character.heshe```, etc.

You may update lists within a gen at any time via the ASSIGNLIST command - see documentation for that command for more information.

## Only one gen item is considered active from a gen at any one time
Suppose you generate 4 characters, such as in the example at the top of the page. Only one of the set of 4 gen items is considered active at any one time, so if you access a name such as ```character.name``` then it will take it from the currently active gen item. It is up to you to switch between active gen items, which you can do with the SHIFT command (see also the SHUFFLE command).

## Related commands
REFGENDER, ASSIGNGEN, ASSIGNLIST, SHUFFLE, SHIFT, RECITE