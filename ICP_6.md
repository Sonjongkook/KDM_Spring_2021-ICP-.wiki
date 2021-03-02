# 1. Downloadthe data and source cod

# 2. Pick 3 hyperparameters and change their values (you may need to find the allowable values for those hyper parameters). Note once you picked the 3 hyperparameters you need to use them for all the other
## I picked 3 hyperparameter num_topics passes alpha

# Run 1: source code hypeparameter num_topics = 7 passes= 15 alpha = auto
## This is given hyperparameter in the source code
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP6/Documentation/1-1.PNG)
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP6/Documentation/1-2.PNG)
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP6/Documentation/1-3.PNG)


# Run 2: hypeparameter num_topics =3 passes= 10 alpha = 0.1
## I tried to lower each hyperparameter but the result is not good. below the given coherence score
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP6/Documentation/2-1.PNG)
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP6/Documentation/2-2.PNG)
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP6/Documentation/2-3.PNG)


# Run 3: hypeparameter num_topics =2 passes= 8 alpha = auto
## To make sure, I set even lower number of topics and passes and the coherence score is low so we can conclude 
## to get higher coherence score we need to increase num_topics and passes
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP6/Documentation/3-1.PNG)
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP6/Documentation/3-2.PNG)
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP6/Documentation/3-3.PNG)

# Run 4: hypeparameter num_topics =8 passes= 18 alpha = symmetric
## By increase both topics and passes one can find out that the coherent score increase
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP6/Documentation/4-1.PNG)
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP6/Documentation/4-2.PNG)
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP6/Documentation/4-3.PNG)

# Run 5: hypeparameter num_topics =7 passes= 20 alpha = auto
## To tune more deeply, Setting num_topic 7 and num_passes 20 we could get better coherent score
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP6/Documentation/5-1.PNG)
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP6/Documentation/5-2.PNG)
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP6/Documentation/5-3.PNG)

# Run 6: hypeparameter num_topics =6 passes=25 alpha = auto
## Change the num topic and passes and not much change in this case
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP6/Documentation/6-1.PNG)
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP6/Documentation/6-2.PNG)
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP6/Documentation/6-3.PNG)

# Run 7: hypeparameter num_topics =5 passes= 23 alpha = symmetric
## Change the num topic to 5 and passes to 23 and alpha for symmetric but not much change in this case
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP6/Documentation/7-1.PNG)
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP6/Documentation/7-2.PNG)
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP6/Documentation/7-3.PNG)

# Run 8: hypeparameter num_topics =6 passes= 15 alpha = 0.1
## Change the num topic 6 and passes 15 and alpha 0.1 and we could get the highest score
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP6/Documentation/8-1.PNG)
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP6/Documentation/8-2.PNG)
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP6/Documentation/8-3.PNG)

# Run 9: hypeparameter num_topics =6 passes= 20 alpha = 0.1
## Change the num topic to 6 and passes to 20 and alpha for symmetric and lower than the given one not that good change
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP6/Documentation/9-1.PNG)
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP6/Documentation/9-2.PNG)
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP6/Documentation/9-3.PNG)

# Run 10: hypeparameter num_topics =5 passes= 20 alpha = auto
## Change the num topic to 5 and passes to 20 and alpha for auto higher than before
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP6/Documentation/10-1.PNG)
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP6/Documentation/10-2.PNG)
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP6/Documentation/10-3.PNG)


# 3. Write down thecoherence scores, the 3 hyperparameters and their values, and compare them with each other and with the base line source code values (coherence score = 0.423).

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP6/Documentation/Table.PNG)

# 4.Justify your selection of 3 hyperparameters and their respective values in each of these runs

1) Number of Topics
: number of topics are directly related with coherence score. The coherence score seems to increase with the number of topic but
Not equally just a trend. I used range of 2 to 8 of topics. after many trial I could figure out that the best number of topic in this
Icp is 5 or 6. 

2) Number of passes 
: the number of passes control how often the model is trained on the entire corpus Each time the pass occurs we repeat a particular loop over each document. The optimal number of passes in our ICP I can assume 15~20. I tried a number of passes at a very high number but it could not give any increase of coherence score after some degree.

3)Alpha
The alpha model can be set to symmetric where the symmetric score is calculated in genism by dividing 1.0/number of topics. Alpha can be set to 'symmetric’, ‘asymmetric’, or ‘auto’. For ‘auto’, the model automatically learns the best values for the hyperparameters as it is trained on more and more data. The trade-off is that ‘auto’ takes longer to compute. In our ICP I varied the alpha value from 0.1 symmetric, auto. High coherence score came out when alpha was auto or 0.1


# 5.In your opinion, for each of these 3 hyperparameters what is the best value and why ?  

From my trial I could have concluded that the best 3 hyperparapeter value is number_topic 6 num_passes 15 alpha 0.1 because I could get 
best coherent score


# What I learned in the ICP
I could have learned the LDA model more deeply. I could understand the hyperparameters of the model and How change them to tune the model. I tried several times with changing parameter And could have insight what is the optimal value for the coherence score. coherence is a set of statements or facts that is said to be coherent, if they support each other. Thus, a coherent fact set can be interpreted in a context that covers all or most of the facts.

# What the challenge you have faced
Everything was good for me

#  video (url of your YouTube video) of all the tasks that you have performed in the wiki page 

### Video URL: [Youtube_Video](https://www.youtube.com/watch?v=xlQk0p_trgg)

##  Complete the Feedback form
