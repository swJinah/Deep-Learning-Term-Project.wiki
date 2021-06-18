* We consider various options so that user can proceed with optimal deep learning.

* This section returns the best performance combination by checking and comparing the performance of your specified hyperparameters.
<br><br>


## 1.  Argparse Module

* The argparse module makes it easy to create a user-friendly interface.
    
* When user define the factors that required by the program, argparse defines how to parse sys.argv.
    
* The argparse module also automatically generates help and usage messages, and causes errors when user passes the wrong factor to the program.
    
* Define and Modify the hyperparameter using the corresponding argparse module.
    
* The specified hyperparameter is batch size, epoch, learning rate, test rate, scheduler, optimizer.


~~~
import argparse

class TuneParams():

    def __init__(self):
        self.parser = argparse.ArgumentParser(description='Tune Parameters...')

        # data
        self.parser.add_argument('--batch_size', default=32, type=int, help='number of batch size')

        # test rate
        self.parser.add_argument('--rate', default=0.1, type=float, help='split rate(default : 0.1)')

        # epoch
        self.parser.add_argument('--epochs', type=int, default=5, help='number of total training epochs')

        # learning rate
        self.parser.add_argument('--lr', '--learning-rate', default=0.1, type=float,
                                 help='learning rate(deafult : 0.1)')

        # optimizer & scheduler(various choices)
        self.parser.add_argument('--optim', type=str, default='sgd', choices=['sgd', 'adam'])
        self.parser.add_argument('--lr_scheduler', default='none', type=str, choices=['multistep','stepLR','LambdaLR', 'none'])

        self.args = self.parser.parse_args(args=[])
~~~
<br><br>
## 2.  Create Optimizer and Scheduler
* Creates a user-specified optimizer and scheduler.

* optimizer and scheduler are specified in TuneParams().

* The optimizer that support is the Stochastic Gradient Descent(SGD) and Adam. 

* The scheduler that support is MultistepLR, StepLR, LambdaLR or None. 

~~~
    def create_optim(self, params):
        if self.args.optim == 'sgd':
            optimizer = optim.SGD(params, lr=self.args.lr)
        elif self.args.optim == 'adam':
            optimizer = optim.Adam(params, lr=self.args.lr, weight_decay=0.0)

        return optimizer

    def create_scheduler(self, optimizer):
        if self.args.lr_scheduler == 'multistep':
            scheduler = optim.lr_scheduler.MultiStepLR(optimizer, milestones=[20,35,45], gamma=0.1)
        elif self.args.lr_scheduler == 'stepLR':
            scheduler = optim.lr_scheduler.StepLR(optimizer, step_size=10, gamma=0.5)
        elif self.args.lr_scheduler == 'LambdaLR':
            scheduler= optim.lr_scheduler.LambdaLR(optimizer=optimizer,
                                                    lr_lambda=lambda epoch: 0.95 ** epoch,
                                                    last_epoch=-1,
                                                    verbose=False)
        elif self.args.lr_scheduler == 'none':
            scheduler = None

        else:
            raise ValueError("No Scheduler\n")

        return scheduler
~~~
<br><br>
## 3.  Tuner
* Tuner considers all combinations and offers the best performance.

* The options that currently support are as follows.

    • learning rate, optimizer, scheduler, test rate
    
* Tuner receives lists of hyperparameters from the user to calculate the performance of all combinations.

* When user does not input any params, default is like below.
lr_list=[0.1], optim_list=['sgd'], scheduler_list=['multistep'], test_ratio_list=[0.1]

* Each model's hyperparameter, accuracy and index information are saved to the result.

* Rearrange the result list by accuracy to extract the state of the model with the lowest loss and save them as the best model.

* logging.handlersis useful information about the training process and user warnings to the console.


~~~
    def custom_input(self,lr_list=[0.1],optim_list=['sgd'],scheduler_list=['multistep'],test_ratio_list=[0.1]):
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

Out: The best_model[i].pth file is generated as number of combinations.

![image](https://user-images.githubusercontent.com/57606561/122533378-76955980-d05c-11eb-82c5-1016557983b9.png)
![image](https://user-images.githubusercontent.com/57606561/122533382-78f7b380-d05c-11eb-9ebd-320ad977d3ff.png)