## Class exploration

Ontologenius allow a tri-directonnal class exploration throw the service `/ontoloGenius/class`.

- ***getDown*** will give you all classes below the one given in the parameter
```sh
$ rosservice call /ontoloGenius/class "{param: 'human', action: 'getDown'}"
```
> result => child human man woman

- ***getUp*** will give you all classes above the one given in the parameter
```sh
$ rosservice call /ontoloGenius/class "{param: 'human', action: 'getUp'}"
```
> result => activity agent alive animate attribute entity human vitality

- ***getDisjoint*** will give you all the disjoint classes of the one given in the parameter
```sh
$ rosservice call /ontoloGenius/class "{param: 'human', action: 'getDisjoint'}"
```
> result => animal robot