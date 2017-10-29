## Installation

To install this, put in your catkin workspace:
```sh
$ cd ~/catkin_ws/src/

$ git clone https://github.com/sarthou/ontologenius.git

$ cd ..

$ catkin_make
```

You will need the requests package. You can install it in the catkin_ws:
```sh
$ git clone git://github.com/kennethreitz/requests.git
$ export PYTHONPATH=~/catkin_ws/devel/lib/python2.7/site-packages:$PYTHONPATH
$ cd requests
$ python setup.py install --prefix=~/catkin_ws/devel
```
> you might have to create ~/catkin_ws/devel/lib/python2.7/site-packages

```sh
$ mkdir ~/catkin_ws/devel/lib/python2.7/site-packages
```

[**<- Back home**](https://github.com/sarthou/ontologenius/wiki)