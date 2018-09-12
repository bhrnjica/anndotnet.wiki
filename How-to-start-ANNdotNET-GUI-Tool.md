
In order to compile and build ANNdotNET solution, the following actions must be performed:
- Clone solution by typing: `git clone https://github.com/bhrnjica/anndotnet` in console,
- Run Visual Studio 2017 and open anndotnet.sln solution file,
- Set **anndotnet.tool.net** – as startup project,
- Change system architecture of the solution from _Any CPU_ to _x64_.

<img src="https://bhrnjica.files.wordpress.com/2018/09/anndotnetv1-0confmng.jpg" alt="alt text" width="450">

- Once the previous actions are performed the Solution window looks like:

![Solution Explorer](https://bhrnjica.files.wordpress.com/2018/09/anndotnetv1-0solution01.jpg)

- From the Program.cs file select one of several implemented solutions un-comment the code and run the solution. For example un-comment Iris sample which is presented in the following code snippet:

```csharp
//Iris flower recognition
//Famous multi class classification datset: https://archive.ics.uci.edu/ml/datasets/iris
var mlConfigFile2 = "./model_mlconfigs/iris_mlconfig";
Console.WriteLine(Environment.NewLine);
Console.WriteLine($"****Iris flower recognition****");
Console.WriteLine(Environment.NewLine);
var token2 = new CancellationToken();
MachineLearning.Run(mlConfigFile2, DeviceDescriptor.UseDefaultDevice(), token2, trainingProgress, null);
```

- Once the project is executed the following output is present:
![](https://bhrnjica.files.wordpress.com/2018/09/anndotnetv1-0-iris-example2.jpg)

The output Window start by problem title ( in this case “Iris Flower Identification”), then depending on training parameters the training progress is written in the console window. Once the training process is finished, the best model is selected and evaluated against test dataset. The result of evaluation is stored in csv file format which can be easily opened for further analysis.