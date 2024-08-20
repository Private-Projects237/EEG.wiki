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

## 3. Structures

```
% Creating a structure
student.name = 'John Doe';
student.age = 21;
student.grades = [90, 85, 92];

% Accessing structure fields
name = student.name;
grades = student.grades;

% Modifying structure fields
student.age = 22;

% Creating an array of structures
students(1) = struct('name', 'John Doe', 'age', 21, 'grades', [90, 85, 92]);
students(2) = struct('name', 'Jane Smith', 'age', 23, 'grades', [88, 91, 79]);

% Accessing array of structures
second_student_name = students(2).name;
```
These function to a list and data frame hybrid. They look like data frame because an object is created that has variables that are filled with values. What make them list like is the elements inside these variables do not have to be the same length. For example, the struct 'student' has three variables (called fields) of which two have one element each and one has three elements. 

Additionally, we can stack structs on top of other structs if they seem to have the same name. This seems to be another way of nesting data.

 WorkSpace | 1x1 Struct     | 1x2 Struct
:-------------------------:|:-------------------------:|:-------------------------:|
![Structures_WorkSpace](https://github.com/user-attachments/assets/74809b9a-6361-48f7-85ec-c8d4c5f007f6) | ![Structures_Student](https://github.com/user-attachments/assets/358e0873-d9bc-4e21-9e63-97623cad0b1d) | ![Structures_Students](https://github.com/user-attachments/assets/131eb6b3-b7a5-41a6-b63f-4a2e0db8a36b)

## 4. Table

```
% Creating a table
names = {'Alice', 'Bob', 'Charlie'};
ages = [23, 25, 22];
heights = [65, 70, 68];

% Combine into a table
T = table(names', ages', heights', 'VariableNames', {'Name', 'Age', 'Height'});

% Accessing table data
firstRow = T(1, :);  % Accessing the first row
```
This is the closest data structure to a tibble in MATLAB. Tables are comprised of rows and columns and the columns are all named. Each row represents data from the same person or entity. 


 WorkSpace  | Table      | Table (first row)
:-------------------------:|:-------------------------:|:-------------------------:|
 ![Table_WorkSpace](https://github.com/user-attachments/assets/5e3d5ce7-b718-4f1c-a2c7-0b2e6940d1b0) | ![Table_Table](https://github.com/user-attachments/assets/6eeafbc3-f5eb-4dcc-91ba-b0a95ea4de8d) | ![Table_firstRow](https://github.com/user-attachments/assets/a251a842-8e76-4bac-ba0e-7446b1649634)

## 5. three-dimensional array (3D array)

```
% Create segmented EEG data (5 segments) with 32 channels
EEG = rand(32, 100, 5);

% Extract a value
value = EEG(5, 50, 2);

% Extract all information from the first segment
firstSegment = EEG(:, :, 1);

% Extract all information from the first 16 channels in the first segment
firstSegment16Channels = EEG(1:16,:,1);
```

 WorkSpace | 3D array     | 
:-------------------------:|:-------------------------:|
![3D_WorkSpace](https://github.com/user-attachments/assets/bf57607a-5984-4fa5-9c9a-709ec80f92a6) | ![3D_InsideObject](https://github.com/user-attachments/assets/ecfb4bb6-8b9f-4c54-b61e-cc3469247909)

Here is a visualization of what the data looks like while segmented. The x-axis represents time, so it will be equal to the sampling rate * the seconds of the segment length. The y-axis will represent the channels present in the data. The values inside the 2-dimensional segment represents the amplitudes of the complex EEG signals. The z-axis represents a whole segment. 

![3 dimensional array](https://github.com/user-attachments/assets/d7755c39-f157-4465-a1a8-b975d4be8635)

