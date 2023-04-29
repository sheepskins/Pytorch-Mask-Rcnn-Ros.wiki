# ROS Wrapper for Pytorch Implementation of Mask RCNN

This repository contains a ROS wrapper for the Pytorch implementation of Mask RCNN, a deep learning model for object detection and instance segmentation. The wrapper allows users to easily use the Mask RCNN model within a ROS environment.

## Requirements

- ROS (tested on Kinetic and Melodic)
- Pytorch (tested on version 1.7.0)
- torchvision (tested on version 0.8.1)

## Installation

1. Clone this repository into your catkin workspace:

```
cd ~/catkin_ws/src
git clone https://github.com/<username>/<repository>.git
```

2. Build your catkin workspace:

```
cd ~/catkin_ws
catkin_make
```

## Usage

To use the Mask RCNN model within a ROS environment, simply launch the `mask_rcnn_ros_node`:

```
roslaunch mask_rcnn_ros mask_rcnn_ros.launch
```

The node subscribes to an RGB image topic and publishes a topic with the detected objects and their segmentations. You can modify the input and output topics in the launch file.

## Contributing

Contributions to this project are welcome! If you find any issues or have any suggestions, please feel free to open an issue or pull request.

## Contributors

This project is heavily based on the Ros for Tensorflow 1 Mask RCNN by XXX and the Pytorch Mask RCNN implementation by XXX. 

## License

This project is licensed under the BSD License - see the [LICENSE.md](LICENSE.md) file for details.