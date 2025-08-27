# Aircraft-related object detection in satellite images

The dataset is the [xView dataset](https://xviewdataset.org/#dataset). It consists of several satellite images like this one:

![example xView image](images/1.jpg)

The goal is to detect and identify objects of the following classes: Fixed-wing Aircraft, Small Aircraft, Passenger/Cargo Plane, Helicopter, Aircraft Hangar and Helipad.

## The notebook

In the notebook `Notebook.ipynb`, we parse the dataset by cutting images into fixed-size tiles (necessary to use the YOLO model). Then, we only keep the most interesting tiles and do a stratified split into a training set and a validation set. We then create some functions to plot the results and analyze the results by class after training.

## The results

We obtain the following results on the validation set:

![results](images/2.png)

![results2](images/3.png)

Unsurprisingly, the best results are obtained for the classes that have the most instances in the training and validation set. The next logical step would be to do data augmentation for the least represented classes.
