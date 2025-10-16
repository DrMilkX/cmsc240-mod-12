# cmsc240-mod-12
Module #12 - Monster Mash

**DUE 10/19 @ 11:59pm**

## Instructions

### 3 Monster Class Files
Create 3 different monster classes (any monster of your choice) with an associated header and source file ([MONSTER].h and [MONSTER].cpp) that contain the following:
1. A private attribute called `name` that gives the monster's name
2. A private attribute called `monsterType` that denotes what kind of monster it is 
3. At least 1 additional private attribute of your choice; distinct for each monster (no repeats!)
4. A constructor method with a parameter for the monster's `name`. The `monsterType` value is set inside of the method. The additional attributes made from step 3 can be parameters like `name` or set manually in the method like `monsterType` -- your choice.
5. At least 1 public getter method that returns the value of one of the attributes
6. At least 1 public setter method that changes the value of one of the attributes (CANNOT be `name` or `monsterType`)
7. A public method called `monsterMash()` that takes in no parameters and that prints out `[name] the [monsterType] did the Monster Mash!`
    
### mash.cpp
Create a file alled `mash.cpp` file where the `int main()` function creates at least one instance of each type of your monster classes and calls `monsterMash` on each of them.


### Makefile
1. A target for each monster that compiles each of the monsters to an object (.o) file
2. A target called `mash` that compiles the object files with the `mash.cpp` file to an output executable program called `mash`
3. An `all` target that compiles everything
4. A `clean` target that deletes all of the object files and the `mash` executable program.

### README.md
1. Name, date, program description
2. Compiling instructions
3. Example Output from `mash` program


## Rubric

[6pt] - 3 Monster classes with header and source files and all attributes and methods specified (2pt for each class)

[2pt] - Makefile with targets to compile all monsters and the `mash.cpp` file

[1pt] - README.md file

[1pt] - `mash.cpp` file that creates an instance of each monster and calls monsterMash()

**10 points total**