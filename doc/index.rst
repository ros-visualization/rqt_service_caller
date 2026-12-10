rqt_service_caller
==================

``rqt_service_caller`` calls ROS 2 services from a window: choose a service, fill in the request, press ``Call``, and read the response.
It is an `rqt <https://docs.ros.org/en/rolling/p/rqt/>`_ plugin: it runs in its own window, or inside ``rqt`` next to other plugins.

.. code-block:: console

   $ sudo apt install ros-rolling-rqt-service-caller
   $ ros2 run rqt_service_caller rqt_service_caller

.. image:: images/spawn.png
   :alt: rqt_service_caller calling the /spawn service of turtlesim
   :width: 600

Follow :doc:`tutorials` to spawn, draw and clear with turtlesim step by step.

.. toctree::
   :maxdepth: 2

   self
   tutorials
   Package information </standards>

1. Running it
-------------

* ``ros2 run rqt_service_caller rqt_service_caller`` opens ``rqt_service_caller`` in its own window.
* ``rqt -s rqt_service_caller`` does the same, from ``rqt``.
* ``rqt`` opens ``rqt``: add ``rqt_service_caller`` from ``Plugins > Services > Service Caller``.

2. Choosing a service
---------------------

The ``Service`` list has the services that run when the list is read: at startup, and when the refresh button, at its left, is pressed.
See :ref:`Known issues`: at startup, it usually only has the services of ``rqt_service_caller`` itself.

To find a service quickly, open the list and type the beginning of its name, like ``/spawn``: the list jumps to the first service that starts with it.
The list also has the services that ROS 2 uses internally, like the ``_action`` services of actions and the parameter services of each node.

Choosing a service shows its request in ``Request``: one row for each field, with its name, its type, and an expression.
Nested messages are shown as children of their field.

3. Filling in the request
-------------------------

Double-click the ``Expression`` cell of a field to edit it, and press ``Enter``.
At first, the cells show the default values of the fields: only the cells that were edited are used, the other fields keep their default values.
Clear a cell to go back to the default value.

An expression is Python, evaluated at each ``Call``:

* numbers: ``2.0``, ``-1``, ``0x10``;
* functions and constants of ``math``, ``random`` and ``time``, without the module name: ``pi/2``, ``sin(0.5)``, ``random()*10``, ``time()``.
  ``random()*10`` gives a new value at each call;
* strings: ``"turtle2"``. Quote them: a text that is valid Python is evaluated.
  ``pi`` in a string field sends ``"3.141592653589793"``, and ``turtle2`` works only because it is not a Python name that exists.
  Text that is not valid Python, like ``my turtle``, is sent as it is;
* arrays: ``[1, 2, 3]``, ``["a", "b"]``;
* messages, with their full Python name, like ``rcl_interfaces.msg.Parameter(name='background_r')``.
  Arrays of messages, like ``sequence<rcl_interfaces/Parameter>``, have no rows for their elements: they can only be filled this way, as a whole:

  .. code-block:: python

     [rcl_interfaces.msg.Parameter(name='background_r', value=rcl_interfaces.msg.ParameterValue(type=2, integer_value=255))]

  The package of the message, here ``rcl_interfaces``, is imported when the expression starts with ``<package>.msg.``, or ``[<package>.msg.``.

An expression that can't be evaluated, or converted to the type of the field, is skipped, with a warning in the terminal: the field keeps its default value.

4. Calling and reading the response
-----------------------------------

``Call`` sends the request, waits for the response, and shows it in ``Response``.
The window doesn't respond while it waits (see :ref:`Known issues`).

If the service is gone, ``Call`` does nothing, and prints ``Service "/clear" is no longer available. Refresh the list of services`` in the terminal.

Right click a row of ``Request`` or ``Response`` to expand or collapse all its children.

The gear button, in the title bar, shows ``Request`` and ``Response`` side by side, or one above the other.
This layout, and the chosen service, are saved when ``rqt_service_caller`` closes.

.. _Known issues:

5. Known issues
---------------

* At startup, the ``Service`` list is read before the other nodes are discovered: it only has the services of ``rqt_service_caller`` itself.
  Press the refresh button. For the same reason, the service chosen in the last session is not chosen again.
* ``Call`` waits for the response without a timeout, and the window freezes while it waits.
  If the server never answers, because it doesn't spin, or because it crashed while handling the request, the window stays frozen: stop ``rqt_service_caller``.
* The refresh button chooses the first service of the list again, and the edited expressions are lost.
* Strings are evaluated as Python: ``pi`` becomes ``"3.141592653589793"``. Quote them.
* Warnings and errors, like a service that is gone or an expression that can't be evaluated, are only printed in the terminal.
* The first column of ``Request`` is named ``Topic``: it is the name of the field.
  The ``Topic`` and ``Type`` cells can be edited too, but this has no effect.
* Filling an array field, like ``sequence<string>``, works, but prints ``Malformed message_type: sequence<string>`` in the terminal.
