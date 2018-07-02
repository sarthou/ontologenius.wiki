Two launch files are available to start ontologenius.

You will have `ontologenius.launch` to launch only the ontoloGenius core and `ontologenius_full.launch` to launch the ontoloGenius core and ontoloGUI.

Note that ontologenius must be started with a launcher to set all arguments such as language and ontological files.

We suggest overloading the available launch files for easier use.

```sh
$ roslaunch ontologenius ontologenius.launch
```

**OR**

```sh
$ roslaunch ontologenius ontologenius_full.launch
```

***

## composition of the launch file

With the launch file, you can define three arguments as follows:

```xml
<arg name="language" default="en"/>
  <arg name="intern_file" default="$(find ontologenius)/file_intern/ontologenius.owl"/>
  <arg name="files" default="
  $(find ontologenius)/files/attribute.owl
  $(find ontologenius)/files/measure.owl
  $(find ontologenius)/files/property.owl
  $(find ontologenius)/files/positionProperty.owl
  $(find ontologenius)/files/testIndividuals.owl
  "/>
```

- **language**: specifies the language in which the natural language part works
- **intern_file**: this is the location of an internal file ontologenius will use to save all its knowledge and reload it at the next launch. If you do not want to use it and reload all files each time, set this argument to `none`.
- **files**: are all ontological files that make up your semantic knowledge base. If the argument intern_file is not none, these files will only be read the first time.

***

You can also start the graphical user interface ontoloGUI alone : 
```sh
$ rosrun ontologenius ontoloGUI
```