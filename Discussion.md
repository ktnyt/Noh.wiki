# 2016/08/30
## Noh
### Component
- Add `set_reward` method to base class
- Modify `save` method to wrap serialization
- Add `load` static method to wrap deserialization

### Circuit
- Modify Circuit subclass constructors to match Circuit
- Add `create` class method to Circuit subclasses
- Add `save` method to wrap serialization
- Add `load` static  method to wrap deserialization

### Environment
- Add `exec`, `train` methods to all Environments
```py
```