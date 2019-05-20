## Subprocess Step
A step that takes `*args` and `**kwargs` and passes them to a `subprocess.run` call as the target.

## Multiprocess Step
A step that behaves like `Step` but runs in a `multiprocessing.Process` instead of `threading.Thread`.

## Remote Step
A step that creates a subprocess to submit python code to a remote host.  This should be possible to do and appear almost exactly the same as a Multiprocess Step by having the remote code connect back to the submitting python interpreter.  Ideally, the submitting step creates a `multiprocessing.Manager` object which can be used to manage proxied for that step.  The remote process simply creates a `multiprocessing.Proxy` reference to the submitting `Step`, calls the `target`, and then sets `output` in the referent `Step`.

## Serialization Framework
There is a need for an intuitive, hierarchical serialization framework for steps and graphs.  It must not require injection of specific target format code into any class in the `bazaarci.runner` package, but should still allow the MRO to be used to determine what function to call to serialize a `Node`.

### Proposal 1 (Tom Manner)
Look up target format by name, with both class and instance level dictionary variables mapping the name to a callable.
```python
def step_to_dot(step):
    # Do stuff

class Step(Node):
    serializers = { "dot" : step_to_dot }

    def __init__(self, ...):
        super().__init__(...)
        self.serializers = {}

    def serialize(self, format):
        if format in self.serializers:
            return self.serializers[format}(self)
        elif format in self.__class__.serializers:
            return self.__class__.serializers[format](self)
        return super().serialize(format)
```

### Proposal 2 (Tom Manner)
Inspect the node class hierarchy and create a parallel set of objects whose sole purpose is serialization of nodes from classes in that subtree.  For instance, the base class hierarchy looks like this
```
   Node
  /    \
Graph  Step
        |
      SpStep
```
A user-implemented serializer would graft itself onto this hierarchy, adding a new function to each of the classes that it needs to.  It could be something as simple as a `dict` of type to function which is iterated over to add a particular named function to each of the associated clases.
```python
import sys

dot_serializer = {
    "bazaarci.runner.Node": lambda node: node.name,
    "bazaarci.runner.Graph": lambda graph: '\n'.join([node.to_dot() for node in graph]),
}

def apply_serializer(name, class_func_dict):
    for class, func in class_func_dict.items():
        module_name, class_name = class.rsplit('.', 1)
        setattr(getattr(sys.modules[module_name], class_name), name, func)
```
