
Ontologenius allow a multi-directonnal individual exploration throw the service `/ontoloGenius/individual`.

<p align="center">
<img src="https://raw.githubusercontent.com/sarthou/ontologenius/master/img/individuals_accessors.png" width="350">
</p>

- ***getSame*** will give you all the individuals that are defined as being identical to the one given in the parameter
```sh
$ rosservice call /ontoloGenius/individual "{param: 'cube1', action: 'getSame'}"
```
> result => cube1 greenCube 

- ***getDistincts*** will give you all the defined individuals as being distinct from the one given in the parameter
```sh
$ rosservice call /ontoloGenius/individual "{param: 'blueCube', action: 'getDistincts'}"
```
> result => cube1 greenCube 

- ***getRelationFrom*** will give you all the properties applied to the individual given in the parameter
```sh
$ rosservice call /ontoloGenius/individual "{param: 'cube1', action: 'getRelationFrom'}"
```
> result => isOn

- ***getRelatedFrom*** will give you all the individuals possessing the property given in the parameter
```sh
$ rosservice call /ontoloGenius/individual "{param: 'isOn', action: 'getRelatedFrom'}"
```
> result => blueCube cube1 greenCube 

- ***getRelationOn*** will give you all the properties going to the given individual in the parameter
```sh
$ rosservice call /ontoloGenius/individual "{param: 'blueCube', action: 'getRelationOn'}"
```
> result => isOn

- ***getRelatedOn*** will give you all the individuals pointed to by the property given in the parameter
```sh
$ rosservice call /ontoloGenius/individual "{param: 'isOn', action: 'getRelatedOn'}"
```
> result => blueCube redCube

- ***getRelationWith*** will give you all the individuals pointed by a property applied to the given individual in the parameter
```sh
$ rosservice call /ontoloGenius/individual "{param: 'cube1', action: 'getRelationWith'}"
```
> result => blueCube

- ***getRelatedWith*** will give you all individuals having a property pointing to the given individual in the parameter
```sh
$ rosservice call /ontoloGenius/individual "{param: 'blueCube', action: 'getRelatedWith'}"
```
> result => cube1 greenCube

- ***getOn*** will give you all the individuals pointed by the property given in the parameter and applied to the given individual in the parameter
```sh
$ rosservice call /ontoloGenius/individual "{param: 'blueCube:isOn', action: 'getOn'}"
```
Here we asked for all the individuals that 'isOn' 'blueCube'
> result => redCube

- ***getFrom*** will give you all the individuals having the given property in the parameter and pointing to the given individual in the parameter
```sh
$ rosservice call /ontoloGenius/individual "{param: 'blueCube:isOn', action: 'getFrom'}"
```
Here we asked all the individuals for whom 'blueCube' 'isOn' them
> result => cube1 greenCube 

- ***getWith*** will give you all the properties linking the two individuals given in the parameter
```sh
$ rosservice call /ontoloGenius/individual "{param: 'blueCube:greenCube', action: 'getWith'}"
```
Here we asked all the properties for whom 'blueCube' is relqted to 'greenCube'
> result => isOn

- ***getUp*** will give you all the above classes the given individual in the parameter
```sh
$ rosservice call /ontoloGenius/individual "{param: 'cube1', action: 'getUp'}"
```
> result => activity affair attribute color cube entity green inanimate nonLiving object vitality 

- **select** is an option that allows you to make a first selection before returning the result. This option can be used with all previous functions. You select in the normal result of the function only the words of the same class as the given parameter.
The use is as follows:
```sh
$ rosservice call /ontoloGenius/individual "{param: 'object=cube1', action: 'select:getUp'}"
```
> result => affair object   
> Here, the select option can be useful to test if cube1 is an object, because if it does not, the result should be empty.
or
```sh
$ rosservice call /ontoloGenius/individual "{param: 'object=blueCube:isOn', action: 'select:getFrom'}"
```
> result => cube1 greenCube  
> Here, the select option can be useful for only getting individuals who are objects. All others will be deleted.
