# Static variable

    function foo() 
    {
        static $cache;
     
        //...
    }

## Why is this a testing issue?

While useful sometimes (ie: caching or singletons), the value of static variables can't be controlled from outside the method, and thus it's unpredictable. If it's unpredictable, it's untestable.

## Possible refactorigns

#### Make it non static

And lose the caching feature.

#### Extract the resource and pass it as a parameter

Deal with the cache outside of the method.

    function foo ($cache) 
    {
        // ...
      
        return $cache;
    }