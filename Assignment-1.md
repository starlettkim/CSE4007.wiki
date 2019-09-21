# Run

## Development Environment
```
java 12.0.2 2019-07-16  
Java(TM) SE Runtime Environment (build 12.0.2+10)
MacOS Catalina 10.15 Beta (19A558d)
```

## Compile and Run
```bash
~/assignment1$ make
~/assignment1$ java -cp out NQueenSolver . 5
~/assignment1$ cat result5.txt
~/assignment1$ make clean
```

# Implementation

## class NQueenSolver

### runNQueenSolvers()
Run `NQueenSolverInterface` objects and write results on `outfile`.  
***@param solvers*** Array of NQueenSolverInterface objects.  
***@param N*** Size of the chess board.  
***@throws IOException*** On output error.  