# 1)Make sure that you can run the source code.
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP10/Documentation/Original1.PNG)
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP10/Documentation/Original2.PNG)

# 2)Change the following hyperparameters in the source code and compare your results with the original model:

## a.change the train/test ratio and compare your findings with the original train/test split (70/30). Explain why you are observing these changes (if any).

### First I changed the ratio to 50/50

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP10/Documentation/change_ratio1-1.PNG)

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP10/Documentation/change_ratio1-2.PNG)

### Then I changed to the 60/40 

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP10/Documentation/change_ratio2-1.PNG)

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP10/Documentation/change_ratio2-2.PNG)

### Then I changed to the 80/20  

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP10/Documentation/change_ratio3-1.PNG)

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP10/Documentation/change_ratio3-2.PNG)


## b.Change the number of layers in model by adding a layer and dropping a layer (you need to do both) and compare the results with original settings.

## c.Change the dropout ratio in the model and compare results with original configuration (drop out =0.5). Explain any observed changes.

### 5 layers, dropout:0.3 

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP10/Documentation/change_layer1-1.PNG)

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP10/Documentation/change_layer1-2.PNG)

### 5 layers, dropout:0.4

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP10/Documentation/change_layer2-1.PNG)

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP10/Documentation/change_layer2-2.PNG)

### 4 layers, dropout:0.4

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP10/Documentation/change_layer3-1.PNG)

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP10/Documentation/change_layer3-2.PNG)


## d.Reduce the sampling of negative and neutral tweets and train the model again and compare it performance with original model. 

### Sample size:5000 

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP10/Documentation/change_sample1-1.PNG)

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP10/Documentation/change_sample1-2.PNG)

### Sample size:3000

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP10/Documentation/change_sample2-1.PNG)

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP10/Documentation/change_sample2-2.PNG)

### Sample size:9000

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP10/Documentation/change_sample3-1.PNG)

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP10/Documentation/change_sample3-2.PNG)


## e.Change the batch size and report the difference in model performance if any. 

### Batch size : 512
![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP10/Documentation/change_batch1-1.PNG)

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP10/Documentation/change_batch1-2.PNG)

### Batch size : 128

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP10/Documentation/change_batch2-1.PNG)

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP10/Documentation/change_batch2-2.PNG)

### Batch size : 400

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP10/Documentation/change_batch3-1.PNG)

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP10/Documentation/change_batch3-2.PNG)


## f.Report all the changes into a tabular form for easy comparison. 

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP10/Documentation/Table1.PNG)

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP10/Documentation/Table2.PNG)

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP10/Documentation/Table3.PNG)

![](https://github.com/Sonjongkook/KDM_Spring_2021-ICP-/blob/main/ICP10/Documentation/Table4.PNG)



