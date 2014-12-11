#Global variables

    function foo () 
    {
        global $bar;
    
        // ...
    }

##Why is this a testing issue?

* Global variables can be changed outside of the scope of your function, so its behaviour is unpredictable in a running environment.
* Unit-tests should only test units in isolation. Having external (global) dependencies breaks that rule.

##Possible solutions

####Pass the variable as an argument to your function.

    function foo ($bar)  

####Get the values from some other source 

    $bar = $this->assets->get('bar');
