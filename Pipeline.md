<span class="c32">SSD Tracker Pipeline</span>

<span class="c0"></span>

<span class="c0"></span>

<span class="c32">Prepared by</span>

<span class="c32">Muhammad Abdullah Sumbal</span>

<span class="c0"></span>

<span class="c32">Summer SURE Project</span>

<span class="c32">2018-07-04</span>

* * *

<span class="c0"></span>

<span class="c32">Table of Contents</span>

<span class="c0"></span>

<span class="c0"></span>

<span class="c22">[Introduction:](#h.1u8ba0qqlual)</span><span class="c22">        </span><span class="c22">[2](#h.1u8ba0qqlual)</span>

<span class="c22">[Abbreviations and Definitions:](#h.3xon0ajayw2v)</span><span class="c22">        </span><span class="c22">[2](#h.3xon0ajayw2v)</span>

<span class="c22">[Objective and Background:](#h.gnkvjxnrelok)</span><span class="c22">        </span><span class="c22">[3](#h.gnkvjxnrelok)</span>

<span class="c22">[Pipeline Process:](#h.tlze243lc0fr)</span><span class="c22">        </span><span class="c22">[4](#h.tlze243lc0fr)</span>

<span>[Overview:](#h.ihrt93rhwrji)</span><span>        </span><span>[4](#h.ihrt93rhwrji)</span>

<span>[Fame modification:](#h.rmtvsid5ghwo)</span><span>        </span><span>[6](#h.rmtvsid5ghwo)</span>

<span>[Detection:](#h.76f166icmjo3)</span><span>        </span><span>[8](#h.76f166icmjo3)</span>

<span>[Tracking:](#h.jvknfubx6whi)</span><span>        </span><span>[11](#h.jvknfubx6whi)</span>

<span>[Counting:](#h.bcr1c8w3r2jw)</span><span>        </span><span>[14](#h.bcr1c8w3r2jw)</span>

<span>[Drawing & Writing:](#h.d3zp0b1f6663)</span><span>        </span><span>[16](#h.d3zp0b1f6663)</span>

<span class="c0"></span>

<span class="c0"></span>

<span class="c0"></span>

<span class="c0"></span>

<span class="c0"></span>

## <span class="c37"></span>

* * *

## <span class="c37"></span>

## <span class="c37">Introduction:</span>

<span class="c0">SSD tracker is a program that can count and track detected objects using SSD algorithm in a video stream/file. This document explains the pipeline process of SSD Tracker program. The pipeline gives an overview of detection, tracking and counting along with other components used in this program. Input parameters and outputs are also listed with expected values for each component.</span>

<span class="c0"></span>

## <span class="c37">Abbreviations and Definitions:</span>

<a id="t.829de65ab77b482c04543de611918eb8a077e011"></a><a id="t.0"></a>

<table class="c29">

<tbody>

<tr class="c7">

<td class="c25" colspan="1" rowspan="1">

<span class="c0">SSD:</span>

</td>

<td class="c27" colspan="1" rowspan="1">

<span class="c0">Single Shot Multibox Detector. This is a detection method that uses deep neural networks.</span>

</td>

</tr>

<tr class="c7">

<td class="c25" colspan="1" rowspan="1">

<span class="c0">Detection</span>

</td>

<td class="c27" colspan="1" rowspan="1">

<span class="c0">Classify an object.</span>

</td>

</tr>

<tr class="c7">

<td class="c25" colspan="1" rowspan="1">

<span class="c0">Tracking</span>

</td>

<td class="c27" colspan="1" rowspan="1">

<span class="c0">Track the detected objects in consecutive video frames.</span>

</td>

</tr>

<tr class="c7">

<td class="c25" colspan="1" rowspan="1">

<span class="c0">Counting</span>

</td>

<td class="c27" colspan="1" rowspan="1">

<span class="c0">Counting the number of tracked objects crossing the counting line.</span>

</td>

</tr>

<tr class="c7">

<td class="c25" colspan="1" rowspan="1">

<span class="c0">Counting line</span>

</td>

<td class="c27" colspan="1" rowspan="1">

<span class="c0">Imaginary line drawn by the user on the frame to count objects.</span>

</td>

</tr>

<tr class="c7">

<td class="c25" colspan="1" rowspan="1">

<span class="c0">Dataset</span>

</td>

<td class="c27" colspan="1" rowspan="1">

<span class="c0">Set of images used to train the model.</span>

</td>

</tr>

<tr class="c7">

<td class="c25" colspan="1" rowspan="1">

<span class="c0">Model</span>

</td>

<td class="c27" colspan="1" rowspan="1">

<span class="c0">Complex mathematical functions for detecting objects</span>

</td>

</tr>

<tr class="c7">

<td class="c25" colspan="1" rowspan="1">

<span class="c0">Weight</span>

</td>

<td class="c27" colspan="1" rowspan="1">

<span class="c0">Parameters and coefficient for variables used in the model.</span>

</td>

</tr>

<tr class="c7">

<td class="c25" colspan="1" rowspan="1">

<span class="c0">Path</span>

</td>

<td class="c27" colspan="1" rowspan="1">

<span class="c0">Trajectory points of the detected object on the frame.</span>

</td>

</tr>

<tr class="c7">

<td class="c25" colspan="1" rowspan="1">

<span class="c0">Caffe</span>

</td>

<td class="c27" colspan="1" rowspan="1">

<span class="c0">Deep learning framework which is used for running and training SSD.</span>

</td>

</tr>

<tr class="c7">

<td class="c25" colspan="1" rowspan="1">

<span class="c0">OpenCV</span>

</td>

<td class="c27" colspan="1" rowspan="1">

<span class="c0">Computer vision library with deep neural network support.</span>

</td>

</tr>

<tr class="c7">

<td class="c25" colspan="1" rowspan="1">

<span class="c0">Tensorflow</span>

</td>

<td class="c27" colspan="1" rowspan="1">

<span class="c0">Computer vision library with deep neural network support.</span>

</td>

</tr>

<tr class="c7">

<td class="c25" colspan="1" rowspan="1">

<span class="c0"></span>

</td>

<td class="c27" colspan="1" rowspan="1">

<span class="c0"></span>

</td>

</tr>

<tr class="c7">

<td class="c25" colspan="1" rowspan="1">

<span class="c0"></span>

</td>

<td class="c27" colspan="1" rowspan="1">

<span class="c0"></span>

</td>

</tr>

<tr class="c7">

<td class="c25" colspan="1" rowspan="1">

<span class="c0"></span>

</td>

<td class="c27" colspan="1" rowspan="1">

<span class="c0"></span>

</td>

</tr>

<tr class="c7">

<td class="c25" colspan="1" rowspan="1">

<span class="c0"></span>

</td>

<td class="c27" colspan="1" rowspan="1">

<span class="c0"></span>

</td>

</tr>

</tbody>

</table>

<span class="c0"></span>

## <span class="c37">Objective and Background:</span>

<span>The main purpose of the SDD tracker is to count the number of people, dogs and bicycles passing in a video file. There are multiple ways to achieve this task. A lot of work has been done by using background and foreground subtraction. However, SSD Tracker program requirement stated the program must only count people, dog and bicycles. Therefore, It is necessary to use a detection algorithm. There are many detection algorithms. However, SSD Tracker program requirement stated that detection should be achieved by SSD</span><sup>[[1]](#ftnt1)</sup><span class="c0">. SSD is a detection method that uses deep neural network for multiple categories. SSD implementation can run on different deep neural network including tensorflow, caffe and opencv. SSD Tracker program uses caffe to run SSD models which in our test proved to be the fastest.</span>

<span class="c0"></span>

<span>SSD is run on every single video frame because the input to the SSD Tracker program is a video file. A tracking algorithms is used to track the detected objects in consecutive frames. SSD Tracker program uses a tracking implementation of Multitarget-tracker project</span><sup>[[2]](#ftnt2)</sup><span class="c0">. The Multitarget-tracker project uses Hungarian algorithm and Kalman filter to track objects. More details about detection and tracking are discussed under the pipeline heading. The image below shows the detection, tracking and counting working together.  </span>

<span class="c0"></span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 440.69px;">![](images/image9.png)</span>

## <span class="c37">Pipeline Process:</span>

<span class="c0">This section explains functionality and interconnectivity of each component.  It also list the input parameter and outputs with there expected values.</span>

### <span class="c38">Overview:</span>

<span class="c0"></span>

<span class="c0">The main input to the SSD Tracker program is a video file or stream and the output is the same video with modified frames. SSD Tracker draws boxes, lines and labels on the output video. The image below illustrate the modified frame.</span>

<span class="c0"></span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 189.33px;">![](images/image3.png)</span>

<span class="c0"></span>

<span class="c0"></span>

<span class="c0">The program reads one video frame at a time and that frame is processed and stitched together into a video output file. This cycle continues until all frames are read in the input video file. The program has three main components detection, tracking and counting. The components are executed in the following order</span>

1.  <span class="c0">Detection</span>
2.  <span class="c0">Tracking</span>
3.  <span class="c0">Counting</span>

<span class="c0"></span>

<span class="c0">The image below shows how three main components are connected along with other components.</span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 396.53px;">![](images/image1.png)</span>

<span class="c0"></span>

<span class="c0">All components are explained in the following headings. Each heading describes the function of the component along with there input parameters and outputs.</span>

<span class="c0"></span>

### <span class="c38">Fame modification:</span>

<span class="c0">This component is responsible for preparing the input video frame before applying detection. The frame is cropped into a desired area of interest. This step is necessary because it helps eliminate the extra objects in the frame. For example, the frame below is an unmodified frame of a video.</span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 369.23px;">![](images/image4.png)</span><span class="c0"> </span>

<span class="c0"></span>

<span class="c0">If we are only interested in the entrance area on the right side of the frame, we need to crop the following frame.</span>

<span class="c0"></span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 623.00px; height: 578.42px;">![](images/image7.png)</span>

<span class="c0"></span>

<span class="c0">This cropped frame above is the output of Frame modification component. This way the program can ignore the rest of the frame. This also helps improve the processing time for the rest of the program because the program has to run other components on fewer pixels after cropping.</span>

<span class="c0"></span>

<span class="c0">Input parameters:</span>

<a id="t.f5ab75c03a8936c78593f29caebfab54d3e7d6de"></a><a id="t.1"></a>

<table class="c29">

<tbody>

<tr class="c7">

<td class="c43" colspan="1" rowspan="1">

<span class="c0">1</span>

</td>

<td class="c44" colspan="1" rowspan="1">

<span class="c0">Input frame from the video file:</span>

</td>

<td class="c52" colspan="1" rowspan="1">

<span class="c0">Raw frame from the input video file.</span>

</td>

</tr>

<tr class="c7">

<td class="c43" colspan="1" rowspan="1">

<span class="c0">2</span>

</td>

<td class="c44" colspan="1" rowspan="1">

<span class="c0">Location of the area of interest:</span>

</td>

<td class="c52" colspan="1" rowspan="1">

<span class="c0">This parameters needs three values.</span>

1.  <span class="c0">Point coordinate</span>
2.  <span class="c0">Width</span>
3.  <span class="c0">Height</span>

<span class="c0"></span>

<span class="c0">The point coordinate will be the top left corner of a rectangle. The rectangle shape of the rectangle is defined by the width and height. This rectangle is used to crop the frame.</span>

</td>

</tr>

</tbody>

</table>

<span class="c0"></span>

<span class="c0"></span>

<span class="c0">Output:</span>

<a id="t.2937ec3467d7ad092896d3cb541a5b0ce3982aa6"></a><a id="t.2"></a>

<table class="c29">

<tbody>

<tr class="c7">

<td class="c43" colspan="1" rowspan="1">

<span class="c0">1</span>

</td>

<td class="c42" colspan="1" rowspan="1">

<span class="c0">Copped frame:</span>

</td>

<td class="c19" colspan="1" rowspan="1">

<span class="c0">Interested area cropped into a new frame.</span>

<span class="c0"></span>

<span class="c0"></span>

</td>

</tr>

</tbody>

</table>

<span class="c0">Expected values for input parameters and output:</span>

<span class="c0"></span>

<a id="t.03a471b7fdca66049efb294e0ab350a55e4165df"></a><a id="t.3"></a>

<table class="c29">

<tbody>

<tr class="c7">

<td class="c39" colspan="1" rowspan="1">

<span class="c0">1</span>

</td>

<td class="c45" colspan="1" rowspan="1">

<span class="c0">Input frame from the video file:</span>

</td>

<td class="c47" colspan="1" rowspan="1">

<span class="c0">Any video frame stored by Mat (an OpenCV object) which represents a n-dimensional dense numerical single-channel or multi-channel array.</span>

</td>

</tr>

<tr class="c7">

<td class="c39" colspan="1" rowspan="1">

<span class="c0">2</span>

</td>

<td class="c45" colspan="1" rowspan="1">

<span class="c0">Location of the area of interest:</span>

</td>

<td class="c47" colspan="1" rowspan="1">

1.  <span class="c0">Coordinate point: This point should be within the frame rows and columns. For example if the frame is 300 x 200, then the point coordinate x-axis value should range from 0 to 300 and y-axis value should range from 0 to 200.</span>
2.  <span class="c0">Width: Once the coordinate point is set, width represent the wide of the rectangle on the x-axis</span>
3.  <span class="c0">Height: height is the length of the rectangle on the y axis.</span>

</td>

</tr>

<tr class="c7">

<td class="c39" colspan="1" rowspan="1">

<span class="c0">3</span>

</td>

<td class="c45" colspan="1" rowspan="1">

<span class="c0">Cropped Frame</span>

</td>

<td class="c47" colspan="1" rowspan="1">

<span class="c0">A frame stored by Mat (an OpenCV object) which represents a n-dimensional dense numerical single-channel or multi-channel array.</span>

</td>

</tr>

</tbody>

</table>

<span class="c0"></span>

<span class="c0"></span>

<span class="c0"> </span>

### <span class="c38">Detection:</span>

<span class="c0">SSD algorithm is pre-trained in advance on a dataset with different classes to detect objects. For example SSD can be trained on a large number of dog images. In this example large number of images is a dataset and dog is a class. The result of training a SSD algorithm produces model and weight files. SSD Tracker program uses model file and weight file to run the detection to identify object class name, object confidence, object location in a frame. There can be multiple objects in a frame so all detected objects are returned in an list. For example a person is detected in the image below.</span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 561.52px;">![](images/image6.png)</span>

<span class="c0"></span>

<span class="c0"></span>

<span class="c0">Object confidence is the probability of an object belonging to a certain class determined by SSD. In this example, SSD is 78.0781 % sure that the the detected object is from a class category of 15.0\. 15.0 is the label name which corresponds to person in the label map file. Label map file contains label names for all the classes that the SSD is trained on. Object Location is the pixel position of the rectangle box (shown in a green box in the image above) around the detected object in a frame.</span>

<span class="c0"></span>

<span class="c0">This component can limit the number of object classes detected. For example, the program can be configured to only detect dogs. This component can also ignore detected objects if the confidence percentages are below the threshold percentage input parameter. These two configurations might help reduce load on the program because fewer object are detected and less information is transferred to following components to be processed.</span>

<span class="c0"></span>

<span class="c0">Input parameters:</span>

<a id="t.21e8e46e1dc93bfef6d7f3b4c4105d6b508c5761"></a><a id="t.4"></a>

<table class="c29">

<tbody>

<tr class="c7">

<td class="c17" colspan="1" rowspan="1">

<span class="c0">1</span>

</td>

<td class="c26" colspan="1" rowspan="1">

<span class="c0">Model file</span>

</td>

<td class="c21" colspan="1" rowspan="1">

<span class="c0">A trained deep neural network file for SSD.</span>

</td>

</tr>

<tr class="c7">

<td class="c17" colspan="1" rowspan="1">

<span class="c0">2</span>

</td>

<td class="c26" colspan="1" rowspan="1">

<span class="c0">Weight file</span>

</td>

<td class="c21" colspan="1" rowspan="1">

<span class="c0">A file containing variable coefficient and parameters for model file.</span>

</td>

</tr>

<tr class="c7">

<td class="c17" colspan="1" rowspan="1">

<span class="c0">3</span>

</td>

<td class="c26" colspan="1" rowspan="1">

<span class="c0">Label map file</span>

</td>

<td class="c21" colspan="1" rowspan="1">

<span class="c0">A file containing object class label names along with corresponding real names.</span>

</td>

</tr>

<tr class="c7">

<td class="c17" colspan="1" rowspan="1">

<span class="c0">4</span>

</td>

<td class="c26" colspan="1" rowspan="1">

<span class="c0">Threshold value:</span>

</td>

<td class="c21" colspan="1" rowspan="1">

<span class="c0">Confidence percentage of detected objects must exceed this value to be reported as a detected object.</span>

</td>

</tr>

<tr class="c7">

<td class="c17" colspan="1" rowspan="1">

<span class="c0">5</span>

</td>

<td class="c26" colspan="1" rowspan="1">

<span class="c0">Desired objects:</span>

</td>

<td class="c21" colspan="1" rowspan="1">

<span class="c0">List of object classes to be detected.</span>

</td>

</tr>

<tr class="c7">

<td class="c17" colspan="1" rowspan="1">

<span class="c0">6</span>

</td>

<td class="c26" colspan="1" rowspan="1">

<span class="c0">Cropped frame:</span>

</td>

<td class="c21" colspan="1" rowspan="1">

<span class="c0">Interested area cropped into a new frame (output of the Frame modification component).</span>

</td>

</tr>

</tbody>

</table>

<span class="c0"></span>

<span class="c0">Output:</span>

<span class="c0"></span>

<span class="c0"></span>

<a id="t.6dd5a0a3e40c93659354678f325e13566dd278fe"></a><a id="t.5"></a>

<table class="c29">

<tbody>

<tr class="c7">

<td class="c55" colspan="1" rowspan="1">

<span class="c0">1</span>

</td>

<td class="c46" colspan="1" rowspan="1">

<span class="c0">Confidence:</span>

</td>

<td class="c50" colspan="1" rowspan="1">

<span class="c0">The probability of an object belonging to a certain class determined by SSD</span>

</td>

</tr>

<tr class="c7">

<td class="c55" colspan="1" rowspan="1">

<span class="c0">2</span>

</td>

<td class="c46" colspan="1" rowspan="1">

<span class="c0">Location:</span>

</td>

<td class="c50" colspan="1" rowspan="1">

<span class="c0">Rectangle boxes pixel position on the frame where the object is detected.</span>

</td>

</tr>

<tr class="c7">

<td class="c55" colspan="1" rowspan="1">

<span class="c0">3</span>

</td>

<td class="c46" colspan="1" rowspan="1">

<span class="c0">Label:</span>

</td>

<td class="c50" colspan="1" rowspan="1">

<span class="c0">Name of the class in which the object belongs.</span>

</td>

</tr>

</tbody>

</table>

<span class="c0"></span>

<span class="c0"></span>

<span class="c0">Expected values for input parameters and output:</span>

<span class="c0"></span>

<a id="t.c5c8169ce711321d4c45931a3f4eb2268eb334b7"></a><a id="t.6"></a>

<table class="c29">

<tbody>

<tr class="c7">

<td class="c17" colspan="1" rowspan="1">

<span class="c0">1</span>

</td>

<td class="c26" colspan="1" rowspan="1">

<span class="c0">Model file</span>

</td>

<td class="c21" colspan="1" rowspan="1">

<span class="c0">A .prototxt file trained on caffe.</span>

</td>

</tr>

<tr class="c7">

<td class="c17" colspan="1" rowspan="1">

<span class="c0">2</span>

</td>

<td class="c26" colspan="1" rowspan="1">

<span class="c0">Weight file</span>

</td>

<td class="c21" colspan="1" rowspan="1">

<span class="c0">A .caffemodel file trained on caffe.</span>

</td>

</tr>

<tr class="c7">

<td class="c17" colspan="1" rowspan="1">

<span class="c0">3</span>

</td>

<td class="c26" colspan="1" rowspan="1">

<span class="c0">Label map file</span>

</td>

<td class="c21" colspan="1" rowspan="1">

<span class="c0">A file containing object class label names along with corresponding real names.</span>

</td>

</tr>

<tr class="c7">

<td class="c17" colspan="1" rowspan="1">

<span class="c0">4</span>

</td>

<td class="c26" colspan="1" rowspan="1">

<span class="c0">Threshold value:</span>

</td>

<td class="c21" colspan="1" rowspan="1">

<span class="c0">This is a percentage and it can range from 0 to 1\. By default it is set to 0.5 (50 percent). At value close to 0 percent will detect most of the objects and may include many false negative. At values close to 1 (100 percent), only a few elements will be detected and may include a lot of false negatives.</span>

</td>

</tr>

<tr class="c7">

<td class="c17" colspan="1" rowspan="1">

<span class="c0">5</span>

</td>

<td class="c26" colspan="1" rowspan="1">

<span class="c0">Desired objects:</span>

</td>

<td class="c21" colspan="1" rowspan="1">

<span class="c0">An integer value, which has a range equivalent to the number of class the model can detect. For example if the model can detect 21 classes then range is from 0 to 20.</span>

</td>

</tr>

<tr class="c7">

<td class="c17" colspan="1" rowspan="1">

<span class="c0">6</span>

</td>

<td class="c26" colspan="1" rowspan="1">

<span class="c0">Cropped frame:</span>

</td>

<td class="c21" colspan="1" rowspan="1">

<span class="c0">A frame stored by Mat (an OpenCV object) which represents a n-dimensional dense numerical single-channel or multi-channel array.</span>

</td>

</tr>

<tr class="c7">

<td class="c17" colspan="1" rowspan="1">

<span class="c0">7</span>

</td>

<td class="c26" colspan="1" rowspan="1">

<span class="c0">Confidence:</span>

</td>

<td class="c21" colspan="1" rowspan="1">

<span class="c0">This is a percentage and it ranges from 0 to 1.</span>

</td>

</tr>

<tr class="c7">

<td class="c17" colspan="1" rowspan="1">

<span class="c0">8</span>

</td>

<td class="c26" colspan="1" rowspan="1">

<span class="c0">Location:</span>

</td>

<td class="c21" colspan="1" rowspan="1">

<span class="c0">Location is given by 4 values which corresponds to frame row and column numbers.</span>

1.  <span class="c0">Left bottom column number (on x-axis)</span>
2.  <span class="c0">Left bottom row number (on y-axis)</span>
3.  <span class="c0">Right top column number (on x-axis)</span>
4.  <span class="c0">Right top row number (on y-axis)</span>

<span class="c0"></span>

</td>

</tr>

<tr class="c7">

<td class="c17" colspan="1" rowspan="1">

<span class="c0">9</span>

</td>

<td class="c26" colspan="1" rowspan="1">

<span class="c0">Label:</span>

</td>

<td class="c21" colspan="1" rowspan="1">

<span class="c0">Depending on the number of classes the model can detect. For example if the can detect 21 classes, then the label can range from 0 to 20.</span>

</td>

</tr>

</tbody>

</table>

<span class="c0"></span>

### <span class="c38">Tracking:</span>

<span>SSD tracking uses a tracking implementation from Multitarget-Tracking</span><sup>[[3]](#ftnt3)</sup><span> project. The main function of tracking is to figure out if detected objects in two consecutive frame are same or different objects. First the detected object path is predicted using Kalman filter</span><sup>[[4]](#ftnt4)</sup><span>. Then predicted path is compared with the actual path (which is the location output from the detection component) in the next frame. If the distance between them is less than</span> <span class="c40">max distance</span><span> input parameter than it is declared as the same object as in the previous frame otherwise it is declared as a new object. This object assignment is done by the Hungarian algorithm</span><sup>[[5]](#ftnt5)</sup><span>. The tracking also has to resolve collisions problems. Collision happens when a previously detected object is not detection in the current frame and it is considered lost. Tracking component keeps predicting the path of the lost object until a certain number of frames defined by the</span> <span class="c40">maximum allowed skipped frames</span><span class="c0"> input parameter or the object is found again. The image below shows a path of two tracked object.</span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 450.67px;">![](images/image2.png)</span>

<span class="c0">In the example above, there is a occlusion and the person behind the little girl is not detected. The tracking algorithm is predicting the path for the lost person and It will keep predicting path for maximum allowed skipped frames input parameter before removing the path history. Tracking component makes sure that only the recent number of trajectory points in a path are saved which is defined by the maximum trace length input parameter. Path is shown is by the lines leading to the boxes centre in the example shown above.</span>

<span class="c0"></span>

<span class="c0"></span>

<span class="c0">Input parameters:</span>

<a id="t.cc250c0673cd8254a5831d2c07ef6435243aae6c"></a><a id="t.7"></a>

<table class="c29">

<tbody>

<tr class="c7">

<td class="c10" colspan="1" rowspan="1">

<span class="c0">1</span>

</td>

<td class="c18" colspan="1" rowspan="1">

<span class="c0">Location:</span>

</td>

<td class="c8" colspan="1" rowspan="1">

<span class="c0">Detected object rectangle boxes pixel position (output from detection component).</span>

</td>

</tr>

<tr class="c7">

<td class="c10" colspan="1" rowspan="1">

<span class="c0">2</span>

</td>

<td class="c18" colspan="1" rowspan="1">

<span>Delta time for Kalman filter</span><sup>[[a]](#cmnt1)</sup><sup>[[b]](#cmnt2)</sup><span class="c0">:</span>

</td>

<td class="c8" colspan="1" rowspan="1">

<span class="c0"></span>

</td>

</tr>

<tr class="c7">

<td class="c10" colspan="1" rowspan="1">

<span class="c0">3</span>

</td>

<td class="c18" colspan="1" rowspan="1">

<span>Acceleration noise magnitude for Kalman filter</span><sup>[[c]](#cmnt3)</sup><sup>[[d]](#cmnt4)</sup><span class="c0">:</span>

</td>

<td class="c8" colspan="1" rowspan="1">

<span class="c0"></span>

</td>

</tr>

<tr class="c7">

<td class="c10" colspan="1" rowspan="1">

<span class="c0">4</span>

</td>

<td class="c18" colspan="1" rowspan="1">

<span class="c0">Max distance:</span>

</td>

<td class="c8" colspan="1" rowspan="1">

<span class="c0">Distance threshold between predicted and actual path</span>

</td>

</tr>

<tr class="c7">

<td class="c10" colspan="1" rowspan="1">

<span class="c0">5</span>

</td>

<td class="c18" colspan="1" rowspan="1">

<span class="c0">Maximum allowed skipped frames:</span>

</td>

<td class="c8" colspan="1" rowspan="1">

<span class="c0">Number of frames to keep predicting path of the lost objects.</span>

</td>

</tr>

<tr class="c7">

<td class="c10" colspan="1" rowspan="1">

<span class="c0">6</span>

</td>

<td class="c18" colspan="1" rowspan="1">

<span class="c0">Maximum trace length:</span>

</td>

<td class="c8" colspan="1" rowspan="1">

<span class="c0">Number of frames to keep track of the previous trajectory points in a path.</span>

</td>

</tr>

</tbody>

</table>

<span class="c0"></span>

<span class="c0">Output:</span>

<a id="t.f81d7b32395a13bce6f89e4f426d773038eda338"></a><a id="t.8"></a>

<table class="c29">

<tbody>

<tr class="c7">

<td class="c10" colspan="1" rowspan="1">

<span class="c0">1</span>

</td>

<td class="c16" colspan="1" rowspan="1">

<span class="c0">Predicted path:</span>

</td>

<td class="c60" colspan="1" rowspan="1">

<span class="c0">Path predicated by the tracking algorithm based on the detected object’s location information.</span>

</td>

</tr>

</tbody>

</table>

<span class="c0">Expected values for input parameters and output:</span>

<span class="c0"></span>

<a id="t.e41c65d07408ea91abb0aaa3d4f3078eb8d1958d"></a><a id="t.9"></a>

<table class="c29">

<tbody>

<tr class="c7">

<td class="c10" colspan="1" rowspan="1">

<span class="c0">1</span>

</td>

<td class="c18" colspan="1" rowspan="1">

<span class="c0">Location:</span>

</td>

<td class="c8" colspan="1" rowspan="1">

<span class="c0">Location is given by values which corresponds to frame row and column numbers.</span>

1.  <span class="c0">Left bottom column number (on x-axis)</span>
2.  <span class="c0">Left bottom row number (on y-axis)</span>
3.  <span class="c0">Right top column number (on x-axis)</span>
4.  <span class="c0">Right top row number (on y-axis)</span>

<span class="c0"></span>

<span class="c0"></span>

</td>

</tr>

<tr class="c7">

<td class="c10" colspan="1" rowspan="1">

<span class="c0">2</span>

</td>

<td class="c18" colspan="1" rowspan="1">

<span>Delta time for Kalman filter</span><sup>[[e]](#cmnt5)</sup><sup>[[f]](#cmnt6)</sup><span class="c0">:</span>

</td>

<td class="c8" colspan="1" rowspan="1">

<span class="c0"></span>

</td>

</tr>

<tr class="c7">

<td class="c10" colspan="1" rowspan="1">

<span class="c0">3</span>

</td>

<td class="c18" colspan="1" rowspan="1">

<span>Acceleration noise magnitude for Kalman filter</span><sup>[[g]](#cmnt7)</sup><sup>[[h]](#cmnt8)</sup><span class="c0">:</span>

</td>

<td class="c8" colspan="1" rowspan="1">

<span class="c0"></span>

</td>

</tr>

<tr class="c7">

<td class="c10" colspan="1" rowspan="1">

<span class="c0">4</span>

</td>

<td class="c18" colspan="1" rowspan="1">

<span class="c0">Max distance:</span>

</td>

<td class="c8" colspan="1" rowspan="1">

<span class="c0">This input depends on the frame size and frame rate of the video. The input also should not exceed the frame width or height. 0 value means that the predicted path and actual matches exactly on the dot for an object to be tracked. 100 value means that if the predicted trajectory point in a path is with in 100 pixels away from actual position, then it is the same object in the two consecutive frames.  </span>

</td>

</tr>

<tr class="c7">

<td class="c10" colspan="1" rowspan="1">

<span class="c0">5</span>

</td>

<td class="c18" colspan="1" rowspan="1">

<span class="c0">Maximum allowed skipped frames:</span>

</td>

<td class="c8" colspan="1" rowspan="1">

<span class="c0">This variable depends on the how many collision happen in the video. This can range from 0 to total number of frame in video.</span>

</td>

</tr>

<tr class="c7">

<td class="c10" colspan="1" rowspan="1">

<span class="c0">6</span>

</td>

<td class="c18" colspan="1" rowspan="1">

<span class="c0">Maximum trace length:</span>

</td>

<td class="c8" colspan="1" rowspan="1">

<span class="c0">This can range from 0 to total number of frame in video.</span>

</td>

</tr>

<tr class="c7">

<td class="c10" colspan="1" rowspan="1">

<span class="c0">7</span>

</td>

<td class="c18" colspan="1" rowspan="1">

<span class="c0">Predicted path:</span>

</td>

<td class="c8" colspan="1" rowspan="1">

<span class="c0">A point on a frame. For example (100, 200). This point is always in the frame window. It can not be more than the width or height of the frame.</span>

</td>

</tr>

</tbody>

</table>

<span class="c0"></span>

### <span class="c38">Counting:</span>

<span class="c0">The main function of this component is to count the object passing a line defined by the user on the frame. There is a counter that increments every time an object crosses the counting line. Counting can be restricted to only one direction when objects cross the line (for example, only count the objects coming from from left to right). Counting can also be configured to count in both directions. Direction input parameter can be configured to set the counting direction in the program. Counting component looks at the predicted path from the tracking component output and checks if the object has crossed the line. The image shows that the person is about to cross the line.</span>

<span class="c0"></span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 384.10px;">![](images/image10.png)</span>

<span class="c0"></span>

<span class="c0">The direction in this example is set from left to right. The counting component is processing every frame to check if the object’s path has crossed the counting line. The image below shows the counter increments when the object (person) crosses the counting line.</span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 423.11px;">![](images/image5.png)</span>

<span class="c0"></span>

<span class="c0"></span>

<span class="c0">Input parameter:</span>

<span class="c0"></span>

<a id="t.33e514786878fec6976f283aa134d957bc3419e6"></a><a id="t.10"></a>

<table class="c29">

<tbody>

<tr class="c7">

<td class="c1" colspan="1" rowspan="1">

<span class="c0">1</span>

</td>

<td class="c15" colspan="1" rowspan="1">

<span class="c0">Predicted path:</span>

</td>

<td class="c20" colspan="1" rowspan="1">

<span class="c0">Path predicated by the tracking algorithm based on the detected object location information (Output from the tracking component).</span>

</td>

</tr>

<tr class="c7">

<td class="c1" colspan="1" rowspan="1">

<span class="c0">2</span>

</td>

<td class="c15" colspan="1" rowspan="1">

<span class="c0">Direction:</span>

</td>

<td class="c20" colspan="1" rowspan="1">

<span class="c0">Variable to allow counting in a certain direction.</span>

</td>

</tr>

<tr class="c31">

<td class="c1" colspan="1" rowspan="1">

<span class="c0">3</span>

</td>

<td class="c15" colspan="1" rowspan="1">

<span class="c0">Line:</span>

</td>

<td class="c20" colspan="1" rowspan="1">

<span class="c0">Coordinates of the counting line on the frame.</span>

</td>

</tr>

</tbody>

</table>

<span class="c0"></span>

<span class="c0">Output:</span>

<a id="t.2008232a3f316648f875c580966c594301b31bea"></a><a id="t.11"></a>

<table class="c29">

<tbody>

<tr class="c7">

<td class="c1" colspan="1" rowspan="1">

<span class="c0">1</span>

</td>

<td class="c51" colspan="1" rowspan="1">

<span class="c0">Counter:</span>

</td>

<td class="c56" colspan="1" rowspan="1">

<span class="c0">A variable that increments every time an object passes the counting line.</span>

</td>

</tr>

</tbody>

</table>

<span class="c0"></span>

<span class="c0">Expected values for input parameters and output:</span>

<span class="c0"></span>

<a id="t.a4d189f2d08feb2bd56af4cc5acd000b0ef8a38a"></a><a id="t.12"></a>

<table class="c29">

<tbody>

<tr class="c7">

<td class="c1" colspan="1" rowspan="1">

<span class="c0">1</span>

</td>

<td class="c15" colspan="1" rowspan="1">

<span class="c0">Predicted path:</span>

</td>

<td class="c20" colspan="1" rowspan="1">

<span class="c0">A point on a frame. For example (100, 200). This point is always in the frame window. It can not be more than the width or height of the frame.</span>

</td>

</tr>

<tr class="c7">

<td class="c1" colspan="1" rowspan="1">

<span class="c0">2</span>

</td>

<td class="c15" colspan="1" rowspan="1">

<span class="c0">Direction:</span>

</td>

<td class="c20" colspan="1" rowspan="1">

<span class="c0">Range from 0 to 2</span>

<span class="c0">0: count object moving from left to right (or top to down)</span>

<span class="c0">1: count object moving from right to left (or down to top)</span>

<span class="c0">2: count object moving from both direction.</span>

<span class="c0"></span>

</td>

</tr>

<tr class="c31">

<td class="c1" colspan="1" rowspan="1">

<span class="c0">3</span>

</td>

<td class="c15" colspan="1" rowspan="1">

<span class="c0">Line:</span>

</td>

<td class="c20" colspan="1" rowspan="1">

<span class="c0">4 points on the frame. The object has to cross two line to be sure it has passed. The first two points are the point for line 1 and the last two points are for line 2\.</span>

</td>

</tr>

<tr class="c31">

<td class="c1" colspan="1" rowspan="1">

<span class="c0">4</span>

</td>

<td class="c15" colspan="1" rowspan="1">

<span class="c0">Counter:</span>

</td>

<td class="c20" colspan="1" rowspan="1">

<span class="c0">An integer number that is equivalent to the number of objects crossing the counting line. For example if the 4 detected and tracked objects are crosses the line, the counter value is 4.</span>

</td>

</tr>

</tbody>

</table>

<span class="c0"></span>

### <span class="c38">Drawing & Writing:</span>

<span class="c0">This component is responsible for displaying information on the cropped frame outputted by the detection, tracking and counting components and it is also combines the new frames into a video file. It draws the detected objects’ location rectangle boxes, detected objects’ label names, detected objects’ confidences, tracked objects’ paths, counting line and counter incrementer on the frame of the video. The image below shows the output out the drawing component.</span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 440.69px;">![](images/image8.png)</span><span class="c0">   </span>

<span class="c0"></span>

<span class="c0">After the drawing step, the frame are combined together at frame rate defined by the FPS input parameter. The writing step also follows an encoding scheme provided by the fourcc parameter to write the combined frames to disk as a video file. This fourcc values affects the formatting of output file in terms of size and time it takes to write video to disk.</span>

<span class="c0"></span>

<span class="c0">Input parameter:</span>

<span class="c0"></span>

<a id="t.872731c1d59f1949e2057fa354a4efd898807652"></a><a id="t.13"></a>

<table class="c29">

<tbody>

<tr class="c7">

<td class="c1" colspan="1" rowspan="1">

<span class="c0">1</span>

</td>

<td class="c15" colspan="1" rowspan="1">

<span class="c0">Predicted path:</span>

</td>

<td class="c20" colspan="1" rowspan="1">

<span class="c0">Path predicated by the tracking algorithm based on the detected object location information (Output from the tracking component).</span>

</td>

</tr>

<tr class="c7">

<td class="c1" colspan="1" rowspan="1">

<span class="c0">2</span>

</td>

<td class="c15" colspan="1" rowspan="1">

<span class="c0">Counter:</span>

</td>

<td class="c20" colspan="1" rowspan="1">

<span class="c0">A variable that increments every line the object crosses the counting line (Output from the counting component).</span>

</td>

</tr>

<tr class="c7">

<td class="c1" colspan="1" rowspan="1">

<span class="c0">3</span>

</td>

<td class="c15" colspan="1" rowspan="1">

<span class="c0">Confidence:</span>

</td>

<td class="c20" colspan="1" rowspan="1">

<span class="c0">The probability that the object’s class is identified correctly by SSD (Output from the detection component).</span>

</td>

</tr>

<tr class="c7">

<td class="c1" colspan="1" rowspan="1">

<span class="c0">4</span>

</td>

<td class="c15" colspan="1" rowspan="1">

<span class="c0">Location:</span>

</td>

<td class="c20" colspan="1" rowspan="1">

<span class="c0">Rectangle boxes pixel position on the frame where the object is detected (Output from detection component).</span>

</td>

</tr>

<tr class="c7">

<td class="c1" colspan="1" rowspan="1">

<span class="c0">5</span>

</td>

<td class="c15" colspan="1" rowspan="1">

<span class="c0">Label:</span>

</td>

<td class="c20" colspan="1" rowspan="1">

<span class="c0">Name of the class in which the object belongs (Output from the detection component).</span>

</td>

</tr>

<tr class="c7">

<td class="c1" colspan="1" rowspan="1">

<span class="c0">6</span>

</td>

<td class="c15" colspan="1" rowspan="1">

<span class="c0">Cropped Frame:</span>

</td>

<td class="c20" colspan="1" rowspan="1">

<span class="c0">Interested area cropped into a new frame (Output from the Frame modification component).</span>

</td>

</tr>

<tr class="c7">

<td class="c1" colspan="1" rowspan="1">

<span class="c0">7</span>

</td>

<td class="c15" colspan="1" rowspan="1">

<span class="c0">FPS</span>

</td>

<td class="c20" colspan="1" rowspan="1">

<span class="c0">Frame rate for output video</span>

</td>

</tr>

<tr class="c7">

<td class="c1" colspan="1" rowspan="1">

<span class="c0">8</span>

</td>

<td class="c15" colspan="1" rowspan="1">

<span class="c0">Fourcc</span>

</td>

<td class="c20" colspan="1" rowspan="1">

<span class="c0">Encoding scheme for output video.</span>

</td>

</tr>

</tbody>

</table>

<span class="c0"></span>

<span class="c0">Output:</span>

<a id="t.8c4b8db0dbea0d99a288410e23fe975525a23a72"></a><a id="t.14"></a>

<table class="c29">

<tbody>

<tr class="c7">

<td class="c1" colspan="1" rowspan="1">

<span class="c0">1</span>

</td>

<td class="c15" colspan="1" rowspan="1">

<span class="c0">Drawn Frame:</span>

</td>

<td class="c20" colspan="1" rowspan="1">

<span class="c0">Information displayed on the cropped frame outputted by the detection, tracking and counting component.</span>

<span class="c0"></span>

</td>

</tr>

<tr class="c7">

<td class="c1" colspan="1" rowspan="1">

<span class="c0">2</span>

</td>

<td class="c15" colspan="1" rowspan="1">

<span class="c0">Output video file</span>

</td>

<td class="c20" colspan="1" rowspan="1">

<span class="c0">Output video files after merging the Drawn Frames.</span>

</td>

</tr>

</tbody>

</table>

<span class="c0"></span>

<span class="c0">Expected values for input parameters and output:</span>

<span class="c0"></span>

<span class="c0"></span>

<a id="t.c028fc71bb69ecb009e7e262521a7a8ec329fb57"></a><a id="t.15"></a>

<table class="c29">

<tbody>

<tr class="c7">

<td class="c1" colspan="1" rowspan="1">

<span class="c0">1</span>

</td>

<td class="c15" colspan="1" rowspan="1">

<span class="c0">Predicted path:</span>

</td>

<td class="c20" colspan="1" rowspan="1">

<span class="c0">A point on a frame. For example (100, 200). This point is always in the frame window. It can not be more than width or height of the frame.</span>

</td>

</tr>

<tr class="c7">

<td class="c1" colspan="1" rowspan="1">

<span class="c0">2</span>

</td>

<td class="c15" colspan="1" rowspan="1">

<span class="c0">Counter:</span>

</td>

<td class="c20" colspan="1" rowspan="1">

<span class="c0">An integer number that is equivalent to the number of objects</span>

</td>

</tr>

<tr class="c7">

<td class="c1" colspan="1" rowspan="1">

<span class="c0">3</span>

</td>

<td class="c15" colspan="1" rowspan="1">

<span class="c0">Confidence:</span>

</td>

<td class="c20" colspan="1" rowspan="1">

<span class="c0">This is a percentage and it ranges from 0 to 1.</span>

</td>

</tr>

<tr class="c7">

<td class="c1" colspan="1" rowspan="1">

<span class="c0">4</span>

</td>

<td class="c15" colspan="1" rowspan="1">

<span class="c0">Location:</span>

</td>

<td class="c20" colspan="1" rowspan="1">

<span class="c0">Location is given by values which corresponds to frame row and column numbers.</span>

1.  <span class="c0">Left bottom column number (on x-axis)</span>
2.  <span class="c0">Left bottom row number (on y-axis)</span>
3.  <span class="c0">Right top column number (on x-axis)</span>
4.  <span class="c0">Right top row number (on y-axis)</span>

<span class="c0"></span>

<span class="c0"></span>

</td>

</tr>

<tr class="c7">

<td class="c1" colspan="1" rowspan="1">

<span class="c0">5</span>

</td>

<td class="c15" colspan="1" rowspan="1">

<span class="c0">Label:</span>

</td>

<td class="c20" colspan="1" rowspan="1">

<span class="c0">Depending on the number of classes the model can detect. For example if the can detect 21 classes, then the label can range from 0 to 20.</span>

</td>

</tr>

<tr class="c7">

<td class="c1" colspan="1" rowspan="1">

<span class="c0">6</span>

</td>

<td class="c15" colspan="1" rowspan="1">

<span class="c0">Cropped Frame:</span>

</td>

<td class="c20" colspan="1" rowspan="1">

<span class="c0">A frame stored by cv::Mat which represents a n-dimensional dense numerical single-channel or multi-channel array.</span>

</td>

</tr>

<tr class="c7">

<td class="c1" colspan="1" rowspan="1">

<span class="c0">7</span>

</td>

<td class="c15" colspan="1" rowspan="1">

<span class="c0">FPS</span>

</td>

<td class="c20" colspan="1" rowspan="1">

<span class="c0">An integer value and it can range from 0 to any number. For example, if the actual input video has 30 fps, then setting FPS to</span>

<span class="c0">Less than 30: slower moving object compare to actual video</span>

<span class="c0">More than 30: faster moving objects compare to actual video</span>

<span class="c0">Equal to 30: same speed moving objects compare to actual video</span>

</td>

</tr>

<tr class="c7">

<td class="c1" colspan="1" rowspan="1">

<span class="c0">8</span>

</td>

<td class="c15" colspan="1" rowspan="1">

<span class="c0">Fourcc</span>

</td>

<td class="c20" colspan="1" rowspan="1">

<span class="c0">A four character code which is an identifier for a video codec, compression format, color or pixel format used in media files</span>

<span>For example fourcc('M', 'J', 'P', 'G'). For more examples check</span> <span class="c36">[here](https://www.google.com/url?q=https://www.fourcc.org/fourcc.php&sa=D&ust=1530907894601000)</span><span>.</span>

</td>

</tr>

</tbody>

</table>

<span class="c0"></span>

<div>

<span class="c0"></span>

</div>

* * *

<div>

[[1]](#ftnt_ref1)<span class="c49">"SSD: Single Shot MultiBox Detector." Accessed July 3, 2018\.</span> <span class="c13">[https://arxiv.org/abs/1512.02325](https://www.google.com/url?q=https://arxiv.org/abs/1512.02325&sa=D&ust=1530907894602000)</span><span class="c33">.</span>

</div>

<div>

[[2]](#ftnt_ref2)<span class="c49">"Smorodov/Multitarget-tracker - GitHub." Accessed July 3, 2018\.</span> <span class="c13">[https://github.com/Smorodov/Multitarget-tracker](https://www.google.com/url?q=https://github.com/Smorodov/Multitarget-tracker&sa=D&ust=1530907894603000)</span><span class="c33">.</span>

</div>

<div>

[[3]](#ftnt_ref3)<span class="c49">"Smorodov/Multitarget-tracker - GitHub."</span> <span class="c13">[https://github.com/Smorodov/Multitarget-tracker](https://www.google.com/url?q=https://github.com/Smorodov/Multitarget-tracker&sa=D&ust=1530907894603000)</span><span class="c33">. Accessed 4 Jul. 2018.</span>

</div>

<div>

[[4]](#ftnt_ref4)<span class="c49">"Kalman filter - Wikipedia."</span> <span class="c13">[https://en.wikipedia.org/wiki/Kalman_filter](https://www.google.com/url?q=https://en.wikipedia.org/wiki/Kalman_filter&sa=D&ust=1530907894604000)</span><span class="c33">. Accessed 4 Jul. 2018.</span>

</div>

<div>

[[5]](#ftnt_ref5)<span class="c49">"Hungarian algorithm - Wikipedia."</span> <span class="c13">[https://en.wikipedia.org/wiki/Hungarian_algorithm](https://www.google.com/url?q=https://en.wikipedia.org/wiki/Hungarian_algorithm&sa=D&ust=1530907894605000)</span><span class="c33">. Accessed 4 Jul. 2018.</span>

</div>

<div class="c2">

[[a]](#cmnt_ref1)<span class="c0">dont know about these</span>

<span class="c0"> variables</span>

</div>

<div class="c2">

[[b]](#cmnt_ref2)<span class="c0">I think these variables are important.</span>

</div>

<div class="c2">

[[c]](#cmnt_ref3)<span class="c0">dont know about these</span>

<span class="c0"> variables</span>

</div>

<div class="c2">

[[d]](#cmnt_ref4)<span class="c0">I think these variables are important.</span>

</div>

<div class="c2">

[[e]](#cmnt_ref5)<span class="c0">dont know about these</span>

<span class="c0"> variables</span>

</div>

<div class="c2">

[[f]](#cmnt_ref6)<span class="c0">I think these variables are important.</span>

</div>

<div class="c2">

[[g]](#cmnt_ref7)<span class="c0">dont know about these</span>

<span class="c0"> variables</span>

</div>

<div class="c2">

[[h]](#cmnt_ref8)<span class="c0">I think these variables are important.</span>

</div>