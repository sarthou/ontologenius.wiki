Ontologenius integrates a C^ interpreter (C caret) to allow you to program with the meaning of words.

> C^ is an pseudo-interpreted language based on C and C ++. It was developed for ontologenius and will be explained in this part.

The ultimate goal of this language is to make you able to write codes whose result depends on the knowledge present on your ontologies. Here's an example of what you can code:

```
var::search = shoes;
var::shop = sell(var::search);

var::shop =if(var::shop.isOpen() != ont::null());

if(var::shop != ont::null())
{
    ont::print("You can find shoes here : " + var::shop);
    return var::shop;
}
else
    ont::print("No shoe is open");
return ont::null();
```
