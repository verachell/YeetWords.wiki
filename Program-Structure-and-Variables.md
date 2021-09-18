## YeetWords basics: Your data, your program structure, and variables
This page can be thought of as a theory counterpart to the [QuickStart Tutorial](https://github.com/verachell/YeetWords/wiki/QuickStart-Tutorial), they are two sides of the same coin. 

The tutorial is the hands-on guide for getting started, whereas this page is much shorter and contains the foundational basics - it is more of a theory page but you will need it at some point. 

You will need ruby on your machine to run your YeetWords code. Usage is: 

```ruby yeetwords.rb yourcodefile.txt```

## Types of data
There are two basic types of data in YeetWords: words and sentences. 

Words are typically things like:
```
pen
USB drive
walking
green
```

Sentences are typically things like:
```
There was a _ITEM_ nearby
They were _VERB_ near the _NOUN_
```

It's up to you to decide what is a word and what is a sentence, with one caveat: if it contains a wordcode like ```_ACTION_``` (i.e. underscore, alphanumerics, underscore - this indicates a part that can be replaced), then it *has* to be a sentence. Otherwise, any text may be considered either a word or a sentence, regardless of whether or not it actually contains one word or multiple words.

YeetWords won't force you to use your data only as words or only as sentences, you may use it as both, so long as *you* know what way you're using it at any given time. Generally speaking though, the examples above are the typical use case.

## How your data is stored - lists, catalogs and gens
Your words and sentences may be stored in lists and/or catalogs, by one or both of the following:

- using the ASSIGNLIST or ASSIGNCATALOG commands respectively (there are separate Wiki pages for each command) or 

- YeetWords automatically reading in the contents of ```word``` and ```sentence``` folders, producing a catalog for each folder (there is a separate page about this auto-read functionality in the Wiki)

Your lists and catalogs are considered user variables, and it's important to remember that each list or catalog always has a name. So if you see the term 'variable name' it's referring to the name of your list or catalog. A list or catalog can be as long or as short as you like.

### Lists explained
For example, a list called ```colors``` may look like this:

colors

> red
> 
> blue
> 
> pink
> 
> orange
> 
> yellow


and a list called ```vegetables``` may look like this:

vegetables

> carrot
> 
> broccoli
> 
> kale
> 
> beans
> 
> onion

Lists are very easy to think about. 

### Catalogs explained
A catalog is a list of lists. So if we put colors and vegetables together into a catalog called ```somewords```, it would look like this:


somewords

> colors

>> red
>>
>> blue
>> 
>> pink
>> 
>> orange
>> 
>> yellow

> vegetables

>> carrot
>>
>> broccoli
>> 
>> kale
>> 
>> beans
>> 
>> onion

If you find this confusing, don't worry! Just remind yourself that a catalog is simply a list of lists; nothing more, nothing less.

**Important note:** If you have supplied folders starting with ```word``` and ```sentence``` containing files of lists, the auto-read functionality of YeetWords will place the contents into a catalog called wfolder (for the contents of the folder starting with ```word```) and another called sfolder (for contents of the folder starting with ```sentence```). So these are built-in catalog variable names that you can use at any time 'for free', i.e. without having to declare them with an ASSIGN statement. The name of each list within the catalog corresponds to that filename in the folder, but without the .txt bit. There is a separate page about the auto-read functionality in the Wiki.

### Gens
A gen is a user-generated structure, and there may be multiple different of each one. Each gen has its own lists. A gen is used typically to create characters or cities. A gen can be thought of a little like a special type of catalog, although there are differences. You can learn more about gens in the Wiki entry for the GEN command.

## Program structure
The basic program structure is a series of commands which are executed. Of these, only the WRITE command will cause any data to be written to the output file. So no matter how many lines of YeetWords code you have written, if you don't use the WRITE command then you won't get any words in your output file.

### Basic commands and naming conventions
Each line in YeetWords code has this basic format:

```
COMMAND parameters
```

The commands and parameters (including variable names) are not case-sensitive, but for the sake of clarity I recommend uppercase commands and lowercase parameters. Each command has its own page of information in the Wiki.

### Loops and other nested items

Some commands occupy multiple lines, such as LOOP, GEN, and DESC. To indicate where these end, use an END command such as LOOPEND, GENEND, and DESCEND, or the generic END.

**Important note:** The variety of different END-style commands are provided as a convenience to the user. They are actually considered interchangeable by YeetWords. So you could use a LOOPEND command to end a GEN, if you prefer. Or you can just use END every time you wish to close any nested item. The reason for the different commands is simply for readability from the user point of view.

### Variable names
All variable names are case-insensitive. 

There are some variables whose names can contain only alphanumeric characters. These variables are the ones that are to be used for word substitutions. This is because word replacement codes, such as ```_ADJECTIVE_``` must contain only alphabet and number characters between underscores. Since word replacement codes *must* match the variable name of the corresponding word list, this means that lists for word replacement must be named only in alphanumeric characters. In addition to these word lists, this rule will also apply to gens and their items.

You have a lot more freedom in naming sentences, descs, and words that are not to be used for word replacement. In those cases, you can also include most special characters in your variable name (but not spaces or periods, and not quotes at both ends). If I have time I will try to go through my code to determine if there are any further restrictions on this. Desc names will not collide with other user variable names since they occupy a different space, so you may name a desc the same name as a list variable.

Variable names for lists inside a gen have this format: ```genname.listname```. If desiring the active gen as a whole, the variable name would be ```genname```.

**The bottom line:** If you are a beginner, to be as safe as possible, just stick with alphanumeric variable names.

### String literals
String literals are used as a type of data for parameters, but no user data is stored purely as a string literal. String literals are typically inserted into or removed from lists. A string literal has to be surrounded with quotes to indicate it is a string literal and not a variable. Whatever you have inside the quotes is up to you, including nested quotes:

```
ASSIGNLIST mysentence = ""I can't find my _ITEM_", _PERSON.HESHE_ said"
```
The above is a valid string literal. **One limitation:** you cannot use + or - with a space on each side within in a string literal, but you can do that inside a word file or sentence file.

> **Behind-the-scenes info:** This is because I'm splitting on ```" + "``` and ```" - "``` (without the quotes) in ASSIGN commands. This has the corollary that you cannot use a plus sign or minus sign with a space on each side within a string literal in an ASSIGN command. You *can* use a hyphen since it has no space on either side, e.g. "well-being". If you wish to use " + " or " - " within a sentence (whether or not the sentence contains nested quotes), you can certainly do it within a sentence file or word file with no repercussions.

### Comments
Comments are on a line-by-line basis; you cannot comment out part of a line. To comment, simply precede the line with the \# character:

```
# This is a comment
```

### White space
Extra white space is fine; if you want to leave a blank line that is OK. If you want to leave extra spaces between parameters and/or commands, that is also OK. 

However, note that insufficient white space is a problem, for example the various ASSIGN commands require a space on both sides of a + or - sign. Without it, you will either wind up with unexpected results, or more likely, the program will halt with an error message.

## Error messages and warnings
### Errors
YeetWords has its own error reporting system. It will give you a reason for the error, with your program's line number where the error happened. The error message will also show you what command it was. Certain error messages may optionally further tell you what was expected by the program and what you put instead. 

NotePad and similar apps show you at the bottom what line your cursor is on, so the information given by the YeetWords error reporting system should be able to help you find where in your code the problem occurred.

An error will automatically cause the program to halt at the point where the error was encountered.

The program should not drop out into the Ruby interpreter (if that is the case, it would be basically look like a program halt with several lines of confusing-looking info where each line is NOT preceeded by a Y|), but if it does, please raise an issue on the repo with as much info as possible, and/or contact me at veranote@tutanota.com

***  

**Here is an example of the normal YeetWords error handling system:**  
This is a normal response to an error:

![YeetWords error handling system](https://github.com/verachell/Documentation-Images/blob/3ce4e5e57a804228802c8b2c7b29ff89de6c37dc/yeetwords-images/YeetWords-error-report-example_500.jpg)

***  
**You should NOT drop out into the Ruby interpreter like this - if you do, please contact me!**  
Send as much info as possible - raise an issue on the repo or email veranote@tutanota.com

![Dropping out into the Ruby interpreter](https://github.com/verachell/Documentation-Images/blob/3ce4e5e57a804228802c8b2c7b29ff89de6c37dc/yeetwords-images/Ruby-interpreter-example_500.jpg)

***  


### Warnings
YeetWords warnings come in two flavors: mild and severe, and contain similar information as error messages (line number, etc), but will not halt the program. 

It is well worth heeding severe warnings; the most common of these is in the WRITE command where no word can be found to substitute for a word substition code. In that situation, it will use the word SOMETHING to replace with, and this will not look good in your story. The most common causes/fixes for this are: your word substitution code and your word list variable name do not match - possibly a spelling mistake, OR omitting to add that word list variable into the word catalog used in the WRITE command.

> ### Behind-the-scenes info [ignore this unless you are interested in how it works]
> Before execution of commands, YeetWords converts the user program into a nested array to reflect nested structures. For example, consider the following code:
> 
> 
>> WRITE sfolder wfolder 10
> 
>> LOOP 6
> 
>> NEWCHAPTER
> 
>> LOOP 8
> 
>> SHIFT person
> 
>> WRITE sfolder wfolder 5
> 
>> LOOPEND
> 
>> LOOPEND
> 
>> WRITE sfolder wfolder
> 
> This would get translated into a nested structure a bit like this:
>
> [WRITE sfolder wfolder 10 [LOOP 6, NEWCHAPTER [LOOP 8, SHIFT person, WRITE sfolder wfolder 5, LOOPEND] LOOPEND] WRITE sfolder wfolder]
>
> In reality, the resultant nested structure stores not only the command but also the line number for error reporting purposes. For the sake of clarity the line number was omitted in this example, as were quotation marks surrounding each line (each line is really a string). I've shown the program structure as an array here, but it's really an array of hash, with :linenum and :comline as the keys.

