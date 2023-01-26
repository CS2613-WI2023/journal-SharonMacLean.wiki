# Syntax & Semantics

## Syntax:
Python uses the following syntax: 

1. new line to separate statements (v.s. other languages commonly use semi-colons)
```
x = 4
y = 5
```
2. colons and line indentation to group multiple statements into a code block (other languages commonly use braces)
``` 
if x > 3:
    print()
    x = 0
```

## Semantics:



# Data Structures & Libraries

## Data Structures:

### Lists:

Lists are an ordered data structure that can hold zero or multiple items. A list can contain another list as one of it's items. The contents of a list can be changed after initialization. Since a list is ordered, the list items can be accessed by their index. The items do not have to be unique and do not have to be the same type.

The index begins at 0.

List initialization:
```
empty_list = []
list = [4, car, "test"]   # list can hold items of various types
```

The length of a list can be found as follows:
```
print(len(list))  # displays 3
```

Many built in functions are available, such as the following:
```
list.sort(list)       # sorts the list items
list.append(item)     # adds item to end of list
list.insert(i, item)  # adds item to specific position in the list
```

Lists can easily be used to implement stacks and queues through the built-in functions (ex. append(), pop(), etc)

References:
[Python Docs - Lists](https://docs.python.org/3/tutorial/datastructures.html#)
[W3Schools - Lists](https://www.w3schools.com/python/python_lists.asp)

### Tuples:

Tuples are an ordered data structure that can hold zero or multiple items. The contents of a tuple CANNOT be changed after initialization (immutable). Since a tuple is ordered, the tuple items can be accessed by their index. The items do not have to be unique and do not have to be the same type.

The index begins at 0.

```
tuple = (4, "apple", "banana")
print(tuple[1])      # displays "apple"
```

References:
[W3Schools - Tuples](https://www.w3schools.com/python/python_tuples.asp)

### Dictionaries: 

The dictionary data structure stores data as a value paired with a _unique_ key. 

The values in a dictionary are changeable. The values in one dictionary can be different data types.

To create an empty dictionary:
```
dict = {}    # empty dictionary
```

To initialize a dictionary with items:
```
dict = {
   "cat": "Mowgli",
   "year": 1975
   "costs": [1,2,3,4,5]
}
```

The unique key is used to access the desired value.
```
if "cat" in dict:        # check if cat key exists in dictionary before attempting access, otherwise an exception will be thrown
    print(dict["cat"])   # displays Mowgli
```

The items() method can be used to retrieve a list version of the dictionary. The list contains the key-value pairs as tuples.
```
items = dict.items()   # [('cat', 'Mowgli'), ('year', 1975), ('costs', [1,2,3,4,5])]
```

All of the dictionary key-value pairs can then be iterated over since .items() returns a list.
```
for item in dict.items():
    # do something with dictionary contents
```

References:
[W3Schools - Dictionaries](https://www.w3schools.com/python/python_dictionaries.asp)

## Libraries:
### csv library:

The csv library provides support for reading and writing to csv files.

**Reading:** 

To read from a csv file, open the desired file in read mode. 
Create a csvreader object by calling the csv.reader() method with the file object as the input. The csvreader object enables easily access the populated rows in the file, through use of next() or a for loop iterator.

```
file = open(filename, 'r')       # open in read mode
csvreader = csv.reader(csvfile)  # create csv reader object
header = next(csvreader)         # access first row in csv file

for row in csvreader:            # iterate through all rows in csv file
    print(row)
```

**Writing:**

To write to a csv file, open the desired file in write mode.
Create a csvwriter object (similar to the above case). 1-dimensional lists can then be written to the csv file by calling writerow() and passing the list as input. 2-dimensional lists can be written to the csv file by calling writerows().

```
file = open(filename, 'w')          # open in write code
csvreader = csv.writer(csvfile)     # create csv writer object
csvwriter.writerow([1,2,3,4])       # write 1D array to csv file
csvwriter.writerows([[1,2,3,4],[5,6,7,8],[9,10,11,12]])   # write 2D array to csv file
```

Reference: [GeeksForGeeks - Python csv files](https://www.geeksforgeeks.org/working-csv-files-python/)

# Supported Paradigms

## Programming Paradigm:

Python supports the following paradigms:
1. Procedural
2. Object Oriented       
* Single inheritance and multiple inheritance are supported. In addition, every variable in python is an object.
3. Functional


## Types:

Python does have types. It is dynamically typed and strongly typed. 

* Dynamically typed: The programmer does not need to declare a type when creating a variable. The variable type is determined at run time by the type of the value assigned to it. The variable type can also change.
* Strongly typed: Operations can only be performed on certain variable types. 

## Passing variables:
Python passes by reference. The passed object reflects changes if it is a mutable object.

### References: 

[Future Learn - Python typing](https://www.futurelearn.com/info/courses/python-in-hpc/0/steps/65121#:~:text=Python%20is%20both%20a%20strongly,is%20determined%20only%20during%20runtime.)

[Towards Data Science - Python Inheritance](https://towardsdatascience.com/understand-inheritance-in-python-74f8e3025f3c)

[Tutorials Teacher - Pass by Reference](https://www.tutorialsteacher.com/articles/how-to-pass-value-by-reference-in-python)

# Under-the-hood