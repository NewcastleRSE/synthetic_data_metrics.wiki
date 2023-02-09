# Dimension Reduced Metrics
- Dimension reduced metrics shallow compare two datasets and give two scores i.e. 'Dimension_Reduced_IoU_Score' and 'Dimension_Reduced_Dice_Coefficient' which can used to ascertain similarity between the two datasets. 

- It takes two numpy arrays each of which can consist of many samples, each of these samples can be multidimensional. But please make sure sample dimensions in the two dataset are same, And number of samples in both the datasets are similar.

- The method apply principal component analysis (PCA) to extract the first two principal components (PC) for each sample, these are then scaled using [MinMaxScaler](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.MinMaxScaler.html) to take value between 0-1000. This results in two-dimensional array of size 1000 x 1000 (the maximum value two PCs can take), this can be visualised as an image (Dataset_2PCA_Image). 

![Image made from two PCA components](https://user-images.githubusercontent.com/39707420/217846048-cdd5d3b2-6457-4705-a9c6-ab1da0de9b5a.jpg)

 A 'Dataset_2PCA_Image' is generated for each of the dataset, and IoU and Dice coefficient [IoU and Dice coefficient](https://towardsdatascience.com/metrics-to-evaluate-your-semantic-segmentation-model-6bcb99639aa2#:~:text=The%20Dice%20coefficient%20is%20very,similarity%20between%20predicted%20and%20truth.) score are calculated between the resulted two Dataset_2PCA_Images.   

 
   

