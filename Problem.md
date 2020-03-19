# CS419 | ML Security

## Project Description
* A platform for adversarial attack and defenses
* Administrator can publish datasets to users to train models
* MNIST, CIFAR-10
* Users train robust models
* Users submit adversarial examples to attack all others’ models
* A leaderboard GUI is required to show the accuracy of each model and attack success rate
* You can use existing implementations of many attacks/defenses, but one attack and one defense have to be your own implementation

## Minimal Requirements
* Built-in datasets, MNIST and CIFAR
* Built-in models (at least one for each dataset)
* Up-to-date leaderboard
* At least one attack algorithm and one defense

## Adversarial Example
![Adversarial Example Image](https://i.ibb.co/Rvf0Thj/adversarial-eample.png)

## Attack Modes
### White-Box
* Administrator publishes the model, users can also publish models 
* Users attack it with full control
### Black-Box
* Administrator publishes the dataset only
* Users attack each other’s model (Adversarial examples transfer!)
### Gray-Box
* Administrator publishes the model with constraints
* Number of query or frequency, output label or result vector
* Administrators configure these modes and also choose these options

## User
### Users can perform attacks
* Submit attack images
* Submit attack algorithm
### Users can train robust models
* Submit the trained models
### The system can
* Automatically attack published/submitted models using submitted attack images/algorithms
* Update the leaderboard

