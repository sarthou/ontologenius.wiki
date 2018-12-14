Ontologenius allow you to load several ontologies files (in owl format) from your computer or from internet and will linked them together. 

Attention, to allow you to have a better control on your files, it will not automatically load ontologies related to yours. This may be a bit of a hassle the first time because you will have to list all the files you need but this will allow you to use only the ontologies you really need for the package to be faster to meet your requests. 

### Load at launch

In the Ontologenius package, you can find an **ontologenius.launch** file in the **launch** folder.
In this file, you have the **files** argument like this:
```
<arg name="files" default="
  $(find ontologenius)/files/attribute.owl
  $(find ontologenius)/files/measure.owl
  $(find ontologenius)/files/property.owl
  $(find ontologenius)/files/positionProperty.owl
  "/>
```

You can edit this file and add your own files, or you can create a new launcher that overwrites the default arguments.

> For better portability, we suggest you add your onlogogies files in a package. With the technique, you can simply make `$(find A_PACKAGE)` to locate the folder.

### Add ontologies with ROS service

The ontologenius allows to load several ontologies through files on your computer or from internet.
This node is able to load different ontologies and link them automatically.

- Add the ontologies from internet:
```sh
$ rosservice call /ontologenius/actions "{param: 'https://raw.githubusercontent.com/sarthou/ontologenius/master/files/attribute.owl', action: 'add' }"
```

- When you have loaded all the desired ontologies, you must close it to link all the entities:
```sh
$ rosservice call /ontologenius/actions "{param: '', action: 'close'}"
```

- If you want to erase everything you have previously loaded, call:
```sh
$ rosservice call /ontologenius/actions "{param: '', action: 'reset'}"
```
> The action will erase ALL ontologies, even those loaded at the launch of the program.

**Take a look at the [programming part](https://github.com/sarthou/ontologenius/wiki/Program-with-ontoloGenius) so you can easily use it in your own software.**

### After loading

Once you have loaded an ontology, you should see a tree like this one: 
```
/folder/property.owl
************************************
+ sub       | > domain  | @ language
- disjoint  | < range   | . chain axiom
/ inverse   | * type    | 
************************************
├── Class
│   ├──absolute
│   │   ├── +reference
│   │   ├── -relative
│   │   ├── @fr : absolu
│   ├──property
│   │   ├── @fr : propriété
│   ├──reference
│   │   ├── +property
│   │   ├── @fr : référence
│   ├──relative
│   │   ├── +reference
│   │   ├── @fr : relatif
├── Description
├── Object property
├── Data property
└── 4 readed ! -------------------- 
```

Once you have closed your ontology, ontoloGenius will check the global ontology for errors.
if Every things is good, you should see the three lines above : 
```
Succeed class analysis : 4 classes analyzed
Succeed object property analysis : 0 object properties analyzed
Succeed data property analysis : 0 data properties analyzed
```

Otherwise, ontoloGenius will try to tell you the origin of the problems.

After the verification is done, and only after that, all the individuals will be loaded from all the files and URIs that you used before.
```
************************************
+ sub        | = same       | - distinct
^ related    | # data type  | @ language
************************************
/folder/property.owl
├── Individuals
│   ├──blueCube
│   │   ├── +blue
│   │   ├── +cube
│   │   ├── +isOn
│   │   ├── ^redCube
│   ├──cube1
│   │   ├── =greenCube
│   ├──greenCube
│   │   ├── +cube
│   │   ├── +isOn
│   │   ├── ^blueCube
│   │   ├── +green
│   ├──redCube
│   │   ├── +cube
│   │   ├── +red
├── Description
└── 8 readed ! 
```

> Note that any new word used in an individual description and unknown by the system will be considered a new individual