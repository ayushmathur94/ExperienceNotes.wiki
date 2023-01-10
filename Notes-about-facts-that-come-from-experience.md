* While using Wrapper in a POST call to get input json from UI , at java end wrapper constructor should be made so that the wrapper's object could be created. Failing to do so will result in POST hit giving Http error like 500 , 404 , etc.






      Most HackerRank challenges require you to read input from stdin (standard input) and write output to stdout (standard output).

      One popular way to read input from stdin is by using the Scanner class and specifying the Input Stream as System.in. For example:

      Scanner scanner = new Scanner(System.in);
      String myString = scanner.next();
      int myInt = scanner.nextInt();
      scanner.close();

      System.out.println("myString is: " + myString);
      System.out.println("myInt is: " + myInt);
      The code above creates a Scanner object named  and uses it to read a String and an int. It then closes the Scanner object because there is no 
      more input to read, and prints to stdout using System.out.println(String). So, if our input is:


----------------------------------------------------------------------------------------------
An old question, however, the solution has changed in the interim. Simply use the ```xml tag on modern mark-down implementations.

<pre>

```xml
your XML here 
 ```
</pre>

