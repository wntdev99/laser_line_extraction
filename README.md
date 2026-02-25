# Laser Line Extraction

Laser Line Extraction is a [ROS2](https://docs.ros.org) package that extracts line segments from [LaserScan](https://github.com/ros2/common_interfaces/blob/rolling/sensor_msgs/msg/LaserScan.msg) messages. Created by [Marc Gallant](http://marcgallant.ca), originally for use in the [Mining Systems Laboratory](http://msl.engineering.queensu.ca). Ported to ROS2 Jazzy.

![Laser line extraction](images/line_extraction.gif)

In the above image, the white dots are points in a LaserScan message, and the red lines are what is extracted by Laser Line Extraction. This data was collected by driving a robot through Beamish-Munro Hall at Queen's University. A SICK LMS111 laser scanner was mounted to the robot. The extraction algorithm is very configurable; the above image used the parameters configured in the `example.launch.py` launch file.

After applying some filters to remove outlying points, Laser Line Extraction implements a split-and-merge algorithm to determine which points belong to lines. Next, it implements the weighted line fitting algorithm by Pfister *et al.* [1] to find the best fit lines and their respective covariance matrices.

## Requirements

- ROS2 Jazzy
- Eigen3
- C++17 or later

## Build

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
git clone https://github.com/wntdev99/laser_line_extraction.git
cd ~/ros2_ws
colcon build --packages-select laser_line_extraction
source install/setup.bash
```

## Usage

Modify a copy of `example.launch.py` to suit your setup, then launch with:

```bash
ros2 launch laser_line_extraction example.launch.py
```

## Messages

Laser Line Extraction has two message types:

#### LineSegment.msg
```
float32 radius
float32 angle
float32[4] covariance
float32[2] start
float32[2] end
```
`radius` (m) and `angle` (rad) are the polar parameterization of the line segment. `covariance` is the 2x2 covariance matrix of `radius` and `angle` (listed in row-major order). `start` and `end` are the (x, y) coordinates of the endpoints of the line segment.

#### LineSegmentList.msg
```
std_msgs/Header header
LineSegment[] line_segments
```
An array of LineSegment messages with a header.

## Topics

### Subscribed topics
- `scan` ([sensor_msgs/LaserScan](https://github.com/ros2/common_interfaces/blob/rolling/sensor_msgs/msg/LaserScan.msg))
  - The name of this topic can be configured (see Parameters).

### Published topics
- `line_segments` (laser\_line\_extraction/LineSegmentList)
  - A list of line segments extracted from a laser scan.
- `line_markers` ([visualization_msgs/Marker](https://github.com/ros2/common_interfaces/blob/rolling/visualization_msgs/msg/Marker.msg))
  - (optional) Markers for visualizing the extracted lines in RViz2. Enabled via `publish_markers` parameter.

## Parameters

The parameters are listed in alphabetical order.

- `bearing_std_dev` (default: 0.001)
  - The standard deviation of bearing uncertainty in the laser scans (rad).
- `frame_id` (default: "laser")
  - The frame in which the line segments are published.
- `frequency` (default: 25.0)
  - The rate (Hz) at which line extraction is performed and results are published.
- `least_sq_angle_thresh` (default: 0.0001)
  - Change in angle (rad) threshold to stop iterating least squares (`least_sq_radius_thresh` must also be met).
- `least_sq_radius_thresh` (default: 0.0001)
  - Change in radius (m) threshold to stop iterating least squares (`least_sq_angle_thresh` must also be met).
- `max_line_gap` (default: 0.4)
  - The maximum distance between two points in the same line (m).
- `max_range` (default: 10000.0)
  - Points farther than this are ignored (m).
- `min_line_length` (default: 0.5)
  - Lines shorter than this are not published (m).
- `min_line_points` (default: 9)
  - Lines with fewer points than this are not published.
- `min_range` (default: 0.4)
  - Points closer than this are ignored (m).
- `min_split_dist` (default: 0.05)
  - Minimum distance between two points to trigger a split during the split-and-merge step (m).
- `outlier_dist` (default: 0.05)
  - Points that are at least this distance from all neighbours are considered outliers (m).
- `publish_markers` (default: false)
  - Whether or not line markers are published for RViz2 visualization.
- `range_std_dev` (default: 0.02)
  - The standard deviation of range uncertainty in the laser scans (m).
- `scan_topic` (default: "scan")
  - The LaserScan topic to subscribe to.

## Verification

```bash
# Check message types
ros2 interface show laser_line_extraction/msg/LineSegmentList

# Monitor output topics
ros2 topic list
ros2 topic echo /line_segments
ros2 topic echo /line_markers
```

## ROS1 vs ROS2 Changes

| Item | ROS1 | ROS2 |
|------|------|------|
| Build system | catkin | ament_cmake |
| Node API | `ros::NodeHandle` | `rclcpp::Node` |
| Message include | `laser_line_extraction/LineSegmentList.h` | `laser_line_extraction/msg/line_segment_list.hpp` |
| Array type | `boost::array` | `std::array` |
| Launch files | XML (`.launch`) | Python (`.launch.py`) |
| Logging | `ROS_DEBUG()` | `RCLCPP_DEBUG(get_logger(), ...)` |

## References
[1] S. T. Pfister, S. I. Roumeliotis, and J. W. Burdick, "Weighted line fitting algorithms for mobile robot map building and efficient data representation" in Proc. IEEE Intl. Conf. on Robotics and Automation (ICRA), Taipei, Taiwan, 14-19 Sept., 2003.
