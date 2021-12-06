according to this sources:
- https://github.com/ros-planning/navigation/issues/259
- https://answers.ros.org/question/193998/stoppingmoving-a-robot-during-navigation/
cancel the goal in action lib and resend after object is gone
-> or you use the current position as the new goal

For an Implementation see here:
- https://github.com/GT-RAIL/carl_estop/blob/develop/src/pc_estop_node.cpp