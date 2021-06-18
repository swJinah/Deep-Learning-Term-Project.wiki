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
