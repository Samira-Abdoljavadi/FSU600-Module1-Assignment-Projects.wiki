1-Use the following table to compare different data structures based on their performance in the following operations addition, search, deletion, and access by index:

 

                                        Addition          Search          Deletion          Access by index

          Array (T[])                     O(N)             O(N)             O(N)                  O(1)

          Dynamic array (List<T>)         O(1)             O(N)             O(N)                  O(1)

          Stack                           O(1)              --              O(1)                   --

          Queue                           O(1)              --              O(1)                   --

          Dictionary                      O(1)             O(1)             O(1)                   --

          Sorted Dictionary             O(log(N))        O(log(N))        O(log(N))                --

          HashSet                         O(1)             O(1)             O(1)                   --

2-Reflect on the results.

3-Explain the benefits of the Dictionary data structure from the functional programming perspective. 

          I think it doesn't need state mutation because when we need any mutation we don't modify data in place but we just change the <key> orders not                               
          the values so we avoid state mutation.