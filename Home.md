This Wiki entry contains a condensed version of my research capstone project, which was submitted in July 2023. 

# Automated Classification of CT Scans in Cancer Pre-Screening




This project aims to address the challenges associated with cancer pre-screening through Computed Tomography(CT) scans, which are a critical tool in in the cancer screening process. These scans provide detailed images of the body's internal structures, but their interpretation requires significant expertise and can be time-consuming. The goal of this project is to develop an efficient and cost effective pipeline for the process of analyzing CT imagery to assist medical professionals in swift and accurate pre-screening assessments.



## Exploratory analysis

The image set consists of approximately 1000 CT scan images depicting adenocarcinoma, large cell carcinoma, squamous cell carcinoma, or normal lung tissue. Each image is of grayscale appearance and depicts cross sectional anatomy of the interior chest wall. Cancer will be identified as white discolorations within the lungs, shown as the blackened areas inside the chest's perimeter. These images are unlikely to be verifiable for the presence of cancer and require domain specific knowledge. All verification of the data was conducted by comparison to sample images from medical journals but no definitive statement on the validity of the images can be made.

### Label Data

![](https://github.com/sanders-jon/Non-Small-Cell-Lung-Cancer-Classifier/blob/main/Images/Image%20set%20samples.png)

The dataset consists of approximately 3,000 images for one of four classification types, Adenocarcinoma, Squamous Cell Carcinoma, Large Cell Carcinoma and normal lung tissue images. These can be found within the dataset zip file and which includes a pre-configured folder schema with three main folders are split for 70% training, 20% testing and 10% validation.


### File Size

![](https://github.com/sanders-jon/Non-Small-Cell-Lung-Cancer-Classifier/blob/main/Images/file%20size%20histogram.png)

To determine image preprocessing requirements, file size has been analyzed using python and the seaborn library. It can be seen that file sizes are _mostly_ uniform and less than 200 kilobytes. There are some outliers which are almost entirely composed of the 'normal' class as seen in the figure below. 

![](https://github.com/sanders-jon/Non-Small-Cell-Lung-Cancer-Classifier/blob/main/Images/average%20file%20size%20per%20class.png)

File size is correlated to increased height and width, given the images have the same color channel configuration. 

### File Dimensions

An analysis of the file dimensions can help inform on what adjustments can be made during the data augmentation phase. Images are scaled down and various transformations are applied, such as cropping and shearing, to synthetically increase the diversity of the data set. If images vary sufficiently in height or length it may be wise to limit cropping on either axis to avoid removing regions of the image where cancer can occur. 

![](https://github.com/sanders-jon/Non-Small-Cell-Lung-Cancer-Classifier/blob/main/Images/Image%20Height%20by%20Label.png)

All three of the cancer CT-scan labels are uniform in size. Normal images vary more, but this is not concerning as any data augmentation is unlikely to remove regions of the image that could be deemed cancerous.

![](https://github.com/sanders-jon/Non-Small-Cell-Lung-Cancer-Classifier/blob/main/Images/Image%20Width%20by%20Label.png)

Height and width are mostly uniform with some outliers in the adenocarcinoma class. Adenocarcinoma is typically identified in the outer tissues in the lungs and excessive cropping of the images may remove affected regions of the sample. However, the number of images of outlying dimensions is very low and unlikely to make a significant impact on the number of false negative classifications.

![](https://github.com/sanders-jon/Non-Small-Cell-Lung-Cancer-Classifier/blob/main/Images/image%20height%20and%20width.png)

The majority of images are clustered together within a tight range, with few extreme outliers. Data augmentation will be used with limited image cropping. 

### Image Mode

![](https://github.com/sanders-jon/Non-Small-Cell-Lung-Cancer-Classifier/blob/main/Images/image%20mode%20distribution.png)

A distribution of the three color channel configurations seen in the data set shows images to primarily be RGBA and RGB and few L (Grayscale) images. Meta-data for image mode may be different from what is viewed on a monitor. Modern computer monitors can apply modification to an image before projection and may be hard to differentiate, as seen below.

![](https://github.com/sanders-jon/Non-Small-Cell-Lung-Cancer-Classifier/blob/main/Images/Sample%20of%20Image%20color%20channels.png) 

The monitor used during this analysis projected L type images in color and RGB/RGBA images with a greyscale appearance.

![](https://github.com/sanders-jon/Non-Small-Cell-Lung-Cancer-Classifier/blob/main/Images/Color%20Channel%20histogram.png)

A histogram of the color channel arrays scraped from the meta data gives a clearer look at how colors are distributed in the samples. The color channel arrays are configured as (R, G, B, A), where each color is an integer value, 0 to 255. The presence of the alpha channel is a filter which sets the opacity of the image, allowing for CT scans to show more depth-wise detail in the image. 

### Model Architecture

![](https://github.com/sanders-jon/Non-Small-Cell-Lung-Cancer-Classifier/blob/main/Images/VGG16Architecture.png)



## Results

![](https://github.com/sanders-jon/Non-Small-Cell-Lung-Cancer-Classifier/blob/main/Images/epochVGG16.png)
![](https://github.com/sanders-jon/Non-Small-Cell-Lung-Cancer-Classifier/blob/main/Images/LossVGG16.png)
![](https://github.com/sanders-jon/Non-Small-Cell-Lung-Cancer-Classifier/blob/main/Images/MicroMacroAvgVGG16.png)
![](https://github.com/sanders-jon/Non-Small-Cell-Lung-Cancer-Classifier/blob/main/Images/MulticlassROCAUCVGG16.png)



# Limitations

##Model Selection

The two potential Convolutional Neural Networks used (VGG-16 and ResNet50) have been chosen for their low resource requirements when compared to comparable models. Both models can be trained sufficiently on the project data in less than five minutes using budget consumer grade hardware and per-trained weights. While other neural network architectures such as DenseNet or Inception architectures may be more proficient on enterprise hardware their performance potential was not valued over the increased speed and interpret-ability of VGG-16 and ResNet50 architectures.

## Optimization

![](https://github.com/sanders-jon/Non-Small-Cell-Lung-Cancer-Classifier/blob/main/Images/Optimizer%20comparison.png)

## Hardware
Computing requirements for the tasks developed within this project are dependent on image size, augmentation parameters, training length and the total number of training images in the data set. For this project an Nvidia RTX 3060 with 12 gigabytes of VRAM were used for local training. The Google Colab notebook provided can run to completion on TPU with similar efficiency. 



## Q&A

Can small cell lung cancers be detected using this model?
- No. This model was trained on 4 common types of NSCLC found in CT imagery. For SCLC, the accepted method for diagnostic screening is Nuclear Magnetic Resonance. It is, however, possible for a model to be trained on NMRI image data.

Why was metadata extraction necessary?
- The training, testing and validation sets used in this project were gathered by a 3rd party and no information was provided on image sources or standards used for data gathering. An exploratory analysis of the data uncovered important differences in color channel configuration that affected a small number of training and validation images that required correction before processing.

- Why was exploratory analysis only conducted on the training and validation data?
Test data was not explored to reduce incidence of bias when determining model performance. Previewing test data may promote an unrealistic expectation for model performance.

- Why use VGG-16?

VGG-16 is more than capable for a multi-label classification task composed of only a few classes. This architecture may not be the most advanced (or interesting) but it makes up for that in simplicity and speed.







