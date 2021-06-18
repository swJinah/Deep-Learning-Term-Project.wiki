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

<br>

--- 

user can input like below

~~~

 lr = [0.1, 0.01]

 optim = ['sgd', 'adam']

 scheduler = ['multistep', 'stepLR', 'LambdaLR', 'none']

 test_ratio = [0.1, 0.2]

~~~

---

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

Out:

~~~
Namespace(batch_size=32, epochs=5, lr=0.1, lr_scheduler='multistep', optim='sgd', rate=0.1)
Number of Training set images:  5400
Number of Validation set images:  600
Load Dataloader...
~~~

<br>

---

<br>
Show 20 images of training set (below is the top 5 images)

![image](https://user-images.githubusercontent.com/57606561/122533574-b0fef680-d05c-11eb-81d4-45c037ce6566.png)

<br>
Show 20 images of validation set (below is the top 5 images)

![image](https://user-images.githubusercontent.com/57606561/122533585-b52b1400-d05c-11eb-8dd8-fded2cc65df8.png)

<br>
create model and optimizer

~~~
[0] Test Loss : 1.8212, Accuracy : 16.6667%
[1] Test Loss : 1.8115, Accuracy : 16.1667%
[2] Test Loss : 1.8105, Accuracy : 17.3333%
[3] Test Loss : 1.8007, Accuracy : 16.5000%
[4] Test Loss : 1.8153, Accuracy : 16.6667%
~~~

![image](https://user-images.githubusercontent.com/57606561/122533819-eacffd00-d05c-11eb-85b0-d16c98a848aa.png)
![image](https://user-images.githubusercontent.com/57606561/122533841-edcaed80-d05c-11eb-9c32-ae430b3f957e.png)

<br>
Finish Train

Best Validation Loss: 1.8006554222106934

~~~
Namespace(batch_size=32, epochs=5, lr=0.1, lr_scheduler='none', optim='sgd', rate=0.1)
Number of Training set images:  5400
Number of Validation set images:  600
Load Dataloader...
~~~

<br>

---

<br>
Show 20 images of training set (below is the top 5 images)

![image](https://user-images.githubusercontent.com/57606561/122533969-0e934300-d05d-11eb-8528-58dcd18aeec5.png)

<br>
Show 20 images of validation set (below is the top 5 images)

![image](https://user-images.githubusercontent.com/57606561/122534070-24a10380-d05d-11eb-8474-8bfa974a813d.png)

<br>
create model and optimizer

~~~
[0] Test Loss : 1.8260, Accuracy : 16.6667%
[1] Test Loss : 1.8347, Accuracy : 17.5000%
[2] Test Loss : 1.8433, Accuracy : 18.6667%
[3] Test Loss : 1.8251, Accuracy : 16.6667%
[4] Test Loss : 1.8054, Accuracy : 16.8333%
~~~

![image](https://user-images.githubusercontent.com/57606561/122534338-629e2780-d05d-11eb-9c7e-cc0de5e22837.png)
![image](https://user-images.githubusercontent.com/57606561/122534353-65991800-d05d-11eb-838d-030fa88839dc.png)

<br>
Finish Train

Best Validation Loss: 1.805384464263916

~~~
Namespace(batch_size=32, epochs=5, lr=0.1, lr_scheduler='multistep', optim='adam', rate=0.1)
Number of Training set images:  5400
Number of Validation set images:  600
Load Dataloader...
~~~

<br>

---

<br>
Show 20 images of training set (below is the top 5 images)

![image](https://user-images.githubusercontent.com/57606561/122534673-b90b6600-d05d-11eb-8963-913e2686e2e8.png)

<br>
Show 20 images of validation set (below is the top 5 images)

![image](https://user-images.githubusercontent.com/57606561/122534683-bc065680-d05d-11eb-903c-076ff332cd33.png)

<br>
Create model and optimizer

~~~
[0] Test Loss : 1.8008, Accuracy : 18.0000%
[1] Test Loss : 1.7781, Accuracy : 20.5000%
[2] Test Loss : 1.7814, Accuracy : 18.6667%
[3] Test Loss : 6.2640, Accuracy : 21.6667%
[4] Test Loss : 1.7945, Accuracy : 22.5000%
~~~

![image](https://user-images.githubusercontent.com/57606561/122534756-cde7f980-d05d-11eb-846c-db328a0fb627.png)
![image](https://user-images.githubusercontent.com/57606561/122534772-d0e2ea00-d05d-11eb-9299-d38eeb4cc9df.png)

<br>
Finish Train

Best Validation Loss: 1.7780552037556967

~~~
Namespace(batch_size=32, epochs=5, lr=0.1, lr_scheduler='none', optim='adam', rate=0.1)
Number of Training set images:  5400
Number of Validation set images:  600
Load Dataloader...
~~~

<br>

---

<br>
Show 20 images of training set (below is the top 5 images)

![image](https://user-images.githubusercontent.com/57606561/122535583-aa717e80-d05e-11eb-858b-d0bd2ab6cece.png)

<br>
Show 20 images of validation set (below is the top 5 images)

![image](https://user-images.githubusercontent.com/57606561/122535595-ad6c6f00-d05e-11eb-9193-19ecd631f5cd.png)

<br>
Create model and optimizer

~~~
[0] Test Loss : 1.7181, Accuracy : 27.6667%
[1] Test Loss : 1.8476, Accuracy : 19.1667%
[2] Test Loss : 1.8034, Accuracy : 25.0000%
[3] Test Loss : 2.1249, Accuracy : 24.6667%
[4] Test Loss : 1.7223, Accuracy : 30.6667%
~~~

![image](https://user-images.githubusercontent.com/57606561/122535695-c37a2f80-d05e-11eb-890a-e6bd8806f2b5.png)
![image](https://user-images.githubusercontent.com/57606561/122535709-c5dc8980-d05e-11eb-824d-4116b8b73e45.png)

<br>
Finish Train

Best Validation Loss: 1.7180696233113606

And next, user can get another result like below.

~~~
Namespace(batch_size=32, epochs=5, lr=0.01, lr_scheduler='multistep', optim='sgd', rate=0.1
Namespace(batch_size=32, epochs=5, lr=0.01, lr_scheduler='none', optim='sgd', rate=0.1
Namespace(batch_size=32, epochs=5, lr=0.01, lr_scheduler='multistep', optim='sgd', rate=0.2
Namespace(batch_size=32, epochs=5, lr=0.01, lr_scheduler='none', optim='adam', rate=0.2
~~~

~~~
Namespace(batch_size=32, epochs=5, lr=0.1, lr_scheduler='multistep', optim='sgd', rate=0.2)
Number of Training set images:  4800
Number of Validation set images:  1200
Load Dataloader...
~~~

<br>

---

<br>
Show 20 images of training set (below is the top 5 images)

![image](https://user-images.githubusercontent.com/57606561/122536399-721e7000-d05f-11eb-9c37-ef89fc71c984.png)

<br>
Show 20 images of validation set (below is the top 5 images)

![image](https://user-images.githubusercontent.com/57606561/122536448-7e0a3200-d05f-11eb-8ff7-1250f3d6e03f.png)

<br>
Create model and optimizer

~~~
[0] Test Loss : 1.3967, Accuracy : 42.7500%
[1] Test Loss : 1.4007, Accuracy : 42.8333%
[2] Test Loss : 1.3909, Accuracy : 41.9167%
[3] Test Loss : 1.3942, Accuracy : 43.0833%
[4] Test Loss : 1.3972, Accuracy : 43.1667%
~~~

![image](https://user-images.githubusercontent.com/57606561/122536495-8b272100-d05f-11eb-8750-0e8a27098ecb.png)
![image](https://user-images.githubusercontent.com/57606561/122536510-8febd500-d05f-11eb-9fff-a3e7c0dcfdd9.png)

<br>
Finish Train

Best Validation Loss: 1.3908581113815308
