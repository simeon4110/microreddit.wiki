**Note:** This is a copy / pasted guide I wrote a while ago and use often, not all of it is applicable.

## General Guidelines:

1) **Four spaces, not tabs; never, EVER, tabs.**

2) **Variable names**: I'm not sure about this, I've been doing camelCase like the methods, we should probably just
go with this? (Josh)

3) Below I say we should use x and y coordinates. I switched to row and col (row = y, col = x) which is backwards from x and y; sorry (Josh). Please use the row col notation from now on. 

4) Simple is **always** better than complicated.

5) Getter methods that return boolean values should be named isSomething, rather than getSomething. It looks nicer when you write a expression.

    ### Example:

    ```java
    if (isValid) { // Good :)
    }
    ```
    
    Makes more sense semantically than:
    
    ```java
    if (getValid) { // Bad :(
    }
    ```

5) Don't annotate getter and setter methods. You can--if you so desire--code them into single lines. 

    ### Example:

    ```java
    public int getSomething() { return this.something; }
    ```
    **Note:** the spaces separating the statement from the braces. **The TA has confirmed this is okay.**

## Variable Assignment Rules:

1) If the variable is only used in private methods, do not create an instance variable.

2) If the variable is a constant use the final tag (I hate the ALLCAPS thing, but if the TA wants ALLCAPS we'll do all caps.)

### Example:

**Note:** elements not explored in this example are explored in subsequent examples below.

```java
import java.util.Arrays;

/**
 * Class Owner: Josh
 *
 * This class is used to generate and store the board object. An obstacle map is automatically generated upon
 * instantiating a member of this class. Calls must include a valid frame width and height in units of 25x25 pixel
 * blocks, a valid difficulty, and at least one valid player object.
 */
public class Board {
    private int rows;
    private int columns;
    private int difficulty;
    private char[][] board;
    private ObstacleMap obstacleMap;
    private Player playerOne;
    private Player playerTwo;

    /**
     * Constructor creates a single player board.
     *
     * @param setRows       desired number of rows.
     * @param setColumns    desired number of columns.
     * @param setDifficulty desired difficulty (0 = easy; 1 = medium; 2 = hard)
     * @param setPlayer     the player.
     */
    public Board(int setRows, int setColumns, int setDifficulty, Player setPlayer) {
        this.rows = setRows;
        this.columns = setColumns;
        this.difficulty = setDifficulty;
        this.board = new char[rows][columns];
        this.obstacleMap = new ObstacleMap(this.rows, this.columns, this.difficulty);
        this.playerOne = setPlayer;
    
    }

    public static void main(String[] args) {
        final int rows = 50;
        final int cols = 75;
    
    }

}
```

### Main Points: 

1) Split up your instance variable initializations into 3 (loose) groups:
    * The first group is your getable/setable instance vars.
    * The second group is your data structures (in this case the char[][] represents the data structure.)
    * The third group is any related objects that *need* to be tracked in the parent class. (i.e. in this case, the player 
is tracked *on* the board, so the player object is tracked from the Board class.)

2) Method vars **are not** instance vars. Declare them in the method. A good goal is to have the **least** amount of instance vars you can get away with--a good rule is to only declare instance vars when something can be *changed* via an external call to the class.

3) Constructors are all grouped up at the top, and the constructor's code body must **first** deal with all the setting / getting of instance vars. (Note: you will notice that the constructor orders the vars in the same order as the class initialization.) 

4) The main method goes **before** the other methods and **after** the constructors.

5) Quick note about tool classes (i.e. classes that contain only tool methods for testing or preforming tasks, like the UserInput class.) It is TERRIBLY bad form to use instance variables in these types of classes. All variables should be local, and all methods should (for the 99% case) be static. 

## Classes:

**Names:** CapWords

```java
/**
 * Class owner: <your name>
 *
 * // Explain what the class IS not what it DOES. You explain what it does in the constructors and methods.
 */
public class NewClass {
    int varOne;
    Boolean varTwo;

    public void main(String[] args) {
    }

    /**
     * <optional explanation.>
     *
     * @param setVarOne sets varOne.
     * @param setVarTwo sets varTwo.
     */
    public int NewClass(int setVarOne, Boolean setVarTwo) {
        // Do stuff, no space at the top.
  
        return 0;
    }
     // note this return.
}
```

### Main points: 

