Hash tables are data structures that store data using key value pairs. Essentially a hash table in javascript is an array.

The key is a string hashed into a number. One way to do that is to:
1) Convert each letter into its ASCII value.
2) Add or multiply all the ASCII values together.
3) Multiply it by a prime number such as 599.
4) Use modulo to get the remainder of the result, when divided by the total size of the array (1024 or something)
5) Insert into the array at that index.

Using this method will have some key "collisions" where different keys are getting put into the same index. The smaller the array size is, the more collisions there will be. So long as everything doesn't get pushed into one index this is fine.

To handle collisions we use another data structure within each "bucket" or index value, such as a linked list. Each key value pair that ends up at the index is added to that data structure.

Some internal methods for hash maps:
Add(): Hash the key, go to the resulting index and check if something exists in the data structure inside. If no, add to the data structure. If yes, run through that data structure and add appropriately.
Find(): Similar to Add(), hash the key, go to the index and run through its data structure and return the value if the key exists.
Contains(): Return boolean whether the hashed key exists.
GetHash(): Takes a string, return hashed string (the index number).