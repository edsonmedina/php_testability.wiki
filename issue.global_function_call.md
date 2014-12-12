#Global function call

    public function foo ($bar) 
    {
        $bar = validate($bar);

        // ...
    }

##Why is this a testing issue?

* Unit-tests should only test units in isolation. You can't replace global functions, so you have no way of doing that. 

##Possible solutions

####Write the function as a method

    public function foo ($bar) 
    {
        $bar = $this->validate($bar);

        // ...
    }

    // this method can be easily mocked
    public function validate ($val)
    {
        // ...
    }

####Pass the function as a callable argument

    public function foo ($bar, callable $validate) 
    {
        $bar = $validate($bar);

        // ...
    }