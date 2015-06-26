# Plan
We want only back button to work. Forward opens too many edge cases and it's really bad idea to auto-submit checkout steps.

# Idea
To control back button, we need to have 2 history states we control. 

Normal flow:
X -> C -> Y

Controled flow:
X -> C -> C#two -> Y

# Implementation
Onhashchange 

History Api ([compatibility](http://caniuse.com/#feat=history))

# Test cases
