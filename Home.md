
                                                  Welcome to the FSU600-Module1-Assignment-Projects wiki!
                                                    Hand In: Lab Algorithms and functional programming

1-Create a dynamic link library with the name Algorithms that contains:

          * A method Swap to swap two data values at two positions in a given integer array.
          * A method Randomize to create the random array of data, random numbers are between 0 and 10 times the array size.
          * A method Prepare that takes an array size n as a parameter. And create an array of integers with this specific size. and then call the                                         
            Randomize passing it the array.
          * A method to Implement each of the following sorting algorithms: Insertion sort, Selection sort, Bubble Sort  Merge sort, and Quicksort (you 
            should create a method for each algorithm with the same name as the algorithm).
          * A delegate that has the same signature of the sorting method (has an array as parameter)
          * A method DisplayRunningTime that has an array and a delegate object as parameters, this method should:
                
2- Create a web application, console Application, or windows forms app for comparing different sorting algorithms, this app should use the Algorithms 
   library:

          * Make appropriate user inputs (e.g. menu for different sorting algorithms or buttons…)
          * Call Prepare method.
          * Call DisplayRunningTime method passing it the prepared array and the delegate object that has the name of the sorting algorithm.

* Run the program for each sorting algorithm several times, every time with a different size of the array, and then fill in the following table with the 
  running time in milliseconds:

 

                                    100          5000          100,000          1000,0000

          Insertion Sort		
		
          Selection sort		
	
          Bubble Sort		
		
          Merge sort		
		
          Quicksort		
		
          Using Lambda				
 

3-Which algorithm wins?

4-Reflect on the results.

5- Describe one of these algorithms and how it works (Insertion sort: Samira, Selection sort: Milad, Quicksort: Ibrahim, Merge sort: Divya, Bubble sort: Diana )

6-Instead of sorting in place, create a method that sorts an array without affecting the original (avoid mutation) by using Lambda expression and then fill in the table with running time.

7-Explain how you take benefits in your program from avoiding mutation and using the delegate(Functions as first-class values ) from the functional programming perspective.