* Add your name as the class owner to the top of every class you own.
* Note this extra return on the trailing close? It's important, always add an extra return. Then, you'll find it a lot easier to dig yourself out of a mis-matched brace '{' issue.
* Note the single blank line between the methods.
* Note there is **no** space between the class declaration and the instance vars.
* Always put a blank line **before** a return statement, never **after**.
* Do **not** document the main function unless it does something unrelated to testing. The only time this will be the case (in our project) is the main loop / initial frame. Otherwise, **none** of the classes need main functions (this doesn't mean you shouldn't create them for testing, just that we don't need them in general.) Also, main functions always go at the top, after the constructor methods.
* Again, method docstrings (javadocs) tell a programmer what a method **does** not how it works. If you need to explain how a method works, you're writing shit code and should try again. How a method **works** should be obvious to anyone that can write code.

Basically, just use the skeletons already set up for the class to model your classes. The only thing I (Josh) care about
is the spaces between the ) and { and the { must always be on the same line as the declaration.

## Methods:

**Names:** camelCase

```java
    /**
     * <optional explanation goes here.>
     *
     * @param variableOne is variable one.
     * @param variableTwo is variable two.
     **/
    public void newMethod(int variableOne, Boolean variableTwo) {
        // code goes here.
    }
```

### Main points:

* I like the prof's rule about return statements, limit them to one per method (this has the added benefit of making you a better programmer by forcing you to think in terms of objects rather than procedures.)
* There is a space between the ) and { at the end of the declaration.
* There is **always** a return at the end of the declaration.
* The docstring (javadoc) goes ABOVE the method, and the name of the method should tell you everything you need to know about what it does. If you need to provide an explanation do it in 10 words or less.
* In line comments should go beside the thing being explained.

    ### Example:

    ```java
    Boolean iSuck = true; // I need this note because I'm a bad programmer.
    ```


## Todo's and Issues:

1) **Don't edit someone else's class without their explicit permission.** Create an issue (see link in the nav bar above) explaining:
    * What the class **should do**, i.e. what you expect the code to do.
    * What **actually happens**, i.e. what the code actually does.
    * *Optionally,* you may provide a suggested implementation to aid the class owner. 

**9/10 times these kinds of problems occur, you can create a dummy method and code *around* what you need done.** **DO NOT COMMIT YOUR DUMMY CLASSES OR METHODS TO THE REPO; KEEP THEM LOCAL, DO NOT ADD THEM TO GIT.** If you want a step-by-step walk-thru of how to do this, I (Josh) am more than willing to do so via TeamViewer, in person, and/or via telepathic commune on the astral plane. 

### Example:

```java
/**
 * DUMMY CLASS
 * :TODO: Remove this class ASAP.
 */
public class Player {
    boolean isAlwaysFalse = false;

    /**
     * Always returns false.
     */
    public boolean returnFalse() {
        return false; // :TODO: remove this.
    }

}
```

**Note:** remember to *remove* your dummy class when the real implementation is completed by the class owner, if you're having merge, push, or pull issues STOP and call Josh (Samorel) on discord. Please don't fuck the repo's head, I hate having to revert repos on GitHub, it's a total nightmare.

2) **Add :TODO: tags to your code** so you don't forget things and accidentally commit garbage to the repo for the rest of your team to decipher. Look at the example above to see how they work. If you're using IntelliJ (probably eclipse as well) you can set up your environment so that every time you try and commit, it scans for :TODO: tags and **warns you to deal with them before you commit. This is a very powerful feature, and prevents hard to track issues from getting into the production (well, the only) code base.** :TODO: tags **must** be added in comment blocks / inline comments (I know, this seems obvious, but for some reason people always fuck it up.)

## Custom iterators:

Use 'i' as your iterator variable **only** when iterating over a known-limit counter int. 

### Example:

```java
for (int i = 0; i <= 4; i++) {
    // do something
}
```
If you need more vars, use j, k. You will see many similar loops in the Board and ObstacleMap classes. 

### Example:

```java
for (int i = 0; i <= 4; i++) {
    for (int j = 0; j <= 4; j++) {
        // do something
    }
}
```

**NOTE:** This depends also on the TA's preferences.

### Otherwise:

```java    
rowNumber = 4

for (int row = 0; row <= rowNumber; row++) {
    // do something.
}
```
In other words, instantiate your counter variable as what you are counting; only use i when you're counting an one-off int primitive. 

**Please note:** the spaces between the opening 'for' and '(', and the closing ')' and opening '{'. If you use IntelliJ, pressing ctrl-alt-i will auto-space all your code following these rules automatically (fuck eclipse :P). As an added bonus, using ctrl-alt-L will reformat your whole class (properly ordering things) to the format set-up in your settings (ctrl-alt-S). 

### Don't do this:

```java
for (int i=1; i<=0; i++) {
}
```

Add the spaces, this looks like shit.

## Things people get bitchy about:

1) Lines longer than 120 chars. Keep your statements/expressions shorter than this, or carry them over. 

### Example:

```java
if (this == that
    && this + that = this&that
    || this / that = nothing) {
        //do something
}
```
Just make sure you put the main operators at the beginning of each line (in this case the && and || operators.) And you double tab the actual code body. Also, "if (" is 4 chars, so it makes the code block look nice.

2) Overly nested loops. If you're going 3 or 4 layers deep, make sure you're not making life too hard for yourself.