* Another Dataset Loader for test mode

~~~

import torch
import os
import cv2
import matplotlib.pyplot as plt
from torchvision import transforms
import numpy as np
from torch.utils.data import Dataset, DataLoader, ConcatDataset


class TestDataset(Dataset):
    def __init__(self, image_dir, label, transform=None, test=False):
        self.image_dir = image_dir
        self.label = label
        self.image_list = os.listdir(self.image_dir)
        self.transform = transform
        self.test_mode = test

    def __len__(self):
        return len(self.image_list)

    def __getitem__(self, idx):
        image_name = os.path.join(self.image_dir, self.image_list[idx])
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
        
## transform_train         
transform_train = transforms.Compose(
    [
        transforms.Resize((256,256)),
        transforms.RandomCrop((224, 224)),
        transforms.ToTensor(),
        transforms.Normalize(mean=[0.485, 0.456, 0.406],std=[0.229, 0.224, 0.225])])

## transform_test 
transform_test = transforms.Compose(
    [
        transforms.Resize((224,224)),
        transforms.ToTensor(),
        transforms.Normalize(mean=[0.485, 0.456, 0.406],std=[0.229, 0.224, 0.225])])
~~~

~~~
import csv

config = TuneParams()

load = torch.load('./best_model_[2].pth') # After tuning
model.load_state_dict(load)
model.eval()
print('load model for test set')

f = open('./prediction.csv', 'w', newline='')
w = csv.writer(f)
w.writerow(['id', 'target'])

test_set = TestDataset("../input/yogaclasstest", 0, transform_test, test=True)
test_loader = DataLoader(test_set, batch_size=config.args.batch_size, shuffle=False)

preds = []
img_ids = []
correct = 0

with torch.no_grad():
    for(image, image_name) in test_loader:
        image = image.to(device)
        output = model(image)
        
        pred = output.max(1, keepdim=True)[1]
        preds.extend(pred)
        img_ids.extend(image_name)
        
for i in range(600):
    w.writerow([img_ids[i][:-4], str(preds[i].item())])

f.close()
print('===== Save prediction csv =====')
~~~

<br>

Out: User can get predicted label like below.

![image](https://user-images.githubusercontent.com/57606561/122537761-da218600-d060-11eb-96bd-d9920be4f026.png)

![image](https://user-images.githubusercontent.com/57606561/122537775-dc83e000-d060-11eb-92b2-bb726c42dd1d.png)
