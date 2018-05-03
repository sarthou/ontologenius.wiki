
Ontologenius allow a multi-directonnal property exploration throw the services `/ontoloGenius/object_property` and `/ontoloGenius/data_property`.

## Object property

- ***getDown*** will give you all properties below the one given in the parameter
```sh
$ rosservice call /ontoloGenius/object_property "{param: 'isInArea', action: 'getDown'}"
```
> result => isInArea isInBuilding isInRoom

- ***getUp*** will give you all properties above the one given in the parameter
```sh
$ rosservice call /ontoloGenius/object_property "{param: 'isInArea', action: 'getUp'}"
```
> result => isIn isInArea isPositioned

- ***getInverse*** will give you all the inverses properties of the one given in the parameter
```sh
$ rosservice call /ontoloGenius/object_property "{param: 'isOn', action: 'getInverse'}"
```
> result => isUnder

- ***getDisjoint*** will give you all the disjoint properties of the one given in the parameter
```sh
$ rosservice call /ontoloGenius/object_property "{param: 'aProperty', action: 'getDisjoint'}"
```
> It is not recommended to disjoin properties

- ***getDomain*** will give you all the domains classes of the property given in the parameter
```sh
$ rosservice call /ontoloGenius/object_property "{param: 'isInArea', action: 'getDomain'}"
```
> result => actuator affair agent animal arm bed book box chair child conveyance cube desk door entity fan feet furniture grass hand head human joint lamp leg luminositySensor man motionSensor mug object plant presenceSensor robot sensor shelf sofa table tape technicalObject temperatureSensor torso trashbin tree vegetal woman

- ***getRange*** will give you all the ranges classes of the property given in the parameter
```sh
$ rosservice call /ontoloGenius/object_property "{param: 'isInArea', action: 'getRange'}"
```
> result => area indoorArea outdoorArea 

## Data property

- ***getDown*** will give you all properties below the one given in the parameter

- ***getUp*** will give you all properties above the one given in the parameter

- ***getDisjoint*** will give you all the disjoint properties of the one given in the parameter

- ***getDomain*** will give you all the domains classes of the property given in the parameter

- ***getRange*** will give you all the ranges types of the property given in the parameter
