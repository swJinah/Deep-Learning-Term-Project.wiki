* Yoga Dataset consists of 6 categories: balancing, inverted, reclining, sitting, standing and wheel.

~~~
# import modules
import torch
import os
import cv2
import matplotlib.pyplot as plt
from torch.utils.data import Dataset, DataLoader, ConcatDataset
from PIL import Image as Img
import numpy as np
import torch.nn.functional as F

use_cuda = torch.cuda.is_available()
device = torch.device("cuda" if use_cuda else "cpu")
print(device)

# define yoga-6-classes
classes = ['balancing', 'inverted', 'reclining', 'sitting', 'standing', 'wheel']
~~~
<br><br>
* For numerical computation acceleration over GPUs, datasets are used in Tensor within deep learning models.

* However, this is a data type that user and other applications cannot handle, so it defines a function that convert Tensor to Image type.

~~~
# convert tensor to image
def im_convert(tensor):
    image = tensor.clone().detach().numpy()
    npImg = image.transpose(1, 2, 0)
    normImg = npImg * np.array([0.229, 0.224, 0.225] + np.array([0.485, 0.456, 0.406]))
    normImg = normImg.clip(0, 1)
    return normImg
~~~
<br><br>
* Print(Show) images and labels so that user can see datasets.

~~~
# show 1 image
def show(tensorImg, target):
    npImg = tensorImg.clone().detach().numpy()
    npImg = npImg.transpose(1, 2, 0)
    normImg = npImg * np.array([0.229, 0.224, 0.225] + np.array([0.485, 0.456, 0.406]))
    normImg = normImg.clip(0, 1)
    plt.imshow(normImg)
    plt.title('label :' + classes[target])
    plt.show()

# show 20 image per batch_size
def show2(loader):
    dataiter = iter(loader)
    images, labels = dataiter.next()
    fig = plt.figure(figsize=(10, 10))

    for i in np.arange(20):
        ax = fig.add_subplot(4, 5, i + 1, xticks=[], yticks=[])
        plt.imshow(im_convert(images[i]))
        ax.set_title(classes[labels[i].item()])
    plt.show()
~~~
<br><br>
Out: show1 / show2 function

![image](https://user-images.githubusercontent.com/57606561/122533141-2f0ecd80-d05c-11eb-85a1-3b3d6ec964b0.png)
![image](https://user-images.githubusercontent.com/57606561/122533160-333aeb00-d05c-11eb-8c23-98bf093cc4eb.png)
