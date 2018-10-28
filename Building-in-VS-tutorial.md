### **Guide to building CCExtractor windows.exe in Visual Studio 2015+**
 Go to: https://github.com/CCExtractor/ccextractor
 You will see this page. Press the green “Clone or download” button, and click Open in Desktop. It will take you to Github Desktop, then press clone.
 ![alt text](https://github.com/CCExtractor/ccextractor/tree/master/troubleshooting/images/build-img1)
 Open up your Visual Studio version. Go to the top right and click File -> Open -> Open Project/Solution. Browse to Github -> CCExtractor -> Windows, and select ccextractor.sln, then hit open.
 ![alt text](https://github.com/CCExtractor/ccextractor/tree/master/troubleshooting/images/build-img2)
 The project will open, you can see the tree on the right. Right click the ccextractor project and click build.
 ![alt text](https://github.com/CCExtractor/ccextractor/tree/master/troubleshooting/images/build-img3)
 It should take a few moments, then say build successful:
 ![alt text](https://github.com/CCExtractor/ccextractor/tree/master/troubleshooting/images/build-img4)

### **Guide to solving v141_xp build issue in Visual Studio 2015+**
 With only the default build tools installed you might receive an error that looks like this when trying to build:
 ![alt text](https://github.com/CCExtractor/ccextractor/tree/master/troubleshooting/images/v141_xp-img1)
 It means you are missing the correct build tools to build this project. This is an easy fix! Open Visual Studio Installer.
 ![alt text](https://github.com/CCExtractor/ccextractor/tree/master/troubleshooting/images/v141_xp-img2)
 I have Visual Studio Community 2017, but whatever you have installed should be on the top left. Click modify. Once the new screen opens, there will be options on the right side, click Desktop development with C++.
 ![alt text](https://github.com/CCExtractor/ccextractor/tree/master/troubleshooting/images/v141_xp-img3)
 Under optional, select the the two highlighted tools in the picture above. In the bottom right corner it will show the amount of space required for the addition, ensure you have enough space on your disk, then click Modify. If Visual Studio doesn't open up after modifying, open the ccextractor.sln again. Right click the project and click build, and this time it should be successful!
 ![alt text](https://github.com/CCExtractor/ccextractor/tree/master/troubleshooting/images/v141_xp-img4)