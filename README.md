# Data-Efficient and Interpretable Classification of Circulating Tumor Cell Phenotypes in Microfluidic Devices via Deep Learning

![Static Badge](https://img.shields.io/badge/Python-%233776AB?logo=python&logoColor=white)
![Static Badge](https://img.shields.io/badge/PyTorch-%23EE4C2C?logo=pytorch&logoColor=white)
[![GitHub License](https://img.shields.io/github/license/sjsusu/ctc-classification-model)](https://github.com/sjsusu/ctc-classification-model/blob/main/LICENSE)
![Static Badge](https://img.shields.io/badge/cs.LG-arXiv%3A2608.16870-grey?logo=arxiv&logoColor=white&labelColor=%23B31B1B&link=https%3A%2F%2Farxiv.org%2Fabs%2F2608.16870)


![CNN model architecture](images/architecture.png)

This repository provides the codebase for "*Data-Efficient and Interpretable Classification of Circulating Tumor Cell Phenotypes in Microfluidic Devices via Deep Learning*" [[paper](https://arxiv.org/abs/2608.16870)]. The model provided improves upon the CNN architecture proposed in "*Classification of Circulating Tumor Cells Using Machine Learning on Microfluidic Trajectory Data*" [[paper](https://www.researchgate.net/publication/386684401_Classification_of_Circulating_Tumor_Cells_Using_Machine_Learning_on_Microfluidic_Trajectory_Data)] [[repo](https://github.com/imsanjoykb/Microfluidic-Device-Data-CTC_Model)].

## Introduction
Accurate classification of circulating tumor cell (CTC) phenotypes can provide valuable insight into assessing cancer metastasis. Label-free microfluidic devices provide a hydrodynamic obstacle course that transforms subtle biophysical characteristics of CTCs, including size and deformability, into distinct kinematic trajectories. However, the highly nonlinear fluid–structure interactions governing these trajectories make the inverse problem of inferring cellular phenotype from trajectory data analytically intractable. While deep neural networks (DNNs) has emerged as a powerful approach for addressing this inverse problem, its effectiveness is constrained by the limited availability of trajectory data and the lack of physical interpretability inherent to its black-box nature. 

To address these challenges, we propose an interpretable and data-efficient DNN framework for trajectory-based CTC classification. To mitigate the scarcity of data, we develop Subsequence (*SubSeq*), a targeted augmentation strategy that randomly extracts informative local trajectory segments during training to promote learning from localized patterns. To interpret the trained DNN, we further apply Gradient-weighted Class Activation Mapping ([Grad-CAM](https://openaccess.thecvf.com/content_ICCV_2017/papers/Selvaraju_Grad-CAM_Visual_Explanations_ICCV_2017_paper.pdf)) to identify the trajectory features and physical regions of the microfluidic device that drive model predictions.

This repository includes the processed simulation data, training code for various augmentation methods, and our Grad-CAM implementation. 

## File Structure
```
main
│
├── data                   % processed data
│   ├── test.npz
│   └── train.npz
│
├── images
│
├──  training              % trainings by augmentation method
│   ├── cutout.ipynb
│   ├── mixup.ipynb
│   ├── original.ipynb     % no augmentation performed
│   └── subseq.ipynb
│
├── environment.yml        % conda environment
├── gradcam.ipynb          % Grad-CAM implementation
├── LICENSE
└── README.md
```
Original data is available in the [ Microfluidic-Device-Data-CTC_Model](https://github.com/imsanjoykb/Microfluidic-Device-Data-CTC_Model/tree/master/NewTimeSeriesDataForCells) repository by [imsanjoykb](https://github.com/imsanjoykb) (Sanjoy Kumar), under the ```soft_dir``` and ```hard_dir``` directories.

## Required Packages
* NumPy
* PyTorch
* Scikit-learn
* Matplotlib
* Seaborn

Packages are available together in [```environment.yml```](environment.yml) for conda:
```
conda env create -f environment.yml
```

## Running Project
After obtaining required packages, any notebook in the [```training```](training) directory can be run.

## Citation
```
@misc{su2026dataefficientinterpretableclassificationcirculating,
      title={Data-Efficient and Interpretable Classification of Circulating Tumor Cell Phenotypes in Microfluidic Devices via Deep Learning}, 
      author={Serena Su and Yifan Wang and Senwei Liang},
      year={2026},
      eprint={2608.16870},
      archivePrefix={arXiv},
      primaryClass={cs.LG},
      url={https://arxiv.org/abs/2608.16870}, 
}
```