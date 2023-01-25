## Syntax & Semantics

Python relies on line intention to identify code structure. 

## Data Structures & Libraries

### Data Structures:

### Libraries:
csv library:

The csv library provides support for reading and writing to csv files. Reference: [GeeksForGeeks - Python csv files](https://www.geeksforgeeks.org/working-csv-files-python/)

Reading: 

To read from a csv file, open the desired file in read mode. 
Create a csvreader object by calling the csv.reader() method with the file object as the input. The csvreader object enables easily access the populated rows in the file, through use of next() or a for loop iterator.

```
file = open(filename, 'r')       # open in read mode
csvreader = csv.reader(csvfile)  # create csv reader object
header = next(csvreader)         # access first row in csv file

for row in csvreader:            # iterate through all rows in csv file
    print(row)
```

Writing: 

To write to a csv file, open the desired file in write mode.
Create a csvwriter object (similar to the above case). 1-dimensional lists can then be written to the csv file by calling writerow() and passing the list as input. 2-dimensional lists can be written to the csv file by calling writerows().

```
file = open(filename, 'w')          # open in write code
csvreader = csv.writer(csvfile)     # create csv writer object
csvwriter.writerow([1,2,3,4])       # write 1D array to csv file
csvwriter.writerows([[1,2,3,4],[5,6,7,8],[9,10,11,12]])   # write 2D array to csv file
```

## Supported Paradigms

## Under-the-hood