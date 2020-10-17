
                                             Welcome to the FSU600-Module1-Assignment-Projects wiki!
                                               Hand In: Lab Algorithms and functional programming

                                                                   FIRST PART

1-Create a dynamic link library with the name Algorithms that contains:

          * A method Swap to swap two data values at two positions in a given integer array.
          * A method Randomize to create the random array of data, random numbers are between 0 and 10 times the array size.
          * A method Prepare that takes an array size n as a parameter. And create an array of integers with this specific size. and then call the                                         
            Randomize passing it the array.
          * A method to Implement each of the following sorting algorithms: Insertion sort, Selection sort, Bubble Sort  Merge sort, and Quicksort.
          * A delegate that has the same signature of the sorting method (has an array as a parameter)
          * A method DisplayRunningTime that has an array and a delegate object as parameters.
                
2- Create a web application, console Application, or windows forms app for comparing different sorting algorithms, this app should use the Algorithms 
   library:

          * Make appropriate user inputs.
          * Call Prepare method.
          * Call DisplayRunningTime method passing it the prepared array and the delegate object that has the name of the sorting algorithm.

* Run the program for each sorting algorithm several times, every time with a different size of the array, and then fill in the following table with the 
  running time in milliseconds:

 

                                    100          5000                100,000              1000,000

          Insertion Sort             0        00:00:00.22          00:00:09.382          00:20:30.906
		
          Selection sort             0        00:00:00.31          00:00:12.466          00:22:29.846
	
          Bubble Sort                0        00:00:00.189         00:01:19.854               ?
		
          Merge sort                 0        00:00:00.9           00:00:01.832          00:03:04.119
		
          Quicksort                  0        00:00:00.1           00:00:00.20           00:00:00.247
		
          Using Lambda               0             0                    0                     0
 

3-Which algorithm wins? 

          The Quicksort algorithm in this step is the winner but after I test the algorithm that uses Lambda, as you see in the above table I see that it
          is quicker than the Quicksort. Almost I think it is the quickest one.

4-Reflect on the results.

5- Describe one of these algorithms and how it works.

6-Instead of sorting in place, create a method that sorts an array without affecting the original (avoid mutation) by using Lambda expression and then 
  fill in the table with running time.

7-Explain how you take benefits in your program from avoiding mutation and using the delegate(Functions as first-class values ) from the functional 
  programming perspective.

          I used the delegate to pass a sort method as a parameter to the DisplayRunningTime method and it was a really quick and useful way because 
          without using delegate maybe I should write several DisplayRunningTime methods for calling several sorting methods.
          Also in the sorting method with using Lambda, we can see that it is really fast because it uses another Array to sort the original Array so 
          it just searches the original array and finds the minimum number then inserts it to a temporary array with an index. Avoiding mutation here 
          leads to lower running time.