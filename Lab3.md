# Lab 3 Assignment
This Assignment involves
1.Given a video as a input, produce frames and then generate main frames by comparing frames.
*The main frames are stored in data/mainframes folder.
2.Send the main frames to **Clarifai API** and get the tags for each frame.
* We have used the [Official Client Java library](https://github.com/Clarifai/clarifai-java) to access the API.
``      

        File path = new File("output/mainframes");
        File[] files = path.listFiles();
        //request for tags
        List<RecognitionResult> results =
                clarifai.recognize(new RecognitionRequest(files));``

3.Produce a new video by adding tags to the respective frames.

