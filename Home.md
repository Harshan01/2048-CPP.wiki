Welcome to the 2048-CPP wiki!

Below is the plan  
1)main function initializes an instance of `Game`.  
2)Game has an object of class `Grid`(the displaying part of the program)
 	-Grid has  
3)Game has a matrix depicting the data of the game and an integer for score.  
4)The constructor of game calls run() which runs indefinitely till the game gets over.  
 ->run() waits always for input as( <-, ->, ^, \/ , save, exit , load etc) long as game is running.  
 -> and calls evaluate() to evaluate the input and make necessary changes in the matrix.  
 -> and then updates the object of Grid. and fires Grid::paint()  
-------------------------------------------------------------------------------------------------
    