The following results can usually be found in a console or cell, which disappears quickly, so saved as log in text file format.

### Console / Cell output

~~~
Before sorting
[(1.8006554222106934, "Namespace(batch_size=32, epochs=5, lr=0.1, lr_scheduler='multistep', optim='sgd', rate=0.1)", 1), (1.805384464263916, "Namespace(batch_size=32, epochs=5, lr=0.1, lr_scheduler='none', optim='sgd', rate=0.1)", 2), (1.7780552037556967, "Namespace(batch_size=32, epochs=5, lr=0.1, lr_scheduler='multistep', optim='adam', rate=0.1)", 3), (1.7180696233113606, "Namespace(batch_size=32, epochs=5, lr=0.1, lr_scheduler='none', optim='adam', rate=0.1)", 4), (1.6197073618570963, "Namespace(batch_size=32, epochs=5, lr=0.01, lr_scheduler='multistep', optim='sgd', rate=0.1)", 5), (1.6022692108154297, "Namespace(batch_size=32, epochs=5, lr=0.01, lr_scheduler='none', optim='sgd', rate=0.1)", 6), (1.5495003128051759, "Namespace(batch_size=32, epochs=5, lr=0.01, lr_scheduler='multistep', optim='adam', rate=0.1)", 7), (1.3534705543518066, "Namespace(batch_size=32, epochs=5, lr=0.01, lr_scheduler='none', optim='adam', rate=0.1)", 8), (1.3908581113815308, "Namespace(batch_size=32, epochs=5, lr=0.1, lr_scheduler='multistep', optim='sgd', rate=0.2)", 9), (1.3720174344380696, "Namespace(batch_size=32, epochs=5, lr=0.1, lr_scheduler='none', optim='sgd', rate=0.2)", 10), (1.4834078423182169, "Namespace(batch_size=32, epochs=5, lr=0.1, lr_scheduler='multistep', optim='adam', rate=0.2)", 11), (1.3475180466969807, "Namespace(batch_size=32, epochs=5, lr=0.1, lr_scheduler='none', optim='adam', rate=0.2)", 12), (1.245770484606425, "Namespace(batch_size=32, epochs=5, lr=0.01, lr_scheduler='multistep', optim='sgd', rate=0.2)", 13), (1.274174729983012, "Namespace(batch_size=32, epochs=5, lr=0.01, lr_scheduler='none', optim='sgd', rate=0.2)", 14), (1.1593962939580282, "Namespace(batch_size=32, epochs=5, lr=0.01, lr_scheduler='multistep', optim='adam', rate=0.2)", 15), (1.1878663603464763, "Namespace(batch_size=32, epochs=5, lr=0.01, lr_scheduler='none', optim='adam', rate=0.2)", 16)]
~~~

