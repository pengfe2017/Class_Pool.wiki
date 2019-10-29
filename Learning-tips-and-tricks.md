Welcome to the Class_Pool wiki!

1. iterate tools, groupby function example:
list = [1,1,2,3,4]
count_dups = [sum(1 for x in group) for x group in groupby(list)]

Here: (1 for x in group) is a typical example for generators, groupby is a special function. And list comprehension: [expression, for argument in range(10) if condition]

https://www.programcreek.com/python/example/1188/itertools.groupby