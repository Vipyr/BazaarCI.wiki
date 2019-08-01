_1 Aug 2019 - Opened_

## Abstract

Triggering steps in the graphs is very one dimensional, requiring that exactly all `Product`s in the `consumes` set are ready before executing.  For any given process, there can be many complex ways they should be triggered. For example, a build for a project written in a compiled language might compile for several architectures, but trigger it's unit test suite when the first of those compiles is complete.

### Proposal 1 (Tom Manner)

Supply a `Trigger` base class that implements `add()`, `wait()`, and `causal_products()` methods.  A `Trigger` is a collection of `Product`s and other `Trigger`s that can be used as the `consumes` attribute for a `Step`.  Implement some common triggers:
- [x] `Any`: one or more constituents are `set`
- [x] `All`: all constituents are `set`
- [ ] `Each`: call the step target once, for each constituent when it is set.  _Note: This will require an API change to target functions_
- [x] `ExactlyN`: call when exactly `N` of the constituents are set.

A step `s` that required product `a` and (`b` or `c`) in order to run, would be represented like this:
```python3
s = Step("s")
s.consumes = AllOf(
    Product('a'),
    AnyOf(
        Product('b'),
        Product('c'),
    ),
)
```
