# Environment options and simplifications  
The evaluation script (`local_evaluation.py`) reads an `option.yml` file before running.  
The file is structured as follows:  
```
ENVIRONMENT_TYPE: easy # easy or hard
EVALUATION_ACTION_TYPE: macro_action # macro_action, joints or cartesian
EVALUATION_N_OBJECTS: 1 # 1, 2 or 3
```
## ENVIRONMENT_TYPE
If you choose, the "easy" environment, additional observations will be provided from the environment:
- object positions
- a segmented image
- in the easy environment you can use the macro_action, which is not allowed in the hard environment.   

However, the competition leaderboard will always rank scores obtained in the hard environment before the ones from the easy environment.  

## EVALUATION_ACTION_TYPE
Here you can define if your controller will control the robot in the joints space will use the other two types of control:
  - 'macro_action': it allows to reduce the action space from the 9-dimensional joints space to a four-dimensional space, where the four values (x1,y1,x2,y2) represent a trajectory on the table that starts from (x1,y1) and ends to (x2,y2).
  - 'cartesian': it allows to move the arm in a seven-dimensional space, where the seven values (x,y,z,o1,o2,o3,o4) represent the three-dimensional point in the space plus the gripper desidered orientation. When sending the action to the environment, the action is composed by a 'cartesian_command' with those seven values plus a 'gripper_command' to use the two gripper joints (opening/closing the gripper)..

## EVALUATION_N_OBJECTS  
You can choose how many objects will be present in the simulation (for both the intrinsic and extrinsic phase).  
Having less objects makes things easier to handle for the robot and to debug, however it reduces the scores in the Extrinsic phase, as each object is scored independently.  


## Other simplifications:
In your controller code, you can also do the following simplifications allowed by the rules:

## Gripper closed:
  - when using joints control, keep the last two joints to 0.
  - when using cartesian control, send 'gripper_command' with both joints to 0.
  - when using the macro_action control, the gripper is always closed.

## Fixed wrist:
  - when using joints control, this simplification is not available.
  - when using cartesian control, the desired orientation can be fixed to [&radic;2/2, &radic;2/2, 0, 0] 
```python
fixedOrientation = [2**(0.5)/2, 2**(0.5)/2, 0, 0]
```
  - when using the macro_action control, the wrist is fixed downwards by default.  

