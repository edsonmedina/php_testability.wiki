# Static call

    function doThis() 
    {
        $x = Foo::bar ($y);
    }

## Why is this a testing issue?

Static calls can't be replaced in run-time. So the method can't be tested in isolation.

## Possible refactorigns

#### Make it non static

    function doThis ($foo)
    {
        $x = $foo->bar ($y);
    }
