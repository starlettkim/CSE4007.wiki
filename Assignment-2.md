# Run

## Development Environment
```
javac 12.0.2
java 12.0.2 2019-07-16
Java(TM) SE Runtime Environment (build 12.0.2+10)
MacOS Catalina 10.15 Beta (19A582a)
```

## Compile and Run
```bash
~/assignment1$ make
~/assignment1$ java -cp out Assignment2 7 .
~/assignment1$ cat result7.txt
```

# Implementation

## Assignment2
```java
public class Assignment2
```
Solves Assignment2

### main()
```java
public static void main(String[] args)
```
Main function. Find a solution of N-Queens problem and write result on file.  
***@param args*** `args[0]` is parameter N of N-queens problem, and `args[1]` is absolute path of output file.

## NQueenState
Represents a board state of N-Queens problem.

## NQueenSolver
```java
class NQueenSolver
```

### run
```java
@Nullable NQueenState run(int boardSize)
```
Solves N-Queens problem and returns a solution which is firstly found.  
***@param boardSize*** Size of the board.  
***@return*** If solution is found, return a NQueenState object describes the state of board. Otherwise, return null.

### getBestNextState
```java
@NotNull private NQueenState getBestNextState(NQueenState currentState)
```
Get best next state of given board.  
***@param currentState*** Current state.  
***@return*** Next state that minimizes the value of `getLoss`.

### getLoss
```java
private float getLoss(NQueenState state)
```
Get loss of the state.  
This version of implementation uses naive implementation,
which is counting the number of violations of N-queens rule.  
***@param state*** The board state.  
***@return*** Loss of `state`.  