# Rock-Paper-scissor-CNN-

The developed Rock-Paper-Scissors project successfully integrated a deep learning model with a real-time interactive game environment. The CNN-based classifier demonstrated reliable performance in recognizing hand gestures captured through the webcam, enabling smooth gameplay and accurate decision-making.

Model Training and Accuracy

The CNN classifier was trained on a dataset containing images of Rock, Paper, and Scissors hand gestures.

Training and validation curves showed consistent convergence without significant overfitting.

Final training accuracy achieved: ~97%

Final validation accuracy achieved: ~94%

The model performed best on Paper gestures with highest precision, while Scissors occasionally overlapped with Rock due to similar contours.

Real-Time Gesture Recognition

The trained model was integrated with OpenCV for real-time webcam-based gesture detection.

Average prediction confidence was maintained above 85% during gameplay.

The response time per frame was less than 0.2 seconds, ensuring a smooth and lag-free gaming experience.

Game Implementation and Features

Round Countdown Timer: Before each round, a 3-second countdown was displayed to allow players to prepare their gesture.

Score Tracking: Scores were automatically updated after each round based on predicted outcomes.

Winner Display: At the end of each round, the winner (Player vs Computer) was highlighted on screen.

Sprinkle Animation: A falling sprinkle effect was added to the scoreboard at the end of the game to visually enhance user experience.

Testing and Validation

Unit tests confirmed successful model loading and prediction.

Test cases validated score increment logic, countdown timer accuracy, and correct mapping of predicted gestures.

The overall system passed all functional tests, ensuring robust integration of AI with game logic.

Final Outcome

The project successfully demonstrated the integration of Computer Vision, Deep Learning, and Game Development.

It provided a fun, interactive, and educational application of CNNs in real-time gesture recognition.

The system can be extended further with additional gestures, multiplayer support, or deployment on mobile/AR platforms
