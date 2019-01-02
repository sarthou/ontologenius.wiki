Whether you want to run several instances of ontologies for multi-agent applications or for theory theory, ontologenius allows you to manage several ontologies in a clean way. To present this feature, we will do it through an example.

## Start ontologenius

Let's first launch ontologenius in its multi version with or without its interface:

```sh
$ roslaunch ontologenius ontologenius_multi.launch
```

**OR**

```sh
$ roslaunch ontologenius ontologenius_multi_full.launch
```

With these two launch files, we recall that a working language is defined, the backup file is named "ontologenius.owl" and many basic files are specified:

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

Make a `rosservive list` and a `rostopic list` to see what is available at the moment. You should have the following output:

```sh
$ rostopic list
/rosout
/rosout_agg
$ rosservice list
/ontologenius/manage
/ontologenius/rest
/ontologenius_core/get_loggers
/ontologenius_core/set_logger_level
/ontologenius_rest/get_loggers
/ontologenius_rest/set_logger_level
/rosout/get_loggers
/rosout/set_logger_level
```

Aside from the services related to ROS, we can notice that there is no ontology-related service. The `rest` service matches as usual at the ontologenius REST interface. So there is the `manage` service and so is the one we are going to use to manage the different instances of ontologies.

## Start a first ontology

We are going to create a first ontology which will represent the knowledge of the agent that we will name BOB.

```sh
$ rosservice call /ontologenius/manage "{param: 'bob', action: 'add'}"
```

Do a `rosservive list` and a `rostopic list` to see what is available now. You should have the following output:

```
$ rostopic list
/ontologenius/feeder_notifications/bob
/ontologenius/insert/bob
/ontologenius/reasoner_notifications/bob
/rosout
/rosout_agg
$ rosservice list
/ontologenius/actions/bob
/ontologenius/class/bob
/ontologenius/data_property/bob
/ontologenius/individual/bob
/ontologenius/manage
/ontologenius/object_property/bob
/ontologenius/reasoner/bob
/ontologenius/rest
/ontologenius_core/get_loggers
/ontologenius_core/set_logger_level
/ontologenius_rest/get_loggers
/ontologenius_rest/set_logger_level
/rosout/get_loggers
/rosout/set_logger_level
```

You may notice that we now find the usual services and topics such as `/ontologenius/actions` or` /ontologenius/class` with the difference that they have a name extension with the name of the ontology they allow to reach. We can now close Bob's ontology and, for example, apply a request on it.

```sh
$ rosservice call /ontologenius/actions/bob "{param: '', action: 'close'}"
values: []
code: 0
$ rosservice call /ontologenius/class/bob "{param: 'cube', action: 'getUp'}"
values: [affair, cube, object, activity, attribute, nonLiving, inanimate, vitality, entity]
code: 0
```

## Start a second ontology

We are going to create a second ontology which will represent the knowledge of the agent that we will name MAX.

```sh
$ rosservice call /ontologenius/manage "{param: 'max', action: 'add'}"
```

Once again, we will find the usual services and topics with the name extension "max". We can now close Max's ontology and, for example, apply a request on it.

```sh
$ rosservice call /ontologenius/actions/max "{param: '', action: 'close'}"
values: []
code: 0
$ rosservice call /ontologenius/class/max "{param: 'cube', action: 'getUp'}"
values: [affair, cube, object, activity, attribute, nonLiving, inanimate, vitality, entity]
code: 0
```

## Study the differences between agents

At this point we have two ontologies that work simultaneously, that of bob and that of max. To verify this, we can use the `list` action of the` manage` service.

```sh
$ rosservice call /ontologenius/manage "{param: '', action: 'list'}"
values: [bob, max]
code: 0
```

We will now introduce new knowledge to bob and max. We'll teach them the individual `eva` except that for bob eva will be a robot while for max it will be a woman.

```sh
$ rostopic pub -1 /ontologenius/insert/bob std_msgs/String "data: '[add]eva|'"
$ rostopic pub -1 /ontologenius/insert/bob std_msgs/String "data: '[add]eva|+|robot'"

$ rostopic pub -1 /ontologenius/insert/max std_msgs/String "data: '[add]eva|'"
$ rostopic pub -1 /ontologenius/insert/max std_msgs/String "data: '[add]eva|+|woman'"
```

We can see their difference of knowledge by asking the two agents about the type of `eva` like this:

```sh
$ rosservice call /ontologenius/individual/max "{param: 'eva', action: 'getUp'}"
values: [woman, female, activity, entity, gender, animate, attribute, human, agent, vitality,
  living]
code: 0

$ rosservice call /ontologenius/individual/bob "{param: 'eva', action: 'getUp'}"
values: [robot, nonLiving, vitality, agent, attribute, activity, animate, entity]
code: 0
```

However, this is not very practical. So we can use the ontology manager to do this more simply:

```sh
$ rosservice call /ontologenius/manage "{param: 'bob|max|eva', action: 'difference'}"
values: ['[+]eva|isA|robot', '[-]eva|isA|woman']
code: 0
```

This can be read as bob has in addition to max the fact that Eva is a robot and less than max that Eva is a woman. When there is no difference the answer is empty as for example about the individual Alice:

```sh
$ rosservice call /ontologenius/manage "{param: 'bob|max|alice', action: 'difference'}"
values: []
code: 0
```

## Never stop learning

Your day is over and you will continue to use your app another day. So we will stop the ontologies with the service `manage`:

```sh
$ rosservice call /ontologenius/manage "{param: 'bob', action: 'delete'}"
$ rosservice call /ontologenius/manage "{param: 'max', action: 'delete'}"
```

> Ctrl + C on the ontologenius terminal will also correctly remove your ontologies

Once ontologenius is completely killed, we will restart it:

```sh
$ roslaunch ontologenius ontologenius_multi.launch
```

We are going to recreate our two agents who are bob and max:
```sh
$ rosservice call /ontologenius/manage "{param: 'bob', action: 'add'}"
$ rosservice call /ontologenius/manage "{param: 'max', action: 'add'}"
```

Without doing anything more, we will immediately look again at their difference of knowledge with respect to Eva:
```sh
$ rosservice call /ontologenius/manage "{param: 'bob|max|eva', action: 'difference'}"
values: ['[+]eva|isA|robot', '[-]eva|isA|woman']
code: 0
```

We therefore notice that each agent has started with his own knowledge of the last session! Be careful though, this means that the files passed in ontologenius parameter are no longer taken into account by the ontologies of agents already created before. If you do not want to use this feature just put the `none` keyword in the` intern_file` parameter of the Lamination file, as when using ontologenius in simple mode.
