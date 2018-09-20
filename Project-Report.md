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

We began by just testing the object detection capabilities of the model on a single static image saved on disk before integrating the camera or streaming in video. This allowed us to learn the API for OpenCV and picamera python libraries.

Once we had basic object detection running on the pi, we began implementing the supporting code for reading images from the camera and feeding it into the detection model.

## Obstacles Along The Way

We struggled the most with trying to take the pre-trained weights for mobilenet version 2 and feeding them to OpenCV along with the graph topology file for it to run inference. The main challange was the fact that the pre-trained network only supplied us with a binary encoded protobuf file of the weights, but OpenCV only accepted a plaintext UTF-8 encoding of the protocol buffer. For resolving this issue, we had to go through the OpenCV codebase and find a python script means specifically for this purpose. Another obstacle in this path was that we could not do this on the pi zero as directly either, since its meager CPU power was not enough to build OpenCV from source in any reasonable amount of time. We therefore had to build OpenCV on another computer, and then convert the protocol butter from binary to text using the script. 