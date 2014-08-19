1. Create a [RigidBodyManipulator](http://drake002.csail.mit.edu/drake/doxygen/class_rigid_body_manipulator.html) with the URDF:

  `r = RigidBodyManipulator('urdf/robots/TBSC_assembly_urdf2.URDF')`

2. Create a visualizer object:

  `v = r.constructVisualizer`

3. Inspect the URDF to make sure all the joints move as you want:

  `v.inspector()`


