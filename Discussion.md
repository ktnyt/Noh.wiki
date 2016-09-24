# 2016/9/24
## Noh
### Circuit
- [ ] Add `__getattr__` which calls the `__getattr__` from Planner

### Others
- [ ] Add integration with gazebo
- [ ] Add integration with ROS
- [ ] Add Chainer Component

# 2016/08/30
## Noh
### Component
- [ ] Add `set_reward` method to base class

> By default, the `set_reward` method will buffer the reward values into an array.

- [x] Modify `save` method to wrap serialization
- [x] Add `load` static method to wrap deserialization

### Circuit
- [x] Modify Circuit subclass constructors to match Circuit
- [x] Add `create` class method to Circuit subclasses

> The `create` class method should be implemented to construct the circuit using hyperparameters given as arguments.

- [x] Add `save` method to wrap serialization
- [x] Add `load` static  method to wrap deserialization

### Environment
- [ ] Add `exec`, `train` methods to all Environments

> `exec` serves as a data generation routine with the follwing form:
>
> `def exec(self, n=None):`
>
> For reinforcement learning Environments, if `n` is `None`, a single episode should be executed. `n` cycles should be executed otherwise.
>
> For other Environments, if `n` is `None`, the whole dataset should be given. `n` samples shold be given as a minibatch otherwise.