## Commands and permissions

### Alias
```
advancedmachines
advm
am
```

### Subcommands
``help``
Should list all commands this user has the permission for.

``track``
Shows some profiling informations.

``get <BaseMachineType>``
Gives you one instance of this machine type.

``recipes edit <BaseMachineType>``
Edit the recipe for this machine type.

``recipes view <BaseMachineType>``
Views the current recipe for this machine type.

``recipes list``
Opens a GUI that lets you click on a machine to ``open`` its recipe.

``recipes editlist``
Opens a GUI that lets you click on a machine to ``edit`` its recipe.



### All command permissions have the following structure
``advancedmachines.command.<command>``

So for the ``/advm help`` command it is
``advancedmachines.command.<command>``

and for ``/advm track`` it is
``advancedmachines.command.track``