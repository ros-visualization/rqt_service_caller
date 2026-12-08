Tutorial
========

This tutorial uses the services of `turtlesim <https://docs.ros.org/en/rolling/p/turtlesim/>`_:
it spawns a second turtle, draws a red line, clears it, and changes the background color.

.. code-block:: console

   $ sudo apt install ros-rolling-rqt-service-caller ros-rolling-turtlesim

Open a new terminal for each command that keeps running, and source ROS 2 in each one.

1. Start turtlesim and rqt_service_caller
-----------------------------------------

.. code-block:: console

   $ ros2 run turtlesim turtlesim_node

.. code-block:: console

   $ ros2 run rqt_service_caller rqt_service_caller

The ``Service`` list only has the services of ``rqt_service_caller`` itself, like ``/rqt_gui_py_node_<number>/describe_parameters``:
press the refresh button, at the left of the list. The services of turtlesim appear, and ``/clear``, the first one, is chosen.

2. Spawn a turtle
-----------------

Open the ``Service`` list, and choose ``/spawn``. Its request has four fields: ``x``, ``y``, ``theta`` and ``name``.

Double-click the ``Expression`` cell of each field, type its value, and press ``Enter``:

* ``x``: ``2.0``
* ``y``: ``8.0``
* ``theta``: ``pi/2``, a Python expression: the turtle looks up
* ``name``: ``"turtle2"``. For a string, the quotes are optional

Press ``Call``. The response has the name of the new turtle:

.. image:: images/spawn.png
   :alt: The request and the response of /spawn
   :width: 600

A second turtle appears in turtlesim, at the top left, looking up. It has its own topics:

.. code-block:: console

   $ ros2 topic echo --once /turtle2/pose
   x: 2.0
   y: 8.0
   theta: 1.5707963705062866
   ...

Press ``Call`` again: the response has an empty ``name``, because a turtle named ``turtle2`` already exists.

3. Draw a red line, and clear it
--------------------------------

Choose ``/turtle1/set_pen``, and set:

* ``r``: ``255``
* ``width``: ``5``

``g``, ``b`` and ``off`` keep their default value, 0. Press ``Call``: the pen of ``turtle1`` is red now.

Choose ``/turtle1/teleport_absolute``, set ``x`` to ``9.0`` and ``y`` to ``9.0``, and press ``Call``:
``turtle1`` jumps to the top right, and draws a red line on its way.

.. image:: images/turtlesim.png
   :alt: turtlesim with the second turtle, and the red line of the first one
   :width: 300

Choose ``/clear``. It has no fields: press ``Call``. The red line is erased.

4. Change the background color
------------------------------

The parameters of a node can be set with its ``set_parameters`` service.
Choose ``/turtlesim/set_parameters``. Its field ``parameters`` is an array of messages: it has no rows for its elements, and is filled with one expression.
Set its expression to:

.. code-block:: python

   [rcl_interfaces.msg.Parameter(name='background_r', value=rcl_interfaces.msg.ParameterValue(type=2, integer_value=255))]

``type=2`` means an integer. Press ``Call``: the response says ``successful: True``.

.. image:: images/set_parameters.png
   :alt: The request and the response of /turtlesim/set_parameters
   :width: 600

The background of turtlesim turns pink at once: turtlesim redraws it when its parameters change.

.. code-block:: console

   $ ros2 param get /turtlesim background_r
   Integer value is: 255
