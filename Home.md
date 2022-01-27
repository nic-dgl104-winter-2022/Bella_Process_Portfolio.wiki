Welcome to the Bella_Process_Portfolio wiki!
Week Two
DGL-104
Isabella Jones
Research:
When researching a style guide for Python, when it comes to indentation, it 
said to use 4 spaces instead of tab unless the program already uses tab. Python 
does not allow for tabs and spaces to be used together in a program for 
indentation. For whitespace, avoid excessive and trailing whitespace. For
operators like, “=”, “==”, “!=”, “<”, and so on, always have one whitespace before 
and after. In an arithmetic expression with just two values, but exactly one 
whitespace between the value and the operator like “5 * 5” not “5*5”. If the 
expression has more than one operation, use whitespace around the least 
important operation, use “x*y – 11/n” rather than “x * y – 11 / n” or “x*y-11/n”. 
Naming convention is typically words_with_underscores for most variable names 
and module names while CapitalizedFirstLetters should be used for classes. What 
surprised me was the fact that spaces were preferred over tabs since I have been 
using tabs because you only need to press them once. It was also nice to get some 
clarity over the convention for multivariable arithmetic expressions.
Reflect:
In my own practice with Python, I typically use tabs instead of spaces 
because as mentioned before, you only need to press tab once instead of the 
spacebar four times. I typically follow the naming conventions and the whitespace 
convention though with multi-variable algebra, I can get confused over where to 
put white space. Here is a little snippet of code I used for the class 
TemperatureConversion,
 def kelvin_to_fahrenheit(self):
 temp_fahrenheit = (self.kelvin - 273.15) * (9/5) + 32
 return temp_fahrenheit
I used white space around the minus sign when I did not need to, and I used the 
undercase rule for most of the variables.
REFERENCE:
https://www.python.org/dev/peps/pep-0008/