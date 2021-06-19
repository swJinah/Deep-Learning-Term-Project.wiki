
## Target Library - PyTorch

PyTorch is an open source machine learning library based on the Torch library, used for applications such as computer vision and natural language processing, primarily developed by Facebook's AI Research lab (FAIR). It is free and open-source software released under the Modified BSD license. Although the Python interface is more polished and the primary focus of development, PyTorch also has a C++ interface.


## Description

Deep learning has been used in many major machine learning domains, such as computer vision and natural language processing.
Among them, the problem with deep learning we have performed is the classification area of computer vision.
Classification is a type of supervised learning that identifies the category relationship of existing data and determines the category of newly observed data by itself.
We therefore performed a deep learning task to determine the different yoga poses of six Categories as a Tum project this semester.


In this problem of deep learning, parameter adjustments, such as choosing a learning rate or optimization method, can often have a significant impact on model performance.
Therefore, we create a tuner that can adjust these effects to the learning speed, optimizer and scheduler, and train test data rates. The tuner serves to automatically find the best combination of hyperparameters.

It contributed to the PyTorch open source community. We describe our tuner class according to the format of the pytorch documentation and the pytorch tutorial and allow users to understand and execute our code well.

The development algorithm was tested with the Gachon Kaggle match data below.

   Kaggle URL: https://www.kaggle.com/c/gachon-deeplearning

