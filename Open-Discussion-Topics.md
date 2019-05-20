## Subprocess Step
A step that takes `*args` and `**kwargs` and passes them to a `subprocess.run` call as the target.

## Multiprocess Step
A step that behaves like `Step` but runs in a `multiprocessing.Process` instead of `threading.Thread`.

## Remote Step
A step that creates a subprocess to submit python code to a remote host.  This should be possible to do and appear almost exactly the same as a Multiprocess Step by having the remote code connect back to the submitting python interpreter.  Ideally, the submitting step creates a `multiprocessing.Manager` object which can be used to manage proxied for that step.  The remote process simply creates a `multiprocessing.Proxy` reference to the submitting `Step`, calls the `target`, and then sets `output` in the referent `Step`.

## Serialization Framework
There is a need for an intuitive, hierarchical serialization framework for steps and graphs.  It must not require injection of specific target format code into any class in the `bazaarci.runner` package, but should still allow the MRO to be used to determine what function to call to serialize a `Node`.

### Proposal 1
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
