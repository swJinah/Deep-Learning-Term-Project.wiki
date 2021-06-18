## Class TuneParams()

It declares hyperparameters and specifies the extent to which they are provided if necessary. Optimizer and scheduler are currently limited in the type of offer, and can be modified if necessary. The user enters a list of hyperparameters that they want to compare using the custom_input method. The tuner computes the performance of all the hyperparameter combinations, it receives and returns the model with the highest performance.

<br>
Methods of that class are as follows.

    • def __init__(self)

    • def create_optim(self, params)

    • def create_scheduler(self, optimizer)

    • def custom_input(self lr_list, optim_list, scheduler_list, test_ratio_list)


---


## def__init__(self)

~~~
def __init__(self):
        self.parser = argparse.ArgumentParser(description='Tune Parameters...')
        self.parser.add_argument('--batch_size', default=32, type=int, help='number of batch size')
        self.parser.add_argument('--rate', default=0.1, type=float, help='split rate(default : 0.1)')
        self.parser.add_argument('--epochs', type=int, default=50, help='number of total training epochs')
        self.parser.add_argument('--lr', '--learning-rate', default=0.1, type=float,
                                 help='learning rate(deafult : 0.1)')
       self.parser.add_argument('--optim', type=str, default='sgd', choices=['sgd', 'adam'])
        self.parser.add_argument('--lr_scheduler', default='none', type=str,
                                 choices=['multistep', 'stepLR', 'LambdaLR', 'none'])
        self.args = self.parser.parse_args(args=[])
~~~

<br>

Create an ArgumentParser object to specify hyperparameters. Each hyperparameter is added as an argument for the parser. Optimizer and scheduler require a separate object creation process, limiting the type of support.

<br>

The following types of hyperparameters are as follows.

    • Batch size - batch_size, default = 32

    • Test rate - rate, default= 0.1

    • Epoch - epochs, default= 50

    • Learning rate - lr, default = 0.1

    • Optimizer – optim, default = sgd, choices = [‘sgd’, ‘adam’]

    • Scheduler – lr_scheduler, default = ‘none’, choices = ['multistep', 'stepLR', 'LambdaLR', 'none']

These arguments can be accessed and modified with self.args.argument_name.

<br>

Default Choice:

    Namespace(batch_size=32, epochs=5, lr=0.1, lr_scheduler='none', optim='sgd', rate=0.1)

---

## def create_optim(self, params)

~~~
def create_optim(self, params):
        if self.args.optim == 'sgd':
            optimizer = optim.SGD(params, lr=self.args.lr)
        elif self.args.optim == 'adam':
            optimizer = optim.Adam(params, lr=self.args.lr, weight_decay=0.0)
        return optimizer
~~~

<br>

It is a method that takes the model parameters as input and returns the optimizer. Check the current optim of self.args to generate the corresponding optimizer. Supporting optimizers are SGD and Adam.

<br>

Example: 

    optimizer = config.create_optim(model.parameters())
