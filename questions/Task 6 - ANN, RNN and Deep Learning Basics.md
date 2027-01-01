# Task 6 – ANN, RNN and Deep Learning Basics: Question Bank

## Easy

1. What is deep learning, and how is it related to machine learning?
2. What is an artificial neural network (ANN)?
3. What are the main components of an artificial neuron?
4. What is the role of weights and biases in a neural network?
5. What is an activation function, and why is it needed?
6. What is the difference between a perceptron and a multi-layer perceptron?
7. What are the input layer, hidden layers, and output layer in an ANN?
8. What is a feed-forward neural network?
9. What is an epoch in neural network training?
10. What is a batch, and how does it differ from an epoch?
11. What is a loss function?
12. What is the purpose of an optimiser during neural network training?
13. What is backpropagation?
14. What is the vanishing gradient problem?
15. What is a recurrent neural network (RNN)?
16. What is the role of hidden state in an RNN?
17. How does an RNN process sequential data?
18. What is meant by a time step in an RNN?
19. Give examples of tasks where RNNs can be used.
20. What is the difference between training data and validation data when training a neural network?

## Intermediate

1. Explain how a signal moves through a feed-forward neural network during forward propagation.
2. Explain how backpropagation uses the chain rule to calculate gradients in a neural network.
3. Compare sigmoid, tanh, and ReLU activation functions in terms of their behaviour and common uses.
4. Why are non-linear activation functions important in a multi-layer neural network?
5. What is the difference between binary cross-entropy and categorical cross-entropy? When is each used?
6. How does gradient descent update the weights and biases of a neural network?
7. Compare batch gradient descent, stochastic gradient descent, and mini-batch gradient descent.
8. What is the learning rate, and what can happen if it is too high or too low?
9. What is overfitting in a neural network, and how can it be identified from training and validation curves?
10. Explain how dropout helps reduce overfitting.
11. What is L2 regularisation, and how does it affect the weights of a neural network?
12. Why is feature normalisation or standardisation often useful when training an ANN?
13. How does the number of hidden layers and neurons affect a network's capacity?
14. What is the difference between an ANN and an RNN in terms of how they handle input data?
15. Explain how an RNN uses the previous hidden state when processing the current time step.
16. What is backpropagation through time (BPTT), and why is it used for training RNNs?
17. Why can standard RNNs struggle to learn long-term dependencies?
18. What are sequence length and padding in the context of sequential data?
19. What is the difference between many-to-one and many-to-many RNN architectures?
20. Why should the order of observations generally be preserved when splitting time-series data into training and test sets?

## Advanced

1. Derive the forward-pass equations for a fully connected neural network with one hidden layer, including the role of the activation functions.
2. Explain how the chain rule is applied across multiple layers during backpropagation to compute weight gradients.
3. What is the role of weight initialisation in neural network training? Compare Xavier and He initialisation.
4. Explain why sigmoid and tanh activations can cause vanishing gradients in deep networks.
5. Compare ReLU with Leaky ReLU and ELU, including situations where standard ReLU may fail.
6. Explain the exploding gradient problem and discuss gradient clipping as a possible solution.
7. Describe the computational and memory implications of backpropagation through time in an RNN.
8. What is truncated backpropagation through time, and what trade-offs does it introduce?
9. Explain the architecture of a Long Short-Term Memory (LSTM) network, including its input, forget, and output gates.
10. How does a Gated Recurrent Unit (GRU) differ from an LSTM in its structure and gating mechanism?
11. Compare vanilla RNNs, LSTMs, and GRUs in terms of their ability to capture long-term dependencies.
12. What is teacher forcing in sequence modelling, and how can it create a difference between training and inference?
13. Explain the difference between an encoder-only, decoder-only, and encoder-decoder sequence architecture at a high level.
14. What is attention in sequence modelling, and how does it help address limitations of recurrent architectures?
15. Explain the difference between a unidirectional and bidirectional RNN. Why is a bidirectional model unsuitable for some real-time prediction settings?
16. What is the purpose of an embedding layer when processing categorical or token-based sequential inputs?
17. Explain how class imbalance can affect the training of a neural network and identify suitable ways to address it.
18. Compare early stopping, dropout, and weight regularisation as methods for controlling overfitting.
19. Why can a neural network achieve high training accuracy but poor validation performance? Discuss multiple possible causes.
20. Discuss the trade-offs between model depth, model width, computational cost, and generalisation.

## Critical Thinking

1. A feed-forward ANN achieves 99% training accuracy but only 72% validation accuracy. What could explain this gap, and how would you investigate and address it?
2. A neural network's training loss remains high and barely decreases. How would you distinguish between problems caused by the learning rate, model capacity, data preprocessing, and gradient flow?
3. A model's training loss decreases while its validation loss begins increasing. What does this pattern indicate, and what changes would you consider?
4. You are building a neural network to predict whether a bank customer will subscribe to a term deposit. The positive class is much smaller than the negative class. Why could accuracy be misleading, and which metrics would provide a better evaluation?
5. For the Bank Marketing task, numerical features have very different ranges and categorical features contain multiple possible values. What preprocessing decisions would you make, and how could incorrect preprocessing affect the model?
6. Two neural networks have similar validation accuracy, but one is much larger and slower. What additional factors would you consider before choosing which model to deploy?
7. A network performs well on randomly split data but poorly on data collected in a later time period. What might this reveal about the data or model, and how would you design a more reliable evaluation?
8. An ANN gives different results each time it is trained on the same dataset. Identify possible sources of variation and suggest ways to make comparisons more reliable.
9. You need to classify short customer-support messages using their word sequences. Why might an RNN be more suitable than a basic feed-forward ANN, and what limitations would remain?
10. An RNN performs well on short sequences but poorly on long ones. Explain the likely underlying issue and discuss whether an LSTM or GRU could help.
11. A standard RNN forgets information from the beginning of a long input sequence. How do gated recurrent architectures help preserve relevant information?
12. You are designing a system to predict the next sensor reading on a drone using past readings. Would you choose a unidirectional or bidirectional RNN for real-time prediction? Justify your choice.
13. A bidirectional RNN gives better results than a unidirectional RNN in an offline experiment. Why might the bidirectional model not be suitable for a live system?
14. An RNN trained with teacher forcing performs well during training but generates poor sequences during inference. Explain why this can happen and suggest possible remedies.
15. A dataset contains missing time steps and sequences of different lengths. What challenges does this create for RNN training, and how could the data be prepared?
16. A neural network achieves high recall but produces too many false alarms in a safety-monitoring application. How would you analyse the trade-off and choose an operating threshold?
17. A model trained on historical bank marketing data performs poorly after customer behaviour changes. What is distribution shift, and how could the model be monitored or adapted?
18. A deep network is not improving despite adding more hidden layers. Why might increasing depth fail to improve performance, and what alternatives would you investigate?
19. You have limited computing resources but need to deploy a neural network on an embedded device. How would you balance predictive performance, memory usage, inference speed, and power consumption?
20. You are asked to build a drone fault-prediction model using sequential sensor readings. Discuss how you would choose between a feed-forward ANN, a vanilla RNN, an LSTM, and a GRU, considering data size, sequence length, latency, and safety requirements.
