The spark program that I tried out for this assignment was to combine two inputs, the first is an array of customers and the second is an array of purchases that the customer has made before. The goal of the program is to combine these two inputs into a single RDD and then apply a transformation to add the purchase values. The RDD is finally saved to disk.

The following have been used in this program.

Transformations: join, reduceByKey, sortByKey
Actions: count, cache, saveasTextFile

Documentation with the steps involved is available at the link below.

[Lab #2 Report](https://github.com/rah59/BigDataSpring2017/blob/master/Lab%20Assignment%20%232/Documentation/CS5542-Lab2-Report.docx)

Code is available at http://github.com/rah59/BigDataSpring2017 under Lab Assignment #2