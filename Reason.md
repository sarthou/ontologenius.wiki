One of the goals of ontologies is to reason about them to extract more information than what is described. To enable this, ontoloGenius offers a ROS-based plugin system that allows you to develop your own reasoners and choose the types of reasoners you need.

# Create your arguer

You will find an example plugin in the folder arguer/plugins in each source and include folders. This example is called `ArguerNone` and as its name suggests, it does not do anything ...

Each new plugin should look at least like this:
```
class ArguerNone : public ArguerInterface
{
public:
  ArguerNone() {}
  ~ArguerNone() {}

  void preReason();
  void postReason();

  std::string getName();
  std::string getDesciption();
private:
};
```

Let's look at a couple of lines in a bit more detail.

```
class ArguerNone : public ArguerInterface
```
**ArguerInterface** is the plugin interface you must inherit. This interface defines some functions that you can (or must) define.