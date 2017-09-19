# CSV Combiner

## What it Does
So far, this program takes in multiple CSV files and combines them only if they have the same columns. Same name, same position, and same amount of columns.   
This uses sys.stdout.write to output into a file because it is expected for the user to use `python csv-combiner.py file1 file2 > output.csv`. 

## What Could Be Improved Upon
Features that I would like to add later on:
   + Add unit testing
   + Take in a name argument so I can write to an output file internally so I can go by line by line. Make stdout optional.
   + Examine each column names where I can validate that the number of columns and names have to be the same, then combine the rows and sort. 
   + Maybe a join-columns functionality