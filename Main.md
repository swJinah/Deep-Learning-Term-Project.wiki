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

~~~
lr_list = [0.1, 0.01]
optim_list = ['sgd', 'adam']
scheduler_list = ['multistep', 'none']
test_ratio_list = [0.1, 0.2]

tuning = TuneParams()
tuning.custom_input(lr_list, optim_list, scheduler_list, test_ratio_list)
~~~
