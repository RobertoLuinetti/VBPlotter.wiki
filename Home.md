This library is written in Visual Studio 2019 VB.net, you can include this library in your project to draw in a selected graphic area of the screen using logical coordinates instead of physical coordinates.

The commands available are partly inspired by graphical commands used in HP's Rocky Mountain BASIC language, specialized in measuring instruments management via the IEEE 488 interface bus (HP-IB), distribution is no longer available.

![Graph example](https://user-images.githubusercontent.com/63187365/78716484-419d5b00-791f-11ea-8a6b-cbf873e5aeb3.png)

To use library you first need to include a PictureBox in your form:

![Form Setup](https://user-images.githubusercontent.com/63187365/78718739-1f0d4100-7923-11ea-9cec-5e9e75c81417.png)

Then use the commad _**SetDisplayPhysicalArea**_ to define:

* physical size of PictureBox 
* physical position of bootom/left corner of plotter area into PictureBox
* physical dimension of plotter area 
 
_**SetDisplayPhysicalArea**_(VpicGraph As PictureBox, XWAreaPix As Single, YHAreaPix As Single, X0pix As Single, Y0pix As 
Single, XWDisplayPix As Single, YHDisplayPix As Single) 

* _**VpicGraph**_ name of used PictureBox 
* _**XWAreaPix**_ Horizontal physical dimension of PictureBox (number of pixel) 
* _**YHAreaPix**_ Vertical physical dimension of PictureBox (number of pixel) 
* _**X0pix**_ Physical position of left/bottom corner of plotter area 
* _**Y0pix**_ Physical position of left/bottom corner of plotter area
* _**XWDisplayPix**_ Horizontal physical dimension of plotter area (number of pixel)
* _**YHDisplayPix**_ Vertical physical dimension of plotter area (number of pixel)
