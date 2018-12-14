You can do a [**class**](https://github.com/sarthou/ontologenius/wiki/Classes-exploration), [**property**](https://github.com/sarthou/ontologenius/wiki/Properties-exploration) or [**individual**](https://github.com/sarthou/ontologenius/wiki/Individuals-exploration) exploration to check which has been loaded and perform a quick debug.
You can also use it in your code for basic reasoning.

Don't forget to close the ontology before doing any test  : `rosservice call /ontologenius/actions "{param: '', action: 'close'}"`

 - [**Classes exploration**](https://github.com/sarthou/ontologenius/wiki/Classes-exploration)
 - [**Properties exploration**](https://github.com/sarthou/ontologenius/wiki/Properties-exploration)
 - [**Individuals exploration**](https://github.com/sarthou/ontologenius/wiki/Individuals-exploration)

**For all the exploration part, take a look at the [programming part](https://github.com/sarthou/ontologenius/wiki/Program-with-ontoloGenius) so you can easily use it in your own software.**

***

You will have four services to explore the semantic knowledge base:
 - /ontologenius/individual
 - /ontologenius/class
 - /ontologenius/object_property
 - /ontologenius/data_property

For all these services, you will find two actions:

- ***getName*** will give you the label of the concept given in parameter
```sh
$ rosservice call /ontologenius/individual "{param: 'cube1', action: 'getName'}"
```
> result => cube 

- ***find*** will give you all the concepts with the label given in the parameter
```sh
$ rosservice call /ontologenius/individual "{param: 'cube', action: 'find'}"
```
> result => cube1 

<br><br>
The results will depend on the language used. You can change the language used with the following service:

```sh
$ rosservice call /ontologenius/actions"{param: 'en', action: 'setLang'}"
```

***

To test every commands of the ontoloGenius program and explore your ontologies easily, we have also developed a simple graphical interface to quickly query ontoloGenius => [ontoloGUI](https://github.com/sarthou/ontologenius/wiki/ontoloGUI)

[**<- Back home**](https://github.com/sarthou/ontologenius/wiki)