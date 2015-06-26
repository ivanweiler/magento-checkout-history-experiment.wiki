# Plan
We want only back button to work. Forward opens too many edge cases and it's really bad idea to auto-submit checkout steps.

# Idea
To control back button, we need to have 2 history states we control.

Normal flow:  
X -> C -> Y

Controlled flow:  
X -> C -> C#dummy -> Y

(X, Y - any random Magento page, C - checkout page, C#dummy - checkout page + our hash)

Is it possible to differentiate when C#dummy is accessed directly and when after C? Can we know that we control previous state?


# Implementation
## onhashchange
Works in most browsers. 
Known issues:

* Chrome - changing hash through code on js init, without action, doesn't create new history step 
* IE 9 - When navigating to Y, previous hash steps are merged into one
* Global - We can't differentiate if we opened C#dummy directly in browser or not ??

## History Api 
Works only in newer browsers. 

* pushState makes new history entry in all browsers
* Possible to differentiate C#dummy state

http://caniuse.com/#feat=history 

https://github.com/Modernizr/Modernizr/blob/master/feature-detects/history.js#L31

It seems History Api exists in some browsers but not functioning properly. Check Modernizr issues.

# Test cases
Open any Magento page. Navigate to checkout, go to second checkout step. Press Back button once, you should end up on previous step. Back button one more time, alert should pop, you should end up on previous page on Yes.  
Enter C#dummy directly into new tab, go to second checkout step. Press Back button to see what happend.


