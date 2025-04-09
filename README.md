# CSE360 - Introduction to Mobile Robots

# Lab 2 - Sending Movement Commands to the Moorebot

**Due Date: 4/3/2024 EOD**

### Background: Understanding `geometry_msgs/Twist`

In ROS, robot movement is typically controlled using the [`geometry_msgs/Twist`](https://docs.ros.org/en/noetic/api/geometry_msgs/html/index-msg.html) message type. This message is used to specify linear and angular velocity for a robot in three-dimensional space. The message contains two key components:

- `linear`: Specifies movement along the x, y, and z axes.
- `angular`: Specifies rotational movement around the x, y, and z axes.

For our robot, we will focus on movement in a two-dimensional plane, meaning:

- `linear.x` controls forward and backward movement.
- `linear.y` controls side-to-side (lateral) movement.
- `angular.z` controls rotation (turning in place).

Since our robot has mecanum wheels, it can also move diagonally and pivot around different axes. We will explore these behaviors by sending different Twist commands.

### Task: Sending Twist Messages to the Robot

[rostopic docs](https://wiki.ros.org/rostopic)

1. Ensure that the robot is powered on and broadcasting its network.
2. Connect to the robot's ROS network from your computer.
3. Open a terminal and run the following command to check that the `/cmd_vel` topic is available:
   ```sh
   rostopic list
   ```
4. Use the `rostopic pub` command to send movement commands. Start with a simple forward motion:
   ```sh
   rostopic pub /cmd_vel geometry_msgs/Twist '{linear: {x: 0.5, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}' -r 10
   ```
   Observe how the robot moves.
5. Try moving side to side using the `linear.y` component:
   ```sh
   rostopic pub /cmd_vel geometry_msgs/Twist '{linear: {x: 0.0, y: 0.5, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}' -r 10
   ```
6. Experiment with rotation using `angular.z`:
   ```sh
   rostopic pub /cmd_vel geometry_msgs/Twist '{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.5}}' -r 10
   ```
7. Test diagonal movement by combining `linear.x` and `linear.y`:
   ```sh
   rostopic pub /cmd_vel geometry_msgs/Twist '{linear: {x: 0.5, y: 0.5, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}' -r 10
   ```
8. Try pivoting around different axes by adjusting the `angular.z` component while also applying forward or sideways motion.

### Testing Procedure

To systematically test different combinations of linear and angular velocities, follow these steps:

1. **Create a test table**: Record different values of `linear.x`, `linear.y`, and `angular.z` in a structured format. Use the following table template:
   
   | Test # | linear.x | linear.y | angular.z | Expected Behavior | Observed Behavior |
   |--------|---------|---------|---------|-----------------|-----------------|
   | 1      | 0.5     | 0.0     | 0.0     | Forward         |      Sideways to the right           |
   | 2      | 0.0     | 0.5     | 0.0     | Sideways        |          Forward       |
   | 3      | 0.0     | 0.0     | 0.5     | Rotate          |         Rotate        |


2. **Test the following increments for each parameter:**
   - `linear.x`: [-1.0, -0.5, 0.0, 0.5, 1.0]
   - `linear.y`: [-1.0, -0.5, 0.0, 0.5, 1.0]
   - `angular.z`: [-1.0, -0.5, 0.0, 0.5, 1.0]

   | Test # | linear.x | linear.y | angular.z | Expected Behavior | Observed Behavior |
   |--------|---------|---------|---------|-----------------|-----------------|
   | 1      | -1.0     |  -1.0       | -1.0       | Left and backward and clockwise       |      Left and back and clockwise           |
   | 2      | -0.5   | -0.5    |  0.5   | Left and backward and counterclockwise      |         Left and back and counterclockwise      |
   | 3      | -0.5  | 0.5  |  -0.5  | Left and forward and clockwise     |        Left and forward and clockwise        |
   | 4      | -0.5     | 0.5     | 0.5   | Left and forward and counterclockwise         |         Left and forward and counterclockwise       |
   | 5      | 0.5   | -0.5   | 0.0    | Right and backward        |        Right and backward     |
3. **Execute each test case**: Using `rostopic pub`, apply each set of values to `/cmd_vel`.
4. **Record observations**: Fill in the `Observed Behavior` column with notes on how the robot actually moved.
5. **Analyze discrepancies**: If the observed behavior differs from the expected behavior, try to determine why.

 ```
 Linear.x is expected to control the forward and backward movement. However the observed behavior is reversed. It may because the inbeded code in the program and the instruction don't align with each other.
 ```

6. **Adjust values if necessary**: Experiment with different magnitudes and combinations to refine your understanding of the robot’s response.