~~~
After sorting
[(1.805384464263916, "Namespace(batch_size=32, epochs=5, lr=0.1, lr_scheduler='none', optim='sgd', rate=0.1)", 2), (1.8006554222106934, "Namespace(batch_size=32, epochs=5, lr=0.1, lr_scheduler='multistep', optim='sgd', rate=0.1)", 1), (1.7780552037556967, "Namespace(batch_size=32, epochs=5, lr=0.1, lr_scheduler='multistep', optim='adam', rate=0.1)", 3), (1.7180696233113606, "Namespace(batch_size=32, epochs=5, lr=0.1, lr_scheduler='none', optim='adam', rate=0.1)", 4), (1.6197073618570963, "Namespace(batch_size=32, epochs=5, lr=0.01, lr_scheduler='multistep', optim='sgd', rate=0.1)", 5), (1.6022692108154297, "Namespace(batch_size=32, epochs=5, lr=0.01, lr_scheduler='none', optim='sgd', rate=0.1)", 6), (1.5495003128051759, "Namespace(batch_size=32, epochs=5, lr=0.01, lr_scheduler='multistep', optim='adam', rate=0.1)", 7), (1.4834078423182169, "Namespace(batch_size=32, epochs=5, lr=0.1, lr_scheduler='multistep', optim='adam', rate=0.2)", 11), (1.3908581113815308, "Namespace(batch_size=32, epochs=5, lr=0.1, lr_scheduler='multistep', optim='sgd', rate=0.2)", 9), (1.3720174344380696, "Namespace(batch_size=32, epochs=5, lr=0.1, lr_scheduler='none', optim='sgd', rate=0.2)", 10), (1.3534705543518066, "Namespace(batch_size=32, epochs=5, lr=0.01, lr_scheduler='none', optim='adam', rate=0.1)", 8), (1.3475180466969807, "Namespace(batch_size=32, epochs=5, lr=0.1, lr_scheduler='none', optim='adam', rate=0.2)", 12), (1.274174729983012, "Namespace(batch_size=32, epochs=5, lr=0.01, lr_scheduler='none', optim='sgd', rate=0.2)", 14), (1.245770484606425, "Namespace(batch_size=32, epochs=5, lr=0.01, lr_scheduler='multistep', optim='sgd', rate=0.2)", 13), (1.1878663603464763, "Namespace(batch_size=32, epochs=5, lr=0.01, lr_scheduler='none', optim='adam', rate=0.2)", 16), (1.1593962939580282, "Namespace(batch_size=32, epochs=5, lr=0.01, lr_scheduler='multistep', optim='adam', rate=0.2)", 15)]
~~~

---

### Log output

