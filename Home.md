Welcome to the Coursera-using-python-to-access-web-data wiki!

Extracting Data With Regular Expressions
In this assignment you will read through and parse a file with text and numbers. You will extract all the numbers in the file and compute the sum of the numbers.


import re
name = input('Enter File Name')
handle = open(name)
x = list()
for line in handle:
    y = re.findall('[0-9]+',line)
    x = x+y
sum = 0
for i in x:
    sum = sum + int(i)
print(sum)