* For this ICP we used a text data to train the model for text generation, however RNN (including LSTM) are well known for time series data.
* Find a time series data (for example a company’s stock report etc.) and create an RNN (or LSTM) to train on that data and  make predictions (for example predicting the stocks for that company). 
* This will be a supervised regression problem, so compare the model prediction with actual values and report on model performance (accuracy and other evaluation parameters).  

Here I used a stock price data of the disney

1. Build a multi-layer LSTM recurrent neural network to predict the last value of a sequence of values i.e. the Disney stock price in this example.

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP12/Documentation/1.PNG)

2. The next step is to split the data into training and test sets to avoid overfitting and to be able to investigate the generalization ability of our model. The target value to be predicted is going to be the “Close” stock price value.

Normalization is a good idea before model fitting, since this will boost the performance.


![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP12/Documentation/2.PNG)

3. We will build the LSTM with 50 neurons and 4 hidden layers. Finally, we will assign 1 neuron in the output layer for predicting the normalized stock price. and set dropout ratio for 0.3.
And I have used Adam gradient descent optimizer.

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP12/Documentation/3.PNG)

4. Visualize the Results

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP12/Documentation/4.PNG)