
* torch.utils.data.Dataset is an abstract class for representing a dataset.

* The class contains information such as directories, labels and so on of the data.

* In addition, the class contains the following methods:

     • len : Returns the size of the dataset.

     • getitem : For using the ith sample of dataset. user can access datasets through index such as dataset[i] by receiving index as a parameter.
<br><br>

## Transform
* numpy data types are not suitable for deep learning learning because numerical computation acceleration via GPUs is not possible. Thus change numpy's data type to Tensor through 'transforms.ToTensor'.

* For images, one pixel value has a value of 0 to 255. However, if you change the data type to Tensor, it changes to a value between 0 and 1. Thus normalize the data through 'transforms.Normalize'.

* Check self.transform and if train, proceed with the transform including augmentation. If it is a test, we proceed with the transformation without any additional augmentation process.


~~~
import torch
import os
import cv2
import matplotlib.pyplot as plt
from torchvision import transforms
import numpy as np
from torch.utils.data import Dataset, DataLoader, ConcatDataset

class YogaDataset(Dataset):
    def __init__(self, image_list, label, transform=None, test=False):
        self.image_list = image_list
        self.label = label
        self.transform = transform
        self.test_mode = test

    def __len__(self):
        return len(self.image_list)

    def __getitem__(self, idx):
        image_name = self.image_list[idx]
        image = cv2.imread(image_name)
        image = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)
        image = Img.fromarray(image)

        # device mode train / test
        ## transform_train
        if self.transform == transform_train:
            image = transform_train(image)
        else:
            image = transform_test(image)

        ## transform_test
        if self.test_mode:
            return (image, self.image_list[idx])
        else:
            return (image, self.label)
~~~

<br><br>
## Data Augmentation
* A technique used to increase the amount of data by adding slightly modified copies of existing data or newly generated synthetic data.

* It acts as normalization and helps prevent overfitting.

* This is done in the process of transforming the train_set.

    • RandomHorizontalFlip(size) : Horizontally flip the given image randomly with a given probability.

    • RandomCrop(size) : Crop sample data randomly and returns them in specified size.

    • RandomRotation(size) : Rotate the image by angle.

~~~
# train data augmentation
transform_train = transforms.Compose(
    [transforms.Resize((256, 256)),
     transforms.RandomCrop((220, 220)),
     transforms.RandomHorizontalFlip(p=0.5),
     transforms.RandomRotation(20),
     transforms.ToTensor(),
     transforms.Normalize(mean=[0.485, 0.456, 0.406], std=[0.229, 0.224, 0.225])])

# test data augmentation
transform_test = transforms.Compose(
    [
        transforms.Resize((224, 224)),
        transforms.ToTensor(),
        transforms.Normalize(mean=[0.485, 0.456, 0.406], std=[0.229, 0.224, 0.225])])
~~~

<br><br>
![image](https://user-images.githubusercontent.com/57606561/122533271-52397d00-d05c-11eb-9d42-c1233a14828d.png)
![image](https://user-images.githubusercontent.com/57606561/122533278-549bd700-d05c-11eb-999e-86b9c5adb5af.png)

![image](https://user-images.githubusercontent.com/57606561/122533293-5796c780-d05c-11eb-8f35-9ae703f86c3d.png)
![image](https://user-images.githubusercontent.com/57606561/122533302-59f92180-d05c-11eb-8839-30c717940cd7.png)

※ transform_test label has ‘balancing’ only because of shuffle ‘false’.