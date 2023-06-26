# ROS Wrapper for Pytorch Implementation of Mask RCNN

This repository contains a ROS wrapper for the Pytorch implementation of Mask RCNN, a deep-learning model for object detection and instance segmentation. The wrapper allows users to easily use the Mask RCNN model within a ROS environment.

## Requirements

- ROS (tested on Noetic)
- Pytorch (tested on version 1.7.0)
- torchvision (tested on version 0.8.1)

## Installation

1. Clone this repository into your catkin workspace:

```
cd ~/catkin_ws/src
git clone git@github.com:sheepskins/Pytorch-Mask-Rcnn-Ros.git
```

2. Build your catkin workspace:

```
cd ~/catkin_ws
catkin_make
```

## Usage

To use the Mask RCNN model within a ROS environment, launch the infer node or the infer service:

```
rosrun mask_rcnn infer_service.py
rosrun mask_rcnn infer_node.py
```

The node subscribes to an RGB image topic and publishes a topic with the detected objects and their segmentations. You can modify the input and output topics in the python file.

The service will take in an RGB image message and return the masks, labels and bounding boxes for any detection.

## Contributing

Contributions to this project are welcome! If you find any issues or have any suggestions, please feel free to open an issue or pull request.

## Contributors

This project is heavily based on the Ros for Tensorflow 1 Mask RCNN by XXX and the Pytorch Mask RCNN implementation by XXX. 

## License

This project is licensed under the BSD License - see the [LICENSE.md](LICENSE.md) file for details.