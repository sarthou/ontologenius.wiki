To allow you to easily develop programs around ontoloGenius, we offer a library. This library is already optimized to provide you all the necessary functions to interogate ontoloGenius with a response time of the order of 0.1 ms.

> This library is only available for C++

All header files and therefore functions prototypes can be found [**here**](https://github.com/sarthou/ontologenius/tree/master/include/ontoloGenius/utility).

## Link ontologenius library

In your package.xml :
```
  <build_depend>ontologenius</build_depend>
  <build_export_depend>ontologenius</build_export_depend>
  <exec_depend>ontologenius</exec_depend>
```
> For package.xml in format 2

In your CMakeLists.txt :
```
find_package(catkin REQUIRED COMPONENTS
  ontologenius
)
find_package(ontologenius 0.1.6 REQUIRED)

...

catkin_package(
  CATKIN_DEPENDS ontologenius
)

...

include_directories(
  ${ontoloGenius_lib_INCLUDE_DIRS}
)

...


add_executable(exe_name source.cpp)
target_link_libraries(exe_name ontoloGenius_lib)
```

> The ontologenius package must first be found to ensure the generation of messages and then ensure its version

## Use the library

In your cpp file, include :
```
#include "ontoloGenius/utility/OntologyManipulator.h"
```
Then you can instantiate a `OntologyManipulator`.
A OntologyManipulator contains an `IndividualClient`, an `ObjectPropertyClient`, a `DataPropertyClient` a` ClassClient` and a `ReasonerClient`.
A OntologyManipulator also contain a publisher (`FeederPublisher`) to feed the system with new knowledge.

To ensure complete optimization of the OntologyManipulator, instantiate it once for the duration of your program.

To use ontologenius with multiple ontologies, you can use an `OntologiesManipulator` that allows you to create multiple instances of OntologyManipulator dynamically. To do this, include:
```
#include "ontoloGenius/utility/OntologiesManipulator.h"
```
