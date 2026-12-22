# Point-LIO with Livox MID-360

Use these two ROS1 files to configure an existing
[Point-LIO](https://github.com/hku-mars/Point-LIO) workspace for a Livox
MID-360. This is a sensor integration, not a separate odometry algorithm.

| File in this branch | Location in the `point_lio` package |
| --- | --- |
| [mapping_mid360.launch](mapping_mid360.launch) | `launch/mapping_mid360.launch` |
| [mid360.yaml](mid360.yaml) | `config/mid360.yaml` |

![MID-360 example from this repository](demo.png)

## Before launch

- Set up [Livox SDK2](https://github.com/Livox-SDK/Livox-SDK2),
  [livox_ros_driver2](https://github.com/Livox-SDK/livox_ros_driver2)
  and a Point-LIO build compatible with the driver. The two files alone do
  not port a driver v1 build to v2.
- Check your published topics against `/livox/lidar` and `/livox/imu` in
  the YAML. Review the extrinsics and time offset for your hardware.
- Use `main` for the two files above. The
  [master branch](https://github.com/Zjj587/Point_LIO_Mid360/tree/master)
  contains Git references to Point-LIO and the driver, not their source trees.
  Do not rely on it as a self-contained checkout.

## Run

Build the prepared catkin workspace with `catkin_make` and source its
`devel/setup.bash` in both terminals. With the LiDAR connected:

```bash
# Terminal 1: driver
roslaunch livox_ros_driver2 msg_MID360.launch
```

```bash
# Terminal 2: mapping
roslaunch point_lio mapping_mid360.launch
```

The launch file requests RViz by default. If the view stays empty, check that
both configured sensor topics are publishing and that the message types match
your build.

Need a saved trajectory? [Export a ROS1 TF pair to TUM](https://github.com/Zjj587/Trajectory_saving_for_SLAM)
after checking which frames your installation publishes.

## Acknowledgements

Thanks to the Point-LIO authors and the Livox SDK and driver maintainers.
