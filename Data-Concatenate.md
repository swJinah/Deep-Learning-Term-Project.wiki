* todatasplit.py : The input, which is divided into train and valid, is then combined into a new input so that user can split train and valid desired rate later.

~~~
import os
import shutil

ori_image="../input/yoga6class/"
new_image="../new_input/yoga6class/"

# make file
balancing_file = os.path.dirname(new_image + "balancing/")
print(balancing_file)
if not os.path.exists(balancing_file):
    os.makedirs(balancing_file)

# make file
inverted_file = os.path.dirname(new_image + "inverted/")
if not os.path.exists(inverted_file):
    os.makedirs(inverted_file)

# make file
reclining_file = os.path.dirname(new_image + "reclining/")
if not os.path.exists(reclining_file):
    os.makedirs(reclining_file)

# make file
sitting_file = os.path.dirname(new_image + "sitting/")
if not os.path.exists(sitting_file):
    os.makedirs(sitting_file)

# make file
standing_file = os.path.dirname(new_image + "standing/")
if not os.path.exists(standing_file):
    os.makedirs(standing_file)

# make file
wheel_file = os.path.dirname(new_image + "wheel/")
if not os.path.exists(wheel_file):
    os.makedirs(wheel_file)

for filename in os.listdir(ori_image):
    print(filename)
    if filename.endswith('valid'):
        print("valid")
        for i in range(100):
                shutil.copyfile(os.path.join(ori_image, filename + '/{0:04d}.jpg'.format(i)),
                                os.path.join(new_image, filename.split('_')[0])+'/{0:04d}.jpg'.format(i+900))
    else:
        print("train")
        if filename.startswith('sitting'):
            for i in range(900):
                shutil.copyfile(os.path.join(ori_image, filename + '/{0:05d}.jpg'.format(i)),
                                os.path.join(new_image, filename.split('_')[0]) + '/{0:04d}.jpg'.format(i))
        else:
            for i in range(900):
                shutil.copyfile(os.path.join(ori_image, filename + '/{0:04d}.jpg'.format(i)),
                                os.path.join(new_image, filename.split('_')[0]) + '/{0:04d}.jpg'.format(i))

print("create")
~~~
<br><br>
Out: User can get new_input/yoga6class like below.
~~~
../new_input/yoga6class/balancing
inverted_valid
valid
sitting_valid
valid
sitting_train
train
standing_train
train
reclining_train
train
balancing_valid
valid
wheel_valid
valid
inverted_train
train
balancing_train
train
reclining_valid
valid
wheel_train
train
standing_valid
valid
create
~~~

![image](https://user-images.githubusercontent.com/57606561/122532946-fc64d500-d05b-11eb-9d59-bafb524f5364.png)
![image](https://user-images.githubusercontent.com/57606561/122533043-17cfe000-d05c-11eb-93e5-1b7ff42cfbeb.png)
