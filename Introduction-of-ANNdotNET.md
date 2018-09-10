# Introduction
![ANNdotNET v1.0](https://github.com/bhrnjica/anndotnet/blob/master/ANNdotNET/ANNdotNET.Wnd.App/Images/annLogo_start2.png )
ANNdotNET –  is an open source project for deep learning. The project is written in C# on .NET Core platform, except GUI Tool which is written in .NET Framework. The project can be run as standard Windows Desktop application, but also provides API and infrastructure to run as a Console Application in .NET Core. 

The project is based on Microsoft CNTK (CogNitive ToolKit) Microsoft open source library for deep learning. It is supposed to be higher API for deep learning in .NET, but also provides, data preparation and transformation from rawDataSet in to mlreadyDataset, monitoring the training process with additional evaluation functions, capability of early stopping during training, model evaluation and validation, exporting and deployment options. 

The process of creating, training, validation, evaluating and exporting models is provided from the GUI application and does not require knowledge for supported programming languages. The ANNdotNET is ideal for engineers and data scientists  which are not familiar with programming languages.
![ANNdotNET v1.0 Start Window](https://bhrnjica.files.wordpress.com/2018/09/anndotnetv1-0startwnd.jpg)

There are dozens of pre-calculated projects included in the installer which can be opened from the Start page as well as from Console tool. The projects are based on famous datasets from several categories: regression, binary and multiclass classification problems, image classifications, times series, ….
In pre-calculated projects the user can find how to use various neural network configurations e.g. feed forward, deep neural network, LSTM recurrent nets, embedding and drop out layers. Also, each project can be modified in terms of change its network configuration, learning and training parameters, as well as create new model configuration.
In order to change the neural network configuration model, ANNdotNET implements network designer capable of creating neural network model of any configuration, and any combination of layers. The network designer is based on layer concept which the user can add, delete or modify simply as list view items.     

# Software Requirements

ANNdotNET is pure x64 application, and cannot run on x86 (32 bit) systems. In order to run the application, the following requirements must be met:
- Windows 7, 8 or 10 with x64 architecture
- .NET 2.0 and NET Framework 4.7.1
- CPU/GPU support.

Note: The application automatically detects GPU capability on your machine and use it in training and evaluation, otherwise it will use CPU.