![image](https://user-images.githubusercontent.com/57606561/122537275-5c5d7a80-d060-11eb-92f1-0d5df87d2492.png)

~~~
[INFO| <ipython-input-2-d5f34b844e47>:374] >> ========================================
[INFO| <ipython-input-2-d5f34b844e47>:378] >> batch_size: 32, total epoch: 5, test data ratio: 0.1, initial learning rate: 0.1, optimizer: sgd, scheduler: multistep 
[INFO| <ipython-input-2-d5f34b844e47>:245] >> Compose(
    Resize(size=(256, 256), interpolation=PIL.Image.BILINEAR)
    RandomCrop(size=(220, 220), padding=None)
    RandomHorizontalFlip(p=0.5)
    RandomRotation(degrees=[-20.0, 20.0], resample=False, expand=False)
    ToTensor()
    Normalize(mean=[0.485, 0.456, 0.406], std=[0.229, 0.224, 0.225])
)
[DEBUG| <ipython-input-2-d5f34b844e47>:256] >> epoch: 1
[DEBUG| <ipython-input-2-d5f34b844e47>:257] >> training loss: 2.67368, acc: 16.222221 %
[DEBUG| <ipython-input-2-d5f34b844e47>:258] >> validation loss: 1.82124, acc: 16.666667 %
[DEBUG| <ipython-input-2-d5f34b844e47>:259] >> lr: 0.100000
[DEBUG| <ipython-input-2-d5f34b844e47>:256] >> epoch: 2
[DEBUG| <ipython-input-2-d5f34b844e47>:257] >> training loss: 1.82348, acc: 17.925926 %
[DEBUG| <ipython-input-2-d5f34b844e47>:258] >> validation loss: 1.81147, acc: 16.166667 %
[DEBUG| <ipython-input-2-d5f34b844e47>:259] >> lr: 0.100000
[DEBUG| <ipython-input-2-d5f34b844e47>:256] >> epoch: 3
[DEBUG| <ipython-input-2-d5f34b844e47>:257] >> training loss: 1.82556, acc: 16.166666 %
[DEBUG| <ipython-input-2-d5f34b844e47>:258] >> validation loss: 1.81055, acc: 17.333333 %
[DEBUG| <ipython-input-2-d5f34b844e47>:259] >> lr: 0.100000
[DEBUG| <ipython-input-2-d5f34b844e47>:256] >> epoch: 4
[DEBUG| <ipython-input-2-d5f34b844e47>:257] >> training loss: 1.82677, acc: 17.240740 %
[DEBUG| <ipython-input-2-d5f34b844e47>:258] >> validation loss: 1.80066, acc: 16.500000 %
[DEBUG| <ipython-input-2-d5f34b844e47>:259] >> lr: 0.100000
[DEBUG| <ipython-input-2-d5f34b844e47>:256] >> epoch: 5
[DEBUG| <ipython-input-2-d5f34b844e47>:257] >> training loss: 1.82106, acc: 15.629629 %
[DEBUG| <ipython-input-2-d5f34b844e47>:258] >> validation loss: 1.81531, acc: 16.666667 %
…

[INFO| <ipython-input-2-d5f34b844e47>:374] >> ========================================
[INFO| <ipython-input-2-d5f34b844e47>:378] >> batch_size: 32, total epoch: 5, test data ratio: 0.2, initial learning rate: 0.1, optimizer: sgd, scheduler: multistep 
[INFO| <ipython-input-2-d5f34b844e47>:245] >> Compose(
    Resize(size=(256, 256), interpolation=PIL.Image.BILINEAR)
    RandomCrop(size=(220, 220), padding=None)
    RandomHorizontalFlip(p=0.5)
    RandomRotation(degrees=[-20.0, 20.0], resample=False, expand=False)
    ToTensor()
    Normalize(mean=[0.485, 0.456, 0.406], std=[0.229, 0.224, 0.225])
)
[DEBUG| <ipython-input-2-d5f34b844e47>:256] >> epoch: 1
[DEBUG| <ipython-input-2-d5f34b844e47>:257] >> training loss: 1.42480, acc: 43.916668 %
[DEBUG| <ipython-input-2-d5f34b844e47>:258] >> validation loss: 1.39666, acc: 42.750000 %
[DEBUG| <ipython-input-2-d5f34b844e47>:259] >> lr: 0.100000
[DEBUG| <ipython-input-2-d5f34b844e47>:256] >> epoch: 2
[DEBUG| <ipython-input-2-d5f34b844e47>:257] >> training loss: 1.41351, acc: 43.645836 %
[DEBUG| <ipython-input-2-d5f34b844e47>:258] >> validation loss: 1.40073, acc: 42.833333 %
[DEBUG| <ipython-input-2-d5f34b844e47>:259] >> lr: 0.100000
[DEBUG| <ipython-input-2-d5f34b844e47>:256] >> epoch: 3
[DEBUG| <ipython-input-2-d5f34b844e47>:257] >> training loss: 1.42034, acc: 43.958336 %
[DEBUG| <ipython-input-2-d5f34b844e47>:258] >> validation loss: 1.39086, acc: 41.916667 %
[DEBUG| <ipython-input-2-d5f34b844e47>:259] >> lr: 0.100000
[DEBUG| <ipython-input-2-d5f34b844e47>:256] >> epoch: 4
[DEBUG| <ipython-input-2-d5f34b844e47>:257] >> training loss: 1.40984, acc: 43.708336 %
[DEBUG| <ipython-input-2-d5f34b844e47>:258] >> validation loss: 1.39421, acc: 43.083333 %
[DEBUG| <ipython-input-2-d5f34b844e47>:259] >> lr: 0.100000
[DEBUG| <ipython-input-2-d5f34b844e47>:256] >> epoch: 5
[DEBUG| <ipython-input-2-d5f34b844e47>:257] >> training loss: 1.41974, acc: 44.270836 %
[DEBUG| <ipython-input-2-d5f34b844e47>:258] >> validation loss: 1.39720, acc: 43.166667 %
~~~

At last, user can get the best model params from various combinations.

~~~
Namespace(batch_size=32, epochs=5, lr=0.1, lr_scheduler='none', optim='sgd', rate=0.1)
./best_model_[2].pth
~~~