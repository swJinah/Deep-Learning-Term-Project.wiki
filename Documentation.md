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

~~~
    optimizer = config.create_optim(model.parameters())
~~~

---

## def create_scheduler(self, optimizer)

~~~
def create_scheduler(self, optimizer):
        if self.args.lr_scheduler == 'multistep':
            scheduler = optim.lr_scheduler.MultiStepLR(optimizer, milestones=milestones = [20, 35, 45], gamma = 0.1)
            elif self.args.lr_scheduler == 'stepLR':
            scheduler = optim.lr_scheduler.StepLR(optimizer, step_size=10, gamma=0.5)
        elif self.args.lr_scheduler == 'LambdaLR':
            scheduler = optim.lr_scheduler.LambdaLR(optimizer=optimizer,
                                                    lr_lambda=lambda epoch: 0.95 ** epoch,
                                                    last_epoch=-1,
                                                    verbose=False)
        elif self.args.lr_scheduler == 'none':
            scheduler = None
        else:
            raise ValueError("No Scheduler\n")
        return scheduler
~~~

<br>

It is a method that takes an optimizer as input and returns the scheduler. Check the current lr_scheduler of self.args to create a corresponding scheduler. The supported schedulers are MultiStepLR, StepLR, LambdaLR, and may not be used.

<br>

Example:

~~~
	scheduler = config.create_scheduler(optimizer)
~~~

---

## def custom_input(self lr_list, optim_list, scheduler_list, test_ratio_list)

~~~

def custom_input(self, lr_list=[0.1], optim_list=['sgd'], scheduler_list=['multistep'], test_ratio_list=[0.1]):
        # various choices about learning rate, optimizer, scheduler...

        # result stores accuracy, args, index(iterate each learning rate, optimizer, scheduler)
        # ex) 59.8333, "Namespace(batch_size=32, epochs=10, lr=0.1, lr_scheduler='multistep', optim='sgd')" ...
        result = []
        i = 1  # index stores the best model's index

        # ========== set logger ==========
        logger = logging.getLogger('logger')
        fomatter = logging.Formatter('[%(levelname)s| %(filename)s:%(lineno)s] >> %(message)s')
        time = datetime.datetime.now().strftime("%m%d_%H:%M")
        fileHandler = logging.FileHandler('./log_' + time + '.txt')
        fileHandler.setFormatter(fomatter)
        logger.addHandler(fileHandler)
        logger.setLevel(logging.DEBUG)
        # ================================

        # execute possibe combinations
        # to get highest performance combination and that is the best params
        for rate in range(len(test_ratio_list)):
            for a in range(len(lr_list)):
                for b in range(len(optim_list)):
                    for c in range(len(scheduler_list)):
                        self.args.rate = test_ratio_list[rate]
                        self.args.lr = lr_list[a]
                        self.args.optim = optim_list[b]
                        self.args.lr_scheduler = scheduler_list[c]

                        print(self.args)

                        # info about possible combinations
                        logger.info("========================================")
                        logger.info(
                            "batch_size: {}, total epoch: {}, test data ratio: {}, initial learning rate: {}, optimizer: {}, scheduler: {} "
                                .format(self.args.batch_size, self.args.epochs, self.args.rate, self.args.lr,
                                        self.args.optim, self.args.lr_scheduler))

                        argString = str(self.args)
                        accuracy = testing(self, i, logger)
                        result.append((accuracy, argString, i))
                        i = i + 1

        print('Before sorting')
        print(result)
        result.sort(key=lambda x: x[0], reverse=True)

        print('After sorting')
        print(result)
        print(result[0][1])

        model_pth = "./best_model_[" + str(result[0][2]) + "].pth"  # ex) best_model_[8].pth
        print(model_pth)
~~~

<br>

It is a method that prints and stores the best performing model by receiving hyperparameter lists as input. Modify the value of self.args, and perform training and validation with modified values. The method experiments and calculates all viable combinations, outputting and storing the combination of hyperparameters and model states when the lowest validation loss is.

<br>

The input parameters of the method are as follows.

    • lr_list – Learning rate, List consisting of float type values

    • optim_list – Optimizer, List consisting of string type values

    • scheduler_list – Scheduler, List consisting of string type values

    • test_ratio_list – Test rate, List consisting of float type values

Input parameters can be freely configured regardless of the number of inputs. However, optimizers and schedulers can be selected within the range provided.

<br>

Example:

~~~
	lr_list = [0.1, 0.01]
        optim_list = ['sgd', 'adam']
        scheduler_list = ['multistep', 'none']
        test_ratio_list = [0.1, 0.2]

    tuning = TuneParams()
    tuning.custom_input(lr_list, optim_list, scheduler_list, test_ratio_list)
~~~
