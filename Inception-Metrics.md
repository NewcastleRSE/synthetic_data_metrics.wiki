Within this evaluation approach there are two metrics:

- Inception Score (IS)
- Fréchet Inception Distance (FID)

Both utilise Google's open source pretrained deep classifier model Inception-v3. As such, they are only suitable for image data. It is also necessary for the images to be 'ImageNet-like', that is, containing object classes covered by the 1,000 object classes represented in ImageNet, and similar in terms of image quality and style. For example, CIFAR-10 meets this criteria since the 10 represented classes are a subset of those represented in ImageNet. 

## Inception Score 

Inception Score is an evaluation approach which only requires access to the synthetic dataset. For each image passed through the classifier, the output is a label distribution - a value between 0 and 1 for each class in the dataset, which together sum to 1 and provide the probability that the image belongs to the class. The sum over all label distributions is the marginal distribution. <md>

Inception Score then works on the premise that, in a good synthetic dataset, every image should distinctly look like something (narrow label distributions) and the dataset as a whole should have variety (wide marginal distribution). Since these shapes are the opposite of each other, a good synthetic image dataset should produce a high KL divergence between the label distribution and the marginal distribution for every image. <md>

Inception Score is the average of this divergence measure across samples. The metric produces a value between 1.0 and the number of classes in the dataset. The higher the value the better the dataset. <md>

The [authors](https://proceedings.neurips.cc/paper/2016/file/8a3363abe792db2d8761d6403605aeb7-Paper.pdf) of the metric suggest a large sample of synthetic data (>= 50k images). With this amount of data, the implementation divides the dataset into folds. For each fold, the data is passed through the model, the label distributions returned, and the metric calculated. The final output is then the mean and standard deviation of these per-fold metrics. The number of folds is implemented as a function argument with a default of 10. The final metric output will differ depending on the number of folds - clearly not a desirable property for a metric! This and other limitations of inception score are discussed [here](https://arxiv.org/pdf/1801.01973.pdf). There are also hardware requirements for using this metric on a large dataset such as CIFAR-10. These are explained in the README. <md>

## Fréchet Inception Distance 

TBC