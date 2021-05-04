# Agenda

Members attending:
- Kevin Moreland
- Angello Parrolivelli
- Joon Lee

Scrum master: Kevin Moreland

Meeting minutes: Angello Parrolivelli

## Meeting goal

Decide on the exercise we will implement for our blog post #1, start coding the exercise, and assign asynchronous work to finish coding the exercise

## Meeting tasks

* Decide on an exercise we will implement
* Create a repository for our coding exercise
* Get a start on the code for the exercise
* Assign asynchronous work to complete the exercise and documents steps to complete it

## Meeting minutes

The dataset we've decided to use is the Iris flower dataset. It has multiple output classes and thus we can teach users about having a multiple-neuron network. Furthermore, the data requires some encoding of the output variables. This and the loss function are good teaching points that we talked about in class.

The tools we're going to use will be from Keras as they have an easy-to-use library for neural networks with really good documentation. We're also going to use Pandas for data cleanup, storage, etc.

#### Blog post outline

* What is a neural network? How did we come up with the idea? What is the goal? etc.
* (MAYBE) what is a neuron? How does it work?
* Go through an exercise describing how to build a neural network and how to take in data and classify with it
  * Activation functions - what else is out there apart from sigmoid and softmax?
  * Metrics for accuracy (Precision, Recall, F1, accuracy)
  * Validation vs test set ; overfitting
  * Loss functions
  * Optimizer functions
* Exercise steps:
  1. Get the data from source into DataFrame
  2. Split into train, validation, and test
  3. Build and train neural network
  4. Get accuracy metrics and graphs
* (MAYBE) This will also cover some Pandas as we will need it for holding data? Maybe we'll just mention the tools and have links for docs?
