Working in a closed world can be interesting, but with ontologenius, you can also choose to work in an open world by adding and modifying the robot's knowledge base during its operation.

To do this, ontologenius uses a ROS topic named `ontologenius/insert` of type` std_msgs::String`. It is possible to perform many actions with this single topic that may seem simplistic.

## Feed message

A feed message always start with a tag that can be **[add]** or **[del]**.
> The tag is not case sensitive

the other part of the message can have only two configurations :

#### Add or remove a concept

To add or remove a concept, the message need to have the following syntax :
```
[TAG]concept_id|
```
Here, when we said concept, it is a class or an individual.

#### Other actions

For all the other actions, the syntax will be the same : `[TAG]param_1|param_2|param_3`

 - Add or remove an inheritance
```
[TAG]concept_id|+|inherited_concept_id
or
[TAG]concept_id|isA|inherited_concept_id
```
> The concept or concept inherited must be already known to the system. If one of them is unknown, it will be automatically created.

> Work for classes, individuals, data properties and object properties.

 - Add or remove a language
```
[TAG]concept_id|@lang|name
```
> The concept must be already known to the system.

> Work for classes, individuals, data properties and object properties.

 - Apply or delete an object property
```
[TAG]concept_id|property_id|concept_2_id
```
> The concept or concept_2 must be already known to the system. If one of them is unknown, it will be automatically created. If the property is unknown, it will be automatically created.

> Work for classes and individuals.

 - Apply or delete an data property
```
[TAG]concept_id|property_id|type:value
```
> The concept must be already known to the system. If the property is unknown, it will be automatically created.

> Work for classes and individuals.

## Be aware of the mistake

In case of error, ontologenius will notify it on the topic `ontologenius/feeder_notifications`. To get the notifications, you need to create a ROS subscriber to the topic ontologenius/feeder_notifications with messages of type std_msgs::String.