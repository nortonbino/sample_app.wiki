# Exercises Cap 4

## 4.2.2 
### Ex 1) Assign variables city and state to your current city and state of residence. (If residing outside the U.S., substitute the analogous quantities.) 
``` 
irb(main):005:0> city = "Guarapuava"
=> "Guarapuava"`

`irb(main):006:0> state = "Parana"
=> "Parana"
```


### Ex 2) Using interpolation, print (using puts) a string consisting of the city and state separated by a comma and as space, as in “Los Angeles, CA”. 
``` 
irb(main):007:0> puts city + ", " + state
Guarapuava, Parana
``` 

### Ex 3) Repeat the previous exercise but with the city and state separated by a tab character.
``` 
irb(main):010:0> puts city + " " + state
Guarapuava Parana
``` 

### Ex 4) What is the result if you replace double quotes with single quotes in the previous exercise? 
``` 
irb(main):011:0> puts city + ' ' + state
Guarapuava Parana
``` 

## 4.2.3 
### Ex 1) What is the length of the string “racecar”? 
``` 
irb(main):013:0> "racecar".length
=> 7
``` 

### Ex 2) Confirm using the reverse method that the string in the previous exercise is the same when its letters are reversed. 
``` 
irb(main):014:0> "racecar".reverse.length
=> 7
``` 

### Ex 3) Assign the string “racecar” to the variable s. Confirm using the comparison operator == that s and s.reverse are equal. 
``` 
irb(main):017:0> s = "racecar"
=> "racecar"
irb(main):018:0> s == s.reverse
=> true
``` 
### Ex 4) What is the result of running the code shown in Listing 4.9? How does it change if you reassign the variable s to the string “onomatopoeia”? Hint: Use up-arrow to retrieve and edit previous commands 
``` 
irb(main):019:0> puts "It's a palindrome!" if s == s.reverse
It's a palindrome!
``` 
``` 
irb(main):020:0> s = "onomatopoeia"
=> "onomatopoeia"
irb(main):021:0> puts "It's a palindrome!" if s == s.reverse
=> nil
``` 

## 4.2.4
### Ex 1) By replacing FILL_IN with the appropriate comparison test shown in Listing 4.10, define a method for testing palindromes. Hint: Use the comparison shown in Listing 4.9. 
``` 
irb(main):018:0> palindrome_tester s
It's not a palindrome.
=> nil
irb(main):019:0> 
``` 
### Ex 2) By running your palindrome tester on “racecar” and “onomatopoeia”, confirm that the first is a palindrome and the second isn’t. 
``` 
irb(main):023:0> s = "racecar"
=> "racecar"
irb(main):024:0> palindrome_tester s
It's a palindrome!

irb(main):026:0> s = "onomatopoeia"
=> "onomatopoeia"
irb(main):027:0> palindrome_tester s
It's not a palindrome.
``` 

### Ex 3) By calling the nil? method on palindrome_tester("racecar"), confirm that its return value is nil (i.e., calling nil? on the result of the method should return true). This is because the code in Listing 4.10 prints its responses instead of returning them. 
``` 
irb(main):028:0> palindrome_tester("racecar").nil?
It's not a palindrome.
=> true
``` 

