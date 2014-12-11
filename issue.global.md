#Global variables

    function query ($sql) 
    {
        global $dbh;
    
        // ...
    }

##Why is this a testing issue?

* Global variables can be changed outside of the scope of your function, so its behaviour is unpredictable in a running environment.
* It would force your test to set globals, which could then affect subsequent tests that depend on the same globals.
* Unit-tests should only test units in isolation. Having external (global) dependencies breaks that rule.

##Possible solutions

####Pass the variable as an argument to your function

    function query ($sql, $dbh)  

####Pass the variable as property of your class

    public function __construct ($dbh)
    {
        $this->dbh = $dbh;
    }
    
    public function query ($sql) 
    {
        // refer to $this->dbh
    }    

####Get the values from some other source

    $dbh = $this->database->getHandler();
