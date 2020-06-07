# Glades Machine Learning
Welcome to the glades-ml wiki!

glades-ml is a Feed Forward Neural Network Machine Learning library. glades-ml comes with the [NNCreator](https://github.com/MeeseeksLookAtMe/NNCreator) GUI interface for testing and editing neural networks.
We support a variety of optimizations and generalization techniques that you can tune either in our interface or programmatically.

## Glades

This is the API interface to use the neural networks and meta-networks.

## Neural Network (NNetwork)

This class contains a `Structure` and a `State` class to represent a Feed Forward Neural Network.

## Meta Network

A Meta-Network is a collection of NNetworks.

## State

This maintains the weight information and other runtime instance information. This keeps track of edges, nodes, and layers.

## Structure

This creates the skeleton of the network. This does **not** contain weights! These set of classes help us create a skeleton of a neural network. This allows us to create many `State` instances per Structure for repeated testing.

## GMath

GMath contains machine learning helper functions like one hot encoding and activation functions.