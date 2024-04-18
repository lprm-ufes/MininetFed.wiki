# Standard client

## How to change between trainers

In the client provided with MiniNetFED, one of the features is being able to choose between the Trainers provided as examples or implement a Trainer for your own experiments.

To switch between trainers, access the following file

```
./client/trainer/__init__.py
```

In this file, edit the name of the file from which you want to import the Trainer and the name of the implemented Class.

Example:

```
from .trainerhar import TrainerHar as Trainer
```

**Important Notes:** Do not change the **as Trainer**. It ensures that, for any chosen Trainer, other client components properly recognize the Trainer.

Also note that, as demonstrated, new implemented Trainers must be contained in the /client/trainer folder

## How to implement new Trainers

To create a personalized Trainer, it is recommended that you use one of the Trainers provided as an example as a base and modify your model, dataset, and data manipulations as desired.

For MiniNetFED to recognize the Trainer as a valid Trainer, there must be at least the following methods implemented in the created class:

```python
def __init__(self, ext_id, mode) -> None:
     """
     Initializes the Trainer object with the Trainer's external ID and operating mode.
     """

def set_args(self, args):
     """
     Defines the arguments for the Trainer object when they are provided in the config.yaml configuration file.
     """

def get_num_samples(self):
     """
     Returns the number of samples in the training data.
     """

def split_data(self):
     """
     Loads the data and splits it into training and testing sets.
     Returns training and testing data as follows

     return x_train, y_train, x_test, y_test
     """

def train_model(self):
     """
     Trains the model on the training data.
     """

def eval_model(self):
     """
     Evaluates the model on test data.
     Returns the model accuracy in a value between 0 and 1.
     """

def all_metrics(self):
     """
     Evaluates the model on test data.
     Returns a dictionary of all metrics used by the model.
     """

def get_weights(self):
     """
     Returns the model weights. It can be in any format as long as it is in accordance with the chosen aggregation function and the implementation of the update_weights function
     """

def update_weights(self, weights):
     """
     Updates the model weights with the given weights. It can be in any format as long as it is in accordance with the chosen aggregation function and the implementation of the get_weights function.
     """

def set_stop_true(self):
     """
     Sets the TrainerHar object's stop flag to True.
     """
     self.stop_flag = True
    
def get_stop_flag(self):
     """
     Returns the TrainerHar object's stop flag.
     """
     return self.stop_flag
    

```