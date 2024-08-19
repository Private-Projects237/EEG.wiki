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
This is how your workspace looks like when the lines above are run. Notice this only involves numeric values. The numbers inside of the `[ ]` brackets and the relationship between commas and semicolons inform you how the numbers are laid out. Commas ',' are used to denote numbers that follow each other as a vector, which is displayed horizontally or like a single row. Semicolons on the other hand structure the numbers vertically, creating a column. Mixtures of commas and semicolons can create a matrix of numbers with multiple rows and columns, all creating a square or rectangular data structure.

What the inside of each of these objects looks like! Notice each has a grid next to it give you information about the dimensions, it is called a double. 


 WorkSpace | Numeric Data Structures     | 
:-------------------------:|:-------------------------:|
![NumericArray_WorkSpace](https://github.com/user-attachments/assets/688dd67e-4576-4fd5-94e0-85ad196bc61e) |  ![NumericArray_rowVector](https://github.com/user-attachments/assets/9a1d63a0-b254-4921-91fb-89df22f033be)
![NumericArray_ColVector](https://github.com/user-attachments/assets/f2bbff31-a24f-46ef-9042-1211a6862998) | ![NumericArray_Matrix](https://github.com/user-attachments/assets/388d29e5-e95d-4459-893a-c3c5e5383695)

## 2. Cell Arrays

```
% Creating a cell array
cell_array = {'Hello', 42, [1,2,3;4,5,6], {'Nested', 'Cell'}};

% Accessing cell contents
first_cell = cell_array{1}; % Returns 'Hello'
nested_cell = cell_array{4}{2}; % Returns 'Cell'

% Modifying cell contents
cell_array{2} = 100;

% Adding a new cell
cell_array{5} = pi;

```

Cell arrays essentially function the same way lists do in R. A cell array (object) can be created to represent a row where each element can hold a different type and size of data. For example, the cell array above creates a character value, followed by a numeric value, followed by a matrix, and ending with another cell array. Cell arrays are constructed by using the `{ }` brackets. Additionally, we can change elements in the cell array and also extend it. Since cell arrays function as lists, we can put a cell array inside an element of another cell array as we have done above.  

 WorkSpace | Cell Array Structure     | 
:-------------------------:|:-------------------------:|
![CellArray_WorkSpace](https://github.com/user-attachments/assets/0bb770b8-fd26-4bb6-8a69-a051a71fa8d7) | ![CellArray_CellArray](https://github.com/user-attachments/assets/f67a2049-a63e-456f-a1c8-bbf40b25c857)






