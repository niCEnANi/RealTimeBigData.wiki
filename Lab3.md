# Lab 3 Assignment

This Assignment involves

1.Given a video as a input, produce frames and then generate main frames by comparing frames.

* The main frames are stored in data/mainframes folder.

2.Send the main frames to **Clarifai API** and get the tags for each frame.

* We have used the [Official Client Java library](https://github.com/Clarifai/clarifai-java) to access the API.

  ![Code for Tags](https://github.com/niCEnANi/RealTimeBigData/blob/master/Documentation/Lab3/Screenshots/c1.PNG)
  
  The code above gets the tags for all the main frames and stores in result list.

  Sample Tags for a Main Frame:
  
  ![Tags](https://github.com/niCEnANi/RealTimeBigData/blob/master/Documentation/Lab3/Screenshots/c2.PNG)

3.Produce a new video by adding tags to the respective frames.

