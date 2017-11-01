Ontologenius makes it possible to test the relationship between classes

### Syntax

Symbol          | Meaning
-------------   | -------------
_               | AND
\|              | OR
!               | NOT
==              | equality test
!=              | inequality test
=               | affectation (coming soon)
\-              | comment

> Do not use _ or - in your class and individual names  
> prefer this notation: myClassName  

### Create questions

- The main subject is on the left:  
If we write: ***man==entity***, this means that we want to know if a *man* is an *entity*.  
This is different to write: ***entity==man*** because here we ask if an *entity* is a *man* !!  
> You will tell me that an entity can be a man but we can not be sure ...

- Combine classes to create new ones on your query with AND  
If we write: ***man==entity_alive***, we ask if a man is an entity that is **also** alive.  
The class combination is also possible on the subject side: ***old_man==entity***  

- Test multiple possibilities with OR  
If we write: ***desk==affair|furniture***, we ask if desk is an affair OR a furniture.  
It is also possible to use it on the side of the subject: ***desk|book==furniture***  

- Test the opposite with NOT  
If we write: ***man==!robot***, we ask if a man is NOT a robot.  
This function exploits the disjoint description. So in this example, test ***!robot*** is equivalent to testing ***human|animal***.  
> /:exclamation:\\ The Not symbol is not taken into account on the subject side

- Comment on your courses
We often use identifiers to distinguish names that do not represent the same entity. For example, if you have two red cubes, you will call them red_cube_1 and red_cube_2.
To avoid this problem and do not create any problems with identifiers that do not represent anything in our representation of the world, you can put these ids in comment with **'-'**.
If we write: ***red_cube-1==object***, we ask if a red cube is an object but without taking into account the identifier.
Comments can be used on both sides of the equality test and after each class name.
> You can put everything in the comment: robot-theTinyOne==agent

- Combine all symbols:  
Now, you can create complex queries by combining the different symbols: ***red_cube-2|young_animal==color_!animal|color_object***  
> This example is strange but you see the meaning ...  

- All these examples are shown with an equality test, but you can also use an inequality test: ***object!=robot***
> /:exclamation:\\ test ***object!=robot*** is different than testing ***object==!robot*** !!!!!

### Send a question

To send a question, just put it in the stock service like this:  
```sh
$ rosservice call /ontoloGenius/actions "{param: 'blue_box|red_cube==alive', action: 'test'}"
```
The service will return the answer as *true* or *false*.
