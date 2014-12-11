#Exit (or die)

##Why is this a testing issue?

Pretty self-explanatory. If a method calls `exit()` or `die()` the execution stops immediately and the test doesn't run.

##Solution

Don't do it.