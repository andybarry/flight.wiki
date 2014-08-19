I'm assuming you have already [loaded and simluated your URDF](https://github.com/andybarry/flight/wiki/Tutorial:-Simulating-a-URDF).

1. Say you have an airplane or ground robot.  You want Drake to simulate it's `(x, y, z, yaw, pitch, roll)` coordinates:

  ```
  options.floating = true
  r = RigidBodyManipulator('urdf/robots/TBSC_assembly_urdf2.URDF', options)
  v = r.constructVisualizer
  ```

2. Now when you run `v.inspector()` you'll see 6 extra sliders for `(x, y, z, yaw, pitch, roll`.  When you move the sliders, you'll see 12 new states for the six above and their derivatives.