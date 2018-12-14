One of the goals of ontologies is to reason about them to extract more information than what is described. To enable this, ontoloGenius offers a ROS-based plugin system that allows you to develop your own reasoners and choose the types of reasoners you need.

# Existing arguers

By default, Ontologenius purpose four arguers:
 - ArguerChain : This arguer resolve the properties chains axioms.
 - ArguerInverseOf : This arguer creates the inverse properties for each individual.
 - ArguerSymetric : This arguer creates the symetric properties for each individual.
 - ArguerDictionary : This arguer creates several alternative dictionaries to avoid too many restrictive labels.
 - ArguerGeneralize : This arguer aims to infer new knowledge by generalizing explicit relationships between concepts.

# Create your arguer

You will find an example plugin in the folder arguer/plugins in each source and include folders. This example is called `ArguerNone` and as its name suggests, it does not do anything ...

Each new plugin should look at least like this:
```cpp
class ArguerNone : public ArguerInterface
{
public:
  ArguerNone() {}
  ~ArguerNone() {}

  void preReason();
  void postReason();

  std::string getName();
  std::string getDesciption();

  bool defaultAvtive() {return false;}
private:
};
```

Let's look at a couple of lines in a bit more detail.

```cpp
class ArguerNone : public ArguerInterface
```
**ArguerInterface** is the plugin interface you must inherit. This interface defines some functions that you can (or must) define. ArguerInterface also provides a pointer to the **Ontology** class named **ontology_**.

```cpp
void preReason();
void postReason();
```
These two functions are those where you can put your reasoning algorithms. You do not have to define both functions, only one can be enough.  
The difference between the two functions is when they will be called. The **preReason** will be called just BEFORE an ontology query while the **postReason** will be called right AFTER an ontology data update.

```cpp
std::string getName();
std::string getDesciption();
```
These two functions are pure virtual and must be defined in your class. They just give textual information about your plugin.

```cpp
bool defaultAvtive() {return false;}
```
With this line, you can choose whether the arguer should be enabled or whether it is enabled by default. If you do not put this function, the arguer will not be activated.

# Add your arguer

To add the plugin, we use the [pluginlib](http://wiki.ros.org/pluginlib) of ROS so we suggest you to follow the [tutorial](http://wiki.ros.org/pluginlib/Tutorials/Writing%20and%20Using%20a%20Simple%20Plugin).

As soon your plugin is registered and compiled, it will be automatically load when you launch the ontoloGenius launch file but will not be activated !

# Activate some arguers

For now, you can activate and deactivate plugins with *rosservice* : 
```sh
$ rosservice call /ontologenius/arguer "{param: 'ArguerNone', action: 'deactivate'}"
$ rosservice call /ontologenius/arguer "{param: 'ArguerNone', action: 'activate'}"
```

If you want a list of all available plugins, you can list them with the following command:
```sh
$ rosservice call /ontologenius/arguer "{param: '', action: 'list'}"
```
