The LOOP command allows the repeating of sections of your YeetWords code. It consists of a start line beginning with LOOP and some optional parameters, then as many or as few lines of YeetWords code as you like, and ends with one of the end-style commands, for example LOOPEND, GENEND, DESCEND, or END. Everything in between these commands is repeated until the end condition occurs (this will be explained in a moment). Nested loops are allowed.

## Start line syntax for a LOOP command
LOOP *optional-amount*

The LOOP command takes at most one parameter *optional-amount*, which must be either:


- a number 0 or greater (e.g. 3) or

- a numeric range 0 or greater (e.g. 1--5) or

- a desired number of words, expressed by a 0 or greater number and W (e.g. 1000W) or

- a desired range of words 0 or greater (e.g. 500W--2000W)

If no parameter is specified, it defaults to 1 (i.e. ```LOOP``` is the same as ```LOOP 1```)

### How the LOOP parameter works
#### Numeric parameters
If the loop parameter is a number, then everything inside the LOOP and its corresponding END-style statement will be carried out that number times. For example, LOOP 5 means the commands inside the loop will be carried out 5 times. If the number is 0, then the loop is not triggered (of course, this also means any nested loops inside that loop, even if non-zero, will not be triggered either).

If the loop parameter is a numeric range, a random number is chosen within that range (including the numbers specified). Then everything inside the LOOP and its corresponding END-style statement will be carried out that number times. For example, in the case of LOOP 3--8, a random number will be chosen between 3 and 8, and everything inside the loop will be carried out that number of times. This is a good way to allow some variation between paragraph sizes.

#### Word parameters
If the loop parameter is a number of words, then everything inside that loop will repeat until that number of additional words is reached. At the time that YeetWords encounters the loop, it calculates how many words are in the story so far. It will then add on your requested number of words to the target. If your story has not yet reached that number of words, it will carry out the commands inside the loop, and will keep repeating that until it has reached your target number of words. For example, suppose your story is at 1000 words so far, and you create a loop LOOP 600W. The loop's target value is now 1600 words, so the loop will go as many times as needed until your story is at least 1600 words. 0W simply means zero words, which means the loop will not be executed because your story has reached already its desired target (= words so far plus zero).

If a word range is specified, first a random number of words within that range is chosen, and then if your story has not yet reached that number of words, it will carry out the commands inside the loop, and will keep repeating that until it has reached your target number of words. This is another way to allow some variation in what you're writing. Your range may include zero words, in which case it would mean there is a small chance of not entering the loop.

#### Tip
You can use the ability to have a zero value parameter to introduce some randomness over whether the loop is entered or not. For example, LOOP 0--1 has a 1 in 2 chance of not doing the loop. This is ideal when you want something to sometimes occur but not every time. However, LOOP 0W--999W only has a 1 in 1000 chance of not executing the loop.

## Examples
```
LOOP 1000W--3000W
NEWPARA
WRITE sfolder wfolder 10
LOOPEND
```

```
LOOP 5
WRITE sfolder wfolder 20
SHIFT character
LOOPEND
```
## Related commands
DESC, WRITE