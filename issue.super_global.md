#Super global variable access

    function foo () 
    {
        $bar = $_POST['bar'];
    }

##Why is this a testing issue?

* Global variables can be changed outside of the scope of your function, so its behavior is unpredictable in a running environment.
* It would force your test to set globals, which could then affect subsequent tests that depend on the same globals.
* Unit-tests should only test units in isolation. Having external (global) dependencies breaks that rule.

##Possible refactorings

####Pass the variable as an argument to your function

    function foo ($bar)  

####Pass the variable as a property (if you're dealing with a class)

    class foo
    {
        public function __construct ($bar)
        {
            $this->bar = $bar;
        }
    
        public function foo ($bar) 
        {
            echo $this->bar;
        }
    }

####Get it from some other (wrapper) source

    $bar = $this->request->getParam('bar');
