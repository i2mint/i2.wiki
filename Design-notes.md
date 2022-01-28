
# i2.wrapper

* Why not do decorators "the normal way"?
    * Make Frequent patterns easy (and correct)
    * Build a components+combinators framework for wrappers
    * Closures don't pickle
* The `Wrap` class
* The `Ingress` class

## The `Wrap` class

![image](https://user-images.githubusercontent.com/1906276/139930571-cfd136fa-feb9-4ac9-b0b0-384e80039ecc.png)


## The `Ingress` class

The `Ingress` class offers a template for creating ingress classes. 

Note that when writing a decorator with `i2.wrapper`, you're usually better off writing an `ingress` function for the purpose. 
As a result, your code will usually be less complex, easier to read, and more efficient than using the `Ingress` class. 

So why use the `Ingress` class at all? For one, because it'll take care of some common mechanics for you, 
so once you understand how to use it, you'll probably create a correct wrapper faster. 
Further, if you're writing a general wrapping tool (e.g. your own currying machine, some rule-based input casting function, etc.)
that needs to build wrappers according to some context-aware logic, 
then you might find that using `Ingress` will help. 

![image](https://user-images.githubusercontent.com/1906276/139930396-a09181af-9d26-441d-808e-02d5b0865ccc.png)

