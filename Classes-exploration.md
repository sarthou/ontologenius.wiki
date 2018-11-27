Ontologenius allow a multi-directonnal class exploration throw the service `/ontologenius/class`.

- ***getDown*** will give you all classes below the one given in the parameter
```sh
$ rosservice call /ontologenius/class "{param: 'human', action: 'getDown'}"
```
> result => child human man woman

- ***getUp*** will give you all classes above the one given in the parameter
```sh
$ rosservice call /ontologenius/class "{param: 'human', action: 'getUp'}"
```
> result => activity agent alive animate attribute entity human vitality

- ***getDisjoint*** will give you all the disjoint classes of the one given in the parameter
```sh
$ rosservice call /ontologenius/class "{param: 'human', action: 'getDisjoint'}"
```
> result => animal robot


# Relations

Because ontoloGenius allows you to assign class properties, we have the following nine relationship exploration actions.

<p align="center">
<img src="https://raw.githubusercontent.com/sarthou/ontologenius/master/docs/img/individuals_accessors.png" width="350">
</p>

## Basic relations

- ***getRelationFrom*** will give you all the properties applied to the class given in the parameter
```sh
$ rosservice call /ontologenius/class "{param: 'human', action: 'getRelationFrom'}"
```
> result => hasLeg hasFather hasMother hasParent

- ***getRelatedFrom*** will give you all the classes possessing the property given in the parameter
```sh
$ rosservice call /ontologenius/class "{param: 'hasLeg', action: 'getRelatedFrom'}"
```
> result => human man woman child

- ***getRelationOn*** will give you all the properties going to the given class in the parameter
```sh
$ rosservice call /ontologenius/class "{param: 'woman', action: 'getRelationOn'}"
```
> result => hasMother hasParent

- ***getRelatedOn*** will give you all the classes pointed to by the property given in the parameter
```sh
$ rosservice call /ontologenius/class "{param: 'hasLeg', action: 'getRelatedOn'}"
```
> result => integer:0 integer:2

- ***getRelationWith*** will give you all the classes pointed by a property applied to the given class in the parameter
```sh
$ rosservice call /ontologenius/class "{param: 'human', action: 'getRelationWith'}"
```
> result => integer:2 man woman

- ***getRelatedWith*** will give you all classes having a property pointing to the given class in the parameter
```sh
$ rosservice call /ontologenius/class "{param: 'woman', action: 'getRelatedWith'}"
```
> result => child man human woman

## Complex relations

- ***getOn*** will give you all the classes pointed by the property given in the parameter and applied to the given class in the parameter
```sh
$ rosservice call /ontologenius/class "{param: 'human:hasMother', action: 'getOn'}"
```
> result => woman

- ***getFrom*** will give you all the classes having the given property in the parameter and pointing to the given class in the parameter
```sh
$ rosservice call /ontologenius/class "{param: 'woman:hasMother', action: 'getFrom'}"
```
> result => child man human woman

- ***getWith*** will give you all the properties linking the two classes given in the parameter
```sh
$ rosservice call /ontologenius/class "{param: 'human:woman', action: 'getWith'}"
```
> result => hasMother hasParent
