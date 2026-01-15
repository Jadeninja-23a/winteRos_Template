# winteRos_Template

Let's take our ending file after week3 as a starting code and we need to make modifications to that file 

First of all picking up a red ball is hard so let's make red cylinder 
got to /home/ubuntu/gazebo_models or wherever u saved the gazebo models in week2

there will be a folder called red_ball_10in 
duplicate the folder and name it red_cylinder 

├── model.config
├── model.sdf
└── thumbnails
    └── 1.png

in model.config 
change this line from ball to cylinder
`
name>red_cylinder</name>
`

in model.sdf delete everything and copy paste this code 
```xml
<?xml version="1.0" ?>
<sdf version="1.5">
  <model name="red_cylinder">
    <pose>0 0 0.1 0 0 0</pose>
    <link name="link">
      <inertial>
        <mass>0.150</mass>
        <inertia>
          <ixx>0.00056</ixx>
          <ixy>0</ixy>
          <ixz>0</ixz>
          <iyy>0.00056</iyy>
          <iyz>0</iyz>
          <izz>0.00012</izz>
        </inertia>
      </inertial>
      
      <visual name="visual">
        <geometry>
          <cylinder>
            <radius>0.04</radius>
            <length>0.3</length>
          </cylinder>
        </geometry>
        <material>
          <script>
            <uri>file://media/materials/scripts/gazebo.material</uri>
            <name>Gazebo/Red</name>
          </script>
          <emissive>1 0 0 1</emissive>
        </material>
      </visual>
      
      <collision name="collision">
        <geometry>
          <cylinder>
            <radius>0.04</radius>
            <length>0.2</length>
          </cylinder>
        </geometry>
        <surface>
          <friction>
            <ode>
              <mu>1.0</mu>
              <mu2>1.0</mu2>
            </ode>
          </friction>
          <contact>
            <ode>
              <kp>1000000.0</kp>
              <kd>1.0</kd>
              <max_vel>0.1</max_vel>
              <min_depth>0.001</min_depth>
            </ode>
          </contact>
        </surface>
      </collision>
    </link>
  </model>
</sdf>
```

Okay now as we were gonna start with the week3 ending code workspace let's add erc_simple_arm and erc_simple_arm_py packages to the week3 workspace

copy paste the mogi_arm.gazebo file 

from erc_simple_arm/urdf folder to erc_ros2_navigation/urdf folder because that's going to be our main bot which we are spawning with 

also copy paste all the meshes in erc_simple_arm/meshes folder to erc_ros2_navigation folder 

First we need to add the arm on the original bot we already have we will be placing it over the lidar as otherwise the arm will block the lidar's view 


```xml
<joint name="arm_base_joint" type="fixed">
        <origin xyz="0.0 0 0.15" rpy="0 0 0"/>
        <parent link="base_link"/>
        <child link="arm_base_link"/>
    </joint>

    <link name="arm_base_link">
        <inertial>
        <mass value="2"/>
        <origin xyz="0.0 0.0 0.0"/>
        <inertia ixx="0.0117" ixy="0.0" ixz="0.0"
                iyy="0.0117" iyz="0.0"
                izz="0.0225"/>
        </inertial>
        <collision>
        <geometry>
            <cylinder radius="0.15" length="0.05"/>
        </geometry>
        <origin xyz="0 0 0"/>
        </collision>
        <visual>
        <geometry>
            <cylinder radius="0.15" length="0.05"/>
        </geometry>
        <material name="grey"/>
        <origin xyz="0 0 0"/>
        </visual>
    </link>
```
Add this code at the end of erc_bot.urdf file

now copy paste mogi_arm.xacro from erc_ros2_simple_arm from 
the shoulder 

`
<!-- STEP 4 - Shoulder -->
`

to 

```xml
<!-- End effector link -->
<link name="end_effector_link">
    <visual>
      <origin xyz="0 0 0" rpy="0 0 0"/>
      <geometry>
        <box size="0.01 0.01 0.01" />
      </geometry>
      <material name="red"/>
     </visual>

    <inertial>
      <origin xyz="0 0 0" />
      <mass value="1.0e-03" />
      <inertia ixx="1.0e-03" ixy="0.0" ixz="0.0"
               iyy="1.0e-03" iyz="0.0"
               izz="1.0e-03" />
    </inertial>
  </link>
```

There will be some changes that need to be made 
1) Meshes file path
2) The base_link for this part of the code should not be the same as base_link for the whole bot so wherever there is base_link in this part of the code it should be replaced with something guess what?

now go to spawn_robot.launch.py 

add the following nodes 

```python

robot_controllers = PathJoinSubstitution(
        [
            get_package_share_directory('erc_ros2_simple_arm'),
            'config',
            'controller_position.yaml',
        ]
    )
    
    joint_trajectory_controller_spawner = Node(
        package='controller_manager',
        executable='spawner',
        arguments=[
            'arm_controller',
            'gripper_controller',
            '--param-file',
            robot_controllers,
            ],
        parameters=[
            {'use_sim_time': LaunchConfiguration('use_sim_time')},
        ]
    )
    joint_state_broadcaster_spawner = Node(
        package='controller_manager',
        executable='spawner',
        arguments=['joint_state_broadcaster'],
        parameters=[
            {'use_sim_time': LaunchConfiguration('use_sim_time')},
        ]
    )
```

dont forget to add launchdescriptionobject at the end

To calculate coordinates of object we will be using rgbd camera instead of normal camera so go to erc_bot.gazebo 
and change the camera code to this 

```xml
<gazebo reference="camera_link">
  <sensor name="camera" type="rgbd_camera">
    <camera>
      <horizontal_fov>1.25</horizontal_fov>
      <image>
        <width>640</width>
        <height>480</height>
      </image>
      <clip>
        <near>0.1</near>
        <far>15</far>
      </clip>
      <optical_frame_id>camera_link_optical</optical_frame_id>
      <camera_info_topic>camera/rgb/camera_info</camera_info_topic>
    </camera>

    <depth_camera>
      <image>
        <width>640</width>
        <height>480</height>
      </image>
      <clip>
        <near>0.1</near>
        <far>15</far>
      </clip>
      <camera_info_topic>camera/depth/camera_info</camera_info_topic>
    </depth_camera>

    <always_on>1</always_on>
    <update_rate>20</update_rate>
    <visualize>true</visualize>

    <topic>camera</topic> <!-- Base topic, Gazebo will create subtopics like camera/rgb/image_raw and camera/depth/image_raw -->
    <gz_frame_id>camera_link</gz_frame_id>
  </sensor>
</gazebo>
```

Hmm rgb image travels through camera/image but the depth_image travels through camera/depth_image this needs to be added in the gazebo to ROS bridge so in 
gz_bridge.yaml

```yaml
- ros_topic_name: "camera/depth_image"
  gz_topic_name: "camera/depth_image"
  ros_type_name: "sensor_msgs/msg/Image"
  gz_type_name: "gz.msgs.Image"
  direction: "GZ_TO_ROS"
```

Add the following at the end of the file (be careful about formatting otherwise ur bridge will crash
