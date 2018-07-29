**muleAI** is a lightweight python library that facilitates research and development in autonomous mobility at RC-scale. 

### Inspiration and motivation

As its name suggests, **muleAI** draws inspiration from the [DonkeyCar](http://www.donkeycar.com/) project. **muleAI** is not a fork, but a systematic ground-up re-implementation of the core functionality with our own priorities in mind:
* simplicity of user experience 
* clean, well-structured implementation conforming to standard software design principles 

# Release candidate 1.0

### Dependencies
Tensor flow 1.8 (includes keras as `tf.keras`)

### Features
* Extended configuration YAML file 
   * As much as possible is exposed to configuration, allowing rapid changing of parameters during racing days
* Command line interface using [click](http://click.pocoo.org/5/)
* Modular software for hardware extensions
   * Inherit from base class, enforcing proper interface
* Extensive logging messages throughout the project, for faster debugging
* New adjustment method for PS3 controller, DPad selects a value, and up/down to change the value allowing performance changes as the car is driving
* Images are saved directly to numpy arrays

### Changes

