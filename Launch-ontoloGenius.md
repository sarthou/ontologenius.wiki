Two launch files are available to start ontologenius.

You will have `ontologenius.launch` to launch only the ontoloGenius core and ontologenius_full.launch` to launch the ontoloGenius core and ontoloGUI.

Note that ontologenius must be started with a launcher to set all arguments such as language and ontological files.

We suggest overloading the available launch files for easier use.

```sh
$ roslaunch ontologenius  ontologenius.launch
```

**OR**

```sh
$ roslaunch ontologenius  ontologenius_full.launch
```

***

You can also start the graphical user interface ontoloGUI alone : 
```sh
$ rosrun ontologenius  ontoloGUI
```