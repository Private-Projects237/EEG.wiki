# Overview

To be more familiarized with different types of data structures in MATLAB.

## 1. Numeric Arrays

```
% Creating a row vector
row_vector = [1, 2, 3, 4, 5];

% Creating a column vector
col_vector = [1; 2; 3; 4; 5];

% Creating a 3x3 matrix
matrix = [1, 2, 3; 4, 5, 6; 7, 8, 9];

% Accessing elements
element = matrix(2,3); % Retrieves the element in the 2nd row, 3rd column

% Performing operations
sum_vector = row_vector + 10; % Adds 10 to each element
transpose_matrix = matrix'; % Transposes the matrix
```
This is how your workspace looks like when the lines above are run. Notice this only involves numeric values. The numbers inside of the brackets and the relationship between commas and semicolons inform you how the numbers are laid out. Commas ',' are used to denote numbers that follow each other as a vector, which is displayed horizontally or like a single row. Semicolons on the other hand structure the numbers vertically, creating a column. Mixtures of commas and semicolons can create a matrix of numbers with multiple rows and columns, all creating a square or rectangular data structure.

![NumericArray_WorkSpace](https://github.com/user-attachments/assets/688dd67e-4576-4fd5-94e0-85ad196bc61e)

What the inside of each of these objects looks like! Notice each has a grid next to it give you information about the dimensions, it is called a double. 

![NumericArray_rowVector](https://github.com/user-attachments/assets/9a1d63a0-b254-4921-91fb-89df22f033be)

![NumericArray_ColVector](https://github.com/user-attachments/assets/f2bbff31-a24f-46ef-9042-1211a6862998)

![NumericArray_Matrix](https://github.com/user-attachments/assets/388d29e5-e95d-4459-893a-c3c5e5383695)
