## Train

* Load image and target(label) information of train dataset with train_loader.

* After setting zero_grad, image converts to hypothesis via model and sets target data to ground truth to calculate loss through loss function.

* Based on the calculated loss value, proceed with backward and optimize to proceed with model learning.

* After the learning each epoch, output the train loss and train accuracy.


~~~

def train(model, train_loader, optimizer, epoch):
    model.train()
    train_loss, train_acc = 0, 0
    total = 0
    for i, (image, target) in enumerate(train_loader):
        image, target = image.to(device), target.to(device)
        # forward
        output = model(image)
        # initialize gradient
        optimizer.zero_grad()
        # calculate loss
        loss = F.cross_entropy(output, target).to(device)
        # backward
        loss.backward()
        optimizer.step()
​
        _, preds = torch.max(output, 1)
        total += target.size(0)
        train_acc += torch.sum(preds == target.data)
        train_loss += loss.item()
    train_total_loss = train_loss / len(train_loader)
    train_total_acc = 100 * train_acc.float() / total
​
    return train_total_loss, train_total_acc

​~~~

<br><br>

## Test

* Data Loader & Set Hyperparameter

    • Create Data Loaders to load train_set and validation_set.

    • Set the model based on the hyperparameter value specified by Tuner.

~~~

    train_loader = DataLoader(train_set, batch_size=config.args.batch_size, shuffle=True)
    val_loader = DataLoader(val_set, batch_size=config.args.batch_size, shuffle=False)
    print("Load Dataloader...")

    show2(train_loader)
    print('======================================')
    show2(val_loader)

    epoch = config.args.epochs
    optimizer = config.create_optim(model.parameters())
    scheduler = config.create_scheduler(optimizer)

    print("Create model and optimizer")

~~~

<br><br>

## Train & Validation

    • Run Train and Validation for each epoch to measure loss and accuracy.

    • Save the state as best_model when you have the lowest loss.

    • When all steps are finished, output loss and accuracy to the graph and check the lowest loss.

* User can get initial settings(ex. batch size, epoch, learning rate etc...) from logs.

~~~

    best = 100

    train_loss_list = []
    train_acc_list = []

    test_loss_list = []
    test_acc_list = []
    logger.info(transform_train)

    for e in range(epoch):
        train_loss, train_accuracy = train(model, train_loader, optimizer, e)
        test_loss, test_accuracy = evaluate(model, val_loader)
        if scheduler != None:
            scheduler.step()
        if test_loss < best: # store lowest loss
            best = test_loss
            torch.save(model.state_dict(), "./best_model_[" + str(i) + "].pth")
        print('[{}] Test Loss : {:.4f}, Accuracy : {:.4f}%'.format(e, test_loss, test_accuracy))
        logger.debug("epoch: {:}".format(e + 1))
        logger.debug("training loss: {:.5f}, acc: {:5f} %".format(train_loss, train_accuracy))
        logger.debug("validation loss: {:.5f}, acc: {:5f} %".format(test_loss, test_accuracy))
        logger.debug("lr: {:.6f}".format(config.args.lr))

        train_loss_list.append(train_loss)
        train_acc_list.append(train_accuracy)
        test_loss_list.append(test_loss)
        test_acc_list.append(test_accuracy)

    fig1 = plt.figure()
    plt.plot(train_loss_list, label='train_loss')
    plt.plot(test_loss_list, label='test_loss')
    plt.title('loss', fontsize=25)
    plt.xlabel('epoch', fontsize=15)
    plt.ylabel('loss', fontsize=15)
    plt.legend(loc='upper left')
    plt.show()
    fig1.savefig('save_fig_train_loss.png')

    fig2 = plt.figure()
    plt.plot(train_acc_list, label='train_acc')
    plt.plot(train_loss_list, label='test_acc')
    plt.title('accuracy', fontsize=25)
    plt.xlabel('epoch', fontsize=15)
    plt.ylabel('acc', fontsize=15)
    plt.legend(loc='upper left')
    plt.show()
    fig2.savefig('save_fig_train_acc.png')

    print("Finish Train")
    print("Best Validation Loss:", best)
    
    return best

~~~
