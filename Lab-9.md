# Question
Development of Audio Classification Application: Implement an audio classification application for an interesting use-case 
related to your project. 

1.Extract audio features either from audio streams from smartphone (e.g., android) or from videos

2.Send the audio features to Storm through Kafka as streaming data.

3.Use your own Classification Model based on Random Forest / Decision Tree built on Spark MLlib with the audio features 
(audio feature files) extracted from Client. Report F-Measure, Precision, Recall and Confusion Matrix. (Similar to Lab 5)

4.Impalement Storm topology for audio recognition
# Implementation
1. We've chosen audio samples and extracted audio features

2. After extraction, we have developed a model using decision tree

3. Based on this model, we have tested random audio samples on this model

4. As the model is doing pretty good analysis, we have stored it in mongodb so that it can be reused in audio recognition process.
