# Dependency Details

## MiniNetFED Environment

The dependencies for the clients and the server provided with MiniNetFED are as follows:

* numpy
* scikit-learn
* keras
* pandas
* paho-mqtt
* scikit-learn
* tensorflow

However, note that there are many other dependencies. For more details, refer to the _requirements.txt_ file in the /scripts folder.

These dependencies can be modified according to new Trainers, and selection or aggregation functions implemented. For example, if it is necessary to install pytorch for the execution of a new Trainer, you should add the dependency to the requirements.txt file within the scripts folder, delete (if it exists) the current env, and run the env creation script again for the MiniNetFED client.

## Analysis Script Environment

The main dependencies are as follows:

* pandas
* scikit-learn
* matplotlib

**Attention**, this script also includes the dependencies necessary to instantiate a trainer (e.g., tensorflow, keras) in order to analyze the data distribution among clients. Therefore, if it is necessary to include any new dependencies for the implementation of a new Trainer (e.g., pytorch), it will also be necessary to include it in the dependencies of the analyzer if you want to analyze the class distribution of that trainer. In this case, you need to include the new dependency in the requirements.txt file within the **/analysis** folder, delete the /env_analysis folder, and recreate it using the analyzer's env creation script.