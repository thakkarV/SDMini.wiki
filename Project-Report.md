# SDMini Project Report

## Hardware Details
Serial Number and CPU Info: 
```
Serial Number = 0x0000000024CB3DFD
Architecture:          armv6l
Byte Order:            Little Endian
CPU(s):                1
On-line CPU(s) list:   0
Thread(s) per core:    1
Core(s) per socket:    1
Socket(s):             1
Model:                 7
Model name:            ARMv6-compatible processor rev 7 (v6l)
CPU max MHz:           1000.0000
CPU min MHz:           700.0000
BogoMIPS:              697.95
Flags:                 half thumb fastmult vfp edsp java tls
```

## Planning and Process

We started by considering what software we could use that would give us acceptable results while being lightweight enough to be run on the raspberry pi zero's modest compute capability.

Initially we considered implementing a lightweight CNN ourselves and training it since it would be relatively quick for us considering our machine learning background. Once we looked into the hardware support for the pi zero however, we quickly realized that we could not natively build and run TensorFlow on the pi zero as it is not officially supported.

This lead us in the direction of using OpenCV on the pi since it has a easy to use wrapper for python that can integrate really well with the python library for the camera as well. Upon further consideration, we even found pre-trained mobilenet version 2 network on the tensorflow git repository. This simple object detection deep neural network was meant for low power mobile devices like the pi zero, so it fit our use case perfectly.

## Implementation

Our development process was completely modular -- we built and tested various components of the project separately and then pieced everything together at the end.

First, we got the picamera to capture images rapidly using the video port, trading off for the quality of the image. Next, we built the inference model. For this stage, we explored several models that have been proven to work well with limited hardware resources. After some deliberation and experimentation, we ended up using Mobilenetv2 SSDlite model. After building/loading the inference graph in OpenCV, we tested the object detection capabilities of the model on a single static image saved on disk. Lastly, we integrated the video streaming (actually just continuous image captures) from the camera with the object detection model.

We even took it to the next level by adding support to read a video file from disk and run object detection on it, frame by frame.
Once we had basic object detection running on the pi, we began implementing the supporting code for reading images from the camera and feeding it into the detection model.

## Building and Running The Code
There is not build process for the code, all one needs to do to run the code is have python installed and added to path on the system, clone the repository and then run the main.py file.

## Output of Final Code and performance
The final code write the data onto the standard output stream in the CSV format so that it can be piped into a file and then later analysed offline. Each frame processed is output as a single line on the stdout stream and has the following format:
`{DateTime of detection}, {Number of Cars Detected} \n`

If we plot this CSV data with date and time as the independent variable and number of cars as the dependent variable, we get the desired frequency of cars over time. This can be used to estimate traffic over time for example as one of the possible explanation.

Overall the object detector works reasonably accurately considering the hardware it runs on. We get an average of one frame processed every 5-10 seconds. Considering this is from a highly optimized 

## Obstacles Along The Way
We struggled the most with trying to take the pre-trained weights for mobilenet version 2 and feeding them to OpenCV along with the graph topology file for it to run inference. The main challenge was the fact that the pre-trained network only supplied us with a binary encoded protobuf file of the weights, but OpenCV only accepted a plaintext UTF-8 encoding of the protocol buffer. For resolving this issue, we had to go through the OpenCV codebase and find a python script means specifically for this purpose. Another obstacle in this path was that we could not do this on the pi zero as directly either, since its meager CPU power was not enough to build OpenCV from source in any reasonable amount of time. We therefore had to build OpenCV on another computer, and then convert the protocol butter from binary to text using the script. 

## Project Contributions
Both teammates had equal contributions to the project. The specific division of tasks was as follows:

Karanraj - Pi setup (OS, ssh, opencv), optimizing code, test/debug

Vijay - Tensorflow inference graph, codebase structuring, test/debug