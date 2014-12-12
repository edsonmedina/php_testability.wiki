#Global function call

    class foo
    {
        public function bar ($x) 
        {
            $x = validate($x);
    
            // ...
        }
    }

    function validate ($x)
    {
        // ...
    }

##Why is this a testing issue?

* Unit-tests should only test units in isolation. You can't replace global functions, so you have no way of doing that. 

##Possible solutions

####Write the function as a method

    class foo
    {
        public function bar ($x) 
        {
            $x = $this->validate($x);
    
            // ...
        }

        public function validate ($val)
        {
            // ...
        }
    }

