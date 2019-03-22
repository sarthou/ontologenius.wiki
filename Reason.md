One of the goals of ontologies is to reason about them to extract more information than what is described. To enable this, ontoloGenius offers a ROS-based plugin system that allows you to develop your own reasoners and choose the types of reasoners you need.

# Existing reasoners

By default, Ontologenius purpose four reasoners:
 - ReasonerChain: This reasoner resolve the properties chains axioms.
 - ReasonerInverseOf: This reasoner creates the inverse properties for each individual.
 - ReasonerSymetric: This reasoner creates the symetric properties for each individual.
 - ReasonerDictionary: This reasoner creates several alternative dictionaries to avoid too many restrictive labels.
 - ReasonerGeneralize: This reasoner aims to infer new knowledge by generalizing explicit relationships between concepts.
 - ReasonerRangeDomain: This is an reasoner to deduce new inheritances based on range and domain of properties.

# Create your reasoner

You will find an example plugin in the folder reasoner/plugins in each source and include folders. This example is called `ReasonerNone` and as its name suggests, it does not do anything ...

Each new plugin should look at least like this:
```cpp
class ReasonerNone : public ReasonerInterface
{
public:
  ReasonerNone() {}
  ~ReasonerNone() {}

  void preReason();
  void postReason();
  void periodicReason();

  std::string getName();
  std::string getDesciption();

  bool defaultAvtive() {return false;}
private:
};
```

Let's look at a couple of lines in a bit more detail.

```cpp
class ReasonerNone : public ReasonerInterface
```
**ReasonerInterface** is the plugin interface you must inherit. This interface defines some functions that you can (or must) define. ReasonerInterface also provides a pointer to the **Ontology** class named **ontology_**. Moreover, thanks to the ReasonerInterface, each reasoner has a variable named **notifications_** been a vector of string (`std::vector<std::string> notifications_`). With this you can send notifications that you want the user to know.

```cpp
void preReason();
void postReason();
void periodicReason();
```
These three functions are those where you can put your reasoning algorithms. You do not need to define the three functions, only one is enough.
The difference between the two functions is when they will be called. The **preReason** will be called just BEFORE an ontology query while the **postReason** will be called right AFTER an ontology data update.
The **periodicReason** is for its part, calls with a period 100hz, whether there are changes in the knowledge base or not.

```cpp
std::string getName();
std::string getDesciption();
```
These two functions are pure virtual and must be defined in your class. They just give textual information about your plugin.

```cpp
bool defaultAvtive() {return false;}
```
With this line, you can choose whether the reasoner should be enabled or whether it is enabled by default. If you do not put this function, the reasoner will not be activated.

# Add your reasoner

To add the plugin, we use the [pluginlib](http://wiki.ros.org/pluginlib) of ROS so we suggest you to follow the [tutorial](http://wiki.ros.org/pluginlib/Tutorials/Writing%20and%20Using%20a%20Simple%20Plugin).

As soon your plugin is registered and compiled, it will be automatically load when you launch the ontoloGenius launch file but will not be activated !

# Activate some reasoners

For now, you can activate and deactivate plugins with *rosservice* : 
```sh
$ rosservice call /ontologenius/reasoner "{param: 'ReasonerNone', action: 'deactivate'}"
$ rosservice call /ontologenius/reasoner "{param: 'ReasonerNone', action: 'activate'}"
```

If you want a list of all available plugins, you can list them with the following command:
```sh
$ rosservice call /ontologenius/reasoner "{param: '', action: 'list'}"
```

**Take a look at the [programming part](https://github.com/sarthou/ontologenius/wiki/Program-with-ontoloGenius) so you can easily use it in your own software.**

# Listen to the reasoners notifications

All notifications of the arguments are published with a period of 100 hz and therefore do not guarantee any real-time constraints.

To get the notifications, you  need to create a ROS subscriber to the topic `ontologenius/reasoner_notifications` with messages of type `std_msgs::String`.