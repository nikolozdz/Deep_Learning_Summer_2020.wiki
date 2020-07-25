# DL ICP 3 

***

* 1.In the code provided,there are three mistake which stop the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run
* 2.Add embedding layer to the model, did you experience any improvement?
* 3.Apply the codeon 20_newsgroup data set we worked in the previous classesfromsklearn.datasets importfetch_20newsgroupsnewsgroups_train =fetch_20newsgroups(subset='train', shuffle=True, categories=categories,)
* **Bonus question**
* 1.Plot the loss and accuracy using history object


***

## Task 1 Errors

[Corrected Code](https://github.com/nikolozdz/Deep_Learning_Summer_2020/blob/master/DL_ICP3/1.py)

### 1. Input_dim not defined. Line 30.
### 2. We have 2 labels and model was getting 5, so line 31 5 was changed to 2.
### 3. I filter labels so it could be that.


***

## Task 2 Embedding Layer
[Code Lines 35-41](https://github.com/nikolozdz/Deep_Learning_Summer_2020/blob/master/DL_ICP3/2.py)

### Adding this type of layer improved performance, accuracy is increasing linearly. Plots will be in the bonus section below and the improvement is visible there.


***
## Task 3 Fetch20NewsGroup

[Code Line 12](https://github.com/nikolozdz/Deep_Learning_Summer_2020/blob/master/DL_ICP3/3.py)



***

## **Bonus - Plots **

### Task 1 

![](https://github.com/nikolozdz/Deep_Learning_Summer_2020/blob/master/DL_ICP3/Documentation/1%20acc.png?raw=true)
![](https://github.com/nikolozdz/Deep_Learning_Summer_2020/blob/master/DL_ICP3/Documentation/1%20loss.png?raw=true)

### Task 2 

![](https://github.com/nikolozdz/Deep_Learning_Summer_2020/blob/master/DL_ICP3/Documentation/2%20acc.png?raw=true)
![](https://github.com/nikolozdz/Deep_Learning_Summer_2020/blob/master/DL_ICP3/Documentation/2%20loss.png?raw=true)

### Task 3

![](https://github.com/nikolozdz/Deep_Learning_Summer_2020/blob/master/DL_ICP3/Documentation/3%20acc.png?raw=true)
![](https://github.com/nikolozdz/Deep_Learning_Summer_2020/blob/master/DL_ICP3/Documentation/3%20loss.png?raw=true)



***

# **Summary**

## In this ICP I learned about Embedding layer and fetch20newsgroup.




