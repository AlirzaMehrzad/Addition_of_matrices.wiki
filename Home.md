# Welcome to the Addition_of_matrices wiki!  

***
Purpose: Implement matrix addition on a gpu using cuda Compile: nvcc -o AdditionOfMatrices AdditionOfMatrices.cu  

Run: ./AdditionOfMatrices <10> <10> m is the number of rows n is the number of columns.    

> Notes:    

1. CUDA is installed on all of the machines in HR 530, HR 235, and and LS G12    

2. If you get something like "nvcc: command not found" when you try to compile your program.Type the following command : $ export PATH=/usr/local/cuda/bin:$PATH