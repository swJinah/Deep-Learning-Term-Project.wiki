~~~
# new input dataset directory path
image_dir_1 = "../new_input/yoga6class/balancing/"
image_dir_2 = "../new_input/yoga6class/inverted/"
image_dir_3 = "../new_input/yoga6class/reclining/"
image_dir_4 = "../new_input/yoga6class/sitting/"
image_dir_5 = "../new_input/yoga6class/standing/"
image_dir_6 = "../new_input/yoga6class/wheel/"
~~~

~~~
    # split train and test dataset
    X_1, X_2, X_3, X_4, X_5, X_6 = [], [], [], [], [], []

    for filename in os.listdir(image_dir_1):
        X_1.append(image_dir_1 + filename)
    X_1_train, X_1_val = train_test_split(X_1, test_size=config.args.rate, shuffle=True)  # split 0.1 / 0.2 ratio

    for filename in os.listdir(image_dir_2):
        X_2.append(image_dir_2 + filename)
    X_2_train, X_2_val = train_test_split(X_2, test_size=config.args.rate, shuffle=True)  # split 0.1 / 0.2 ratio

    for filename in os.listdir(image_dir_3):
        X_3.append(image_dir_3 + filename)
    X_3_train, X_3_val = train_test_split(X_3, test_size=config.args.rate, shuffle=True)  # split 0.1 / 0.2 ratio

    for filename in os.listdir(image_dir_4):
        X_4.append(image_dir_4 + filename)
    X_4_train, X_4_val = train_test_split(X_4, test_size=config.args.rate, shuffle=True)  # split 0.1 / 0.2 ratio

    for filename in os.listdir(image_dir_5):
        X_5.append(image_dir_5 + filename)
    X_5_train, X_5_val = train_test_split(X_5, test_size=config.args.rate, shuffle=True)  # split 0.1 / 0.2 ratio

    for filename in os.listdir(image_dir_6):
        X_6.append(image_dir_6 + filename)
    X_6_train, X_6_val = train_test_split(X_6, test_size=config.args.rate, shuffle=True)  # split 0.1 / 0.2 ratio
~~~

~~~
    # ========== Training Dataset ==========
    balancing_train = YogaDataset(X_1_train, 0, transform_train)
    inverted_train = YogaDataset(X_2_train, 1, transform_train)
    reclining_train = YogaDataset(X_3_train, 2, transform_train)
    sitting_train = YogaDataset(X_4_train, 3, transform_train)
    standing_train = YogaDataset(X_5_train, 4, transform_train)
    wheel_train = YogaDataset(X_6_train, 5, transform_train)
    train_set = ConcatDataset(
        [balancing_train, inverted_train, reclining_train, sitting_train, standing_train, wheel_train])
    print("Number of Training set images: ", len(train_set))
    # ======================================
~~~

~~~
    # ========== Validation Dataset ==========
    balancing_valid = YogaDataset(X_1_val, 0, transform_test)
    inverted_valid = YogaDataset(X_2_val, 1, transform_test)
    reclining_valid = YogaDataset(X_3_val, 2, transform_test)
    sitting_valid = YogaDataset(X_4_val, 3, transform_test)
    standing_valid = YogaDataset(X_5_val, 4, transform_test)
    wheel_valid = YogaDataset(X_6_val, 5, transform_test)
    val_set = ConcatDataset(
        [balancing_valid, inverted_valid, reclining_valid, sitting_valid, standing_valid, wheel_valid])
    print("Number of Validation set images: ", len(val_set))
    # ======================================
~~~