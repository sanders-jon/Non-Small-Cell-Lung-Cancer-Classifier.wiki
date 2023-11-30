This Wiki entry contains a condensed version of my research capstone project, which was submitted in July 2023. 

# Automated Classification of CT Scans in Cancer Pre-Screening




This project aims to address the challenges associated with cancer pre-screening through Computed Tomography(CT) scans, which are a critical tool in in the cancer screening process. These scans provide detailed images of the body's internal structures, but their interpretation requires significant expertise and can be time-consuming. The goal of this project is to develop an efficient and cost effective pipeline for the process of analyzing CT imagery to assist medical professionals in swift and accurate pre-screening assessments.



## Exploratory analysis

The image set consists of approximately 1000 CT scan images depicting adenocarcinoma, large cell carcinoma, squamous cell carcinoma, or normal lung tissue. Each image is of grayscale appearance and depicts cross sectional anatomy of the interior chest wall. Cancer will be identified as white discolorations within the lungs, shown as the blackened areas inside the chest's perimeter. These images are unlikely to be verifiable for the presence of cancer and require domain specific knowledge. All verification of the data was conducted by comparison to sample images from medical journals but no definitive statement on the validity of the images can be made.

### Definitions



**Adenocarcinoma**

![](https://github.com/sanders-jon/Non-Small-Cell-Lung-Cancer-Classifier/blob/main/Images/adenocarc.png)

**Squamous Cell Carcinoma**

![](https://github.com/sanders-jon/Non-Small-Cell-Lung-Cancer-Classifier/blob/main/Images/sqc.png)

**Large Cell Carcinoma**

![](https://github.com/sanders-jon/Non-Small-Cell-Lung-Cancer-Classifier/blob/main/Images/largecellcarc.png)

**Normal Lung Tissue**

![](https://github.com/sanders-jon/Non-Small-Cell-Lung-Cancer-Classifier/blob/main/Images/normal.png)

### Image Classes

![](https://github.com/sanders-jon/Non-Small-Cell-Lung-Cancer-Classifier/blob/main/Images/Image%20set%20samples.png)






### File Size

![](https://github.com/sanders-jon/Non-Small-Cell-Lung-Cancer-Classifier/blob/main/Images/file%20size%20histogram.png)
![](https://github.com/sanders-jon/Non-Small-Cell-Lung-Cancer-Classifier/blob/main/Images/average%20file%20size%20per%20class.png)

### File Dimensions

![](https://github.com/sanders-jon/Non-Small-Cell-Lung-Cancer-Classifier/blob/main/Images/Image%20Height%20by%20Label.png)
![](https://github.com/sanders-jon/Non-Small-Cell-Lung-Cancer-Classifier/blob/main/Images/Image%20Width%20by%20Label.png)
![](https://github.com/sanders-jon/Non-Small-Cell-Lung-Cancer-Classifier/blob/main/Images/image%20height%20and%20width.png)

### Image Mode

![](https://github.com/sanders-jon/Non-Small-Cell-Lung-Cancer-Classifier/blob/main/Images/image%20mode%20distribution.png)
![](https://github.com/sanders-jon/Non-Small-Cell-Lung-Cancer-Classifier/blob/main/Images/Color%20Channel%20histogram.png)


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



Q&A

Can small cell lung cancers be detected using this model?
- No. This model was trained on 4 common types of NSCLC found in CT imagery. For SCLC, the accepted method for diagnostic screening is Nuclear Magnetic Resonance. It is, however, possible for a model to be trained on NMRI image data.

Why was metadata extraction necessary?
- The training, testing and validation sets used in this project were gathered by a 3rd party and no information was provided on image sources or standards used for data gathering. An exploratory analysis of the data uncovered important differences in color channel configuration that affected a small number of training and validation images that required correction before processing.

- Why was exploratory analysis only conducted on the training and validation data?
Test data was not explored to reduce incidence of bias when determining model performance. Previewing test data may promote an unrealistic expectation for model performance.







