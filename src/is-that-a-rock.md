# IsThatARock

While many of Utah Student Robotics' robots are able to drive over rocks, there are specific rubric deductions by NASA for each rock that is collided with. The risk of falling or getting stuck against a rock also increases dramatically when the robot's mass is offset by regolith, and there have been numerous instances of robots getting stuck within craters, or at the very least losing a lot of time.

## 2024 - 2025 Approach

The most basic approach is to construct a height map from sensor data and avoiding areas of high elevation. However, in practice rocks and craters are not too far off the baseline in terms of height. Subsequently, gradients can be used instead. Areas of high gradient are treated as edges and areas near edges are avoided. The issue arises when the computed edge is not continuous. With a certain degree of noise, the perceived edge around a rock may have gaps in it. With a large enough expansion radius, these gaps will still be closed, but that will lead to more instability. As the noise dips in and out, portions of the edge that were invisible before may become visible in the current frame, only to disappear in the next. With a large expansion radius, large swaths of the arena may oscillate between safe and unsafe.

Furthermore, this approach does not distinguish whether or not an edge is due to a rock or terrain. Since the regolith can form mounds on its own just from the activities of the robot, the arena could progressively become more unsafe. Additionally, this approach does not yield the actual positions of rocks which can be incorporated into a rock moving protocol. This is a particularly interesting issue as rocks can be assumed to be static while the terrain around it shifts. If we were able to know where the rocks were, we could aggregate these measurements and enforce that these areas are permanently unsafe regardless of what the actual sensor data may imply for that area.

## Novel Approaches

- [Handwritten](/is-that-a-rock/handwritten.md): A Convolutional Neural Network trained on handwritten digits that slides across a height map and optionally a color map to produce a "probability" map of rocks and craters. DBSCAN is then used to find the peaks in this probability map which should be the center of those rocks and craters.
