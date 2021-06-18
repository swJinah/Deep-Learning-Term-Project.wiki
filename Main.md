* Model

    • Use pretrained ResNet18

    • model.fc.in_feature is a function that returns the number of output nodes in the last layer of the ResNet18 model. (Because YogaDataset has 6 categories, Set the number of output nodes to 6)

~~~
# import module
from sklearn.model_selection import train_test_split
import torchvision.models as models
import torch.optim as optim
import torch.nn as nn
import matplotlib.pyplot as plt
import logging.handlers
import datetime

# make model
model = models.resnet18(pretrained=True)
num_ftrs = model.fc.in_features
model.fc = nn.Linear(num_ftrs, 6)
model = model.to(device)
~~~

<br>

* Set Hyperparameter lists. Users can tune into different combinations within the range provided by the tuner.

 user can input like below

~~~

 lr = [0.1, 0.01]

 optim = ['sgd', 'adam']

 scheduler = ['multistep', 'stepLR', 'LambdaLR', 'none']

 test_ratio = [0.1, 0.2]

~~~

<br>
The above list is example that user can choose.

Call Tuner to tunning hyperparams.

~~~
lr_list = [0.1, 0.01]
optim_list = ['sgd', 'adam']
scheduler_list = ['multistep', 'none']
test_ratio_list = [0.1, 0.2]

tuning = TuneParams()
tuning.custom_input(lr_list, optim_list, scheduler_list, test_ratio_list)
~~~
