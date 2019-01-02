To test the ontoloGenius program and explore your ontologies easily, we have developed a simple graphical interface to quickly query ontoloGenius.

<p align="center">
<img src="https://raw.githubusercontent.com/sarthou/ontologenius/master/docs/img/ontoloGUI.png">
</p>

## Launch ontoloGUI

Nothing easier :
```
$ rosrun ontologenius ontoloGUI
```

> As long as the onoloGenius program is not started, the ontoloGUI will not be completely started. This is normal !

Once every things has been started, you will have to close the ontology. You can do that with the button on the left bottom.

> If you do not close the ontology, you will not be able to query the ontology.

## Exploration

The first four tabs are respectively dedicated to the exploration of classes, object properties, data properties and individuals. On each tab you will find several buttons to query ontoloGenius. To know the meaning of each request, simply hover your mouse over the corresponding button.

Each request requires a parameter on which the request will be applied. If the parameter is unknown by your ontology, you will have no answer.

## Manage your reasoners

On this tab, you will have a checkbox for each plugin to argue found on the workspace. To know the meaning of each reasoner, simply hover your mouse over the corresponding checkbox.

To activate a pitch, check the box and uncheck to disable it.

## Manage your ontologies

This last tab is usable only when you use ontologenius with multi mode.

With this tab, you can create and delete new ontologies and study the differences in knowledge between them.
