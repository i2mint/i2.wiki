
# i2.wrapper

## Wrap class

![image](https://user-images.githubusercontent.com/1906276/139927736-65bf1c34-f261-4ede-b175-67ba7786057c.png)

## Ingress class

The `Ingress` class offers a template for creating ingress classes. 

Note that when writing a decorator with `i2.wrapper`, you're usually better off writing an `ingress` function for the purpose. 
As a result, your code will usually be less complex, easier to read, and more efficient than using the `Ingress` class. 

So why use the `Ingress` class at all? For one, because it'll take care of some common mechanics for you, 
so once you understand how to use it, you'll probably create a correct wrapper faster. 
Further, if you're writing a general wrapping tool (e.g. your own currying machine, some rule-based input casting function, etc.)
then you'll find that using `Ingres` will usually with on the complexity, readability and/or efficiency front.

![image](https://user-images.githubusercontent.com/1906276/139927913-c2fd9cdb-bde8-4c59-984e-8ad348eb4a86.png)
