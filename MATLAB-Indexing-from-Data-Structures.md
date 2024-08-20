# Overview

To be more familiarized with different ways to extract information from different data structures in MATLAB.

# 1. Structures

### Creating a complex structure
```
% Define a struct with various fields
person(1).name = 'Alice';
person(1).age = 28;
person(1).scores.math = 95;
person(1).scores.english = 88;
person(1).friends = {'Bob', 'Charlie'};

person(2).name = 'David';
person(2).age = 34;
person(2).scores.math = 85;
person(2).scores.english = 92;
person(2).friends = {'Eve', 'Frank'};

```
![Complex_Structure](https://github.com/user-attachments/assets/8aa78dd4-6652-46eb-8ef9-79abac401a68)

### a. Indexing a struct

```
person(1)
```

### b. Indexing a field (variable) from a struct

```
person(1).name % Output: 'Alice'
```

### c. Indexing a field within a field (nested field)

```
person(2).scores.math % Output: 85
```

### d. Indexing all values within a 'string' or 'numeric' field

```
{person.name} % Output: {'Alice', 'David'}
[person.age] % Output: [28, 34]
```
### e. Indexing from logical notation

```
olderThan30 = person([person.age] > 30) % % Output: struct for 'David'
```

