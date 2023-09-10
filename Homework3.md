# Instructions

Complete the tasks below in **main.py**. All work must be done individually.

**NOTE:** Remember to test your code before submitting!

There are unit tests to run for each homework. To make it automated, each unit test looks for the exact output expected for each task. Makes sure all unit tests pass before submitting your homework.

#

## Your Tasks

### Task 1: Sum List

**Instructions:**
In **main.py** the following list is already defined:

     all_numbers = [1, 1, 2, 3, 5, 8, 13, 21, 34, 55]

Write some code that loops through the list and outputs the total sum of every number in the list. The output should be:

    Total sum is: 143

#

### Task 2: RSVP Names

**Instructions:**
Write code that does the following:
* Get as input, the number of people in the party.
* Use a *For Loop* to ask for each person's name (as input) and store each name in a list.
* Loop through the list of names and print them out.

An example sequence of inputs:

    How many people in your party? 3
    Enter name: Frodo
    Enter name: Gandalf
    Enter name: Gollum
    The following are registered to attend:
    Frodo
    Gandalf
    Gollum

* If the list is empty (0 party members), then print the following:


    How many people in your party? 0
    No one is registered.

#

### Task 3: Print If Greater Than 100

**Instructions:**
Write code that does the following:
* Get as input, the amount of numbers to input.
* Use a *For Loop* to to ask for each number (as input) and store each number in a list.
* Loop through the list of numbers and only print the numbers greater than 100.

An example sequence of inputs:

    How many numbers? 4
    Enter a number: -57
    Enter a number: 103
    Enter a number: 42
    Enter a number: 5323
    103
    5323

* If *ALL* numbers in the list are less than 100, or the list is empty, then print:


    How many numbers? 4
    Enter a number: -57
    Enter a number: 99
    Enter a number: 42
    Enter a number: 23
    All numbers are less than 100!

* **Hint:** When looping through each number to print (if over 100), use a boolean variable to keep track of whether or not you encountered at least one number greater than 100.

#

### Task 4: How Many Handshakes?

**Instructions:**
Get as input the number of people in the room. Then use a *For Loop* to calculate how many total handshakes would happen if each person shook everyone else's hand exactly once.

Example Execution:

    How many people in the room? 4
    6 total handshakes.

* **Hint:** Start small. Figure out how many handshakes with just 2 people, then 3, then 4. Do you see a pattern? Can you apply that pattern using a For Loop?

#

### Task 5: Find All The 'E's!

**Instructions:**
Write code that does the following:
* Gets a sentence or phrase as input.
* Use a *For Loop* to loop through each character in the string and count how many times *'e'* (or *'E'*) appears. It should not be case sensitive.
* Use a list to store the *index* of each *'e'* in the string.
* Print the number of e's found.
* Print the list of indexes where e's are found in the string.

Example Execution:

    Enter a sentence or phrase: Hello Erin! I really enjoy Pie.
    Found 'e' 5 times!
    Indexes are: [1, 6, 15, 21, 29]

Notice how the letter 'e' appears 5 times in the sentence (case insensitive)? Also notice that the list of indexes are for the input string. For example, index 1 refers to the second character in the input string, which is the first occurrence of the letter 'e'.

Another Example:

    Enter a sentence or phrase: Not today I think.
    Found 'e' 0 times!
    Indexes are: []

**Hints:**
* When looping through each character in the input string, you need to do so in a way that gives you the current index of the character you are considering. Perhaps something like *range* used with *len*.
* Remember, this is case-insensitive. It should work for both lowercase ('e') and uppercase ('E').
