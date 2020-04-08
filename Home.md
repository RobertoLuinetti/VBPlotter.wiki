This library is written in Visual Studio 2019 VB.net, you can include this library in your project to draw in a selected graphic area of the screen using logical coordinates instead of physical coordinates.

The commands available are partly inspired by graphical commands used in HP's Rocky Mountain BASIC language, specialized in measuring instruments management via the IEEE 488 interface bus (HP-IB), distribution is no longer available.

![Graph example](https://user-images.githubusercontent.com/63187365/78716484-419d5b00-791f-11ea-8a6b-cbf873e5aeb3.png)

Below the diagram of coordinate system of the library, note that the origin of the axes of the PictureBox Area is positioned bottom/left instead of top/left as expected by the PictureBox object, in this way the assignment of the origin is more easy as well as the assignment of the logical scale.

![image](https://user-images.githubusercontent.com/63187365/78826317-986b6900-79e1-11ea-9535-ebff36b8dc8d.png)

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

**SetScale**(XL As Single, XR As Single, YB As Single, YT As Single) 
* _**XL**_ (XLeft) ee 
* _**XR**_ (XRight) ff 
* _**YB**_ (YBottom) ff 
* _**YT**_ (YTop) ff

* _Dim bm As New Bitmap(Xwide, Ywide)            'initialize graphics step 1/3_
* _Dim gr As Graphics = Graphics.FromImage(bm)   'initialize graphics step 2/3_
* _gr.Clear(Color.Black)                         'initialize graphics step 3/3_

_**Frame**_(gr As Graphics, P As Pen)
gr
P

_**Axes**_(gr As Graphics, P As Pen, XCenter As Single, YCenter As Single, Optional Xtick As Single = 0, Optional Ytick As Single = 0)
gr
P
XCenter 
YCenter 
Optional Xtick
Optional Ytick 

_**Grid**_(gr As Graphics, P As Pen, XCenter As Single, YCenter As Single, Xstep As Single, Ystep As Single)
gr
P
XCenter 
YCenter 
Xstep 
Ystep 

_**GraphTitle**_(gr As Graphics, Title As String, Font As String, Size As Single)
gr
Title
Font
Size

_**XTitle**_(gr As Graphics, Title As String, Font As String, Size As Single)
gr
Title
Font
Size

_**YTitle**_(gr As Graphics, Title As String, Font As String, Size As Single)
gr
Title
Font
Size

_**XTickLabel**_(gr As Graphics, XCenter As Single, TiskStep As Single, Font As String, Size As Single)
gr
XCenter 
TiskStep 
Font 
Size 

_**YTickLabel**_(gr As Graphics, Ycenter As Single, TiskStep As Single, Font As String, Size As Single)

_**Draw**_(gr As Graphics, P As Pen, x1 As Single, y1 As Single, x2 As Single, y2 As Single)

_**Plot**_(gr As Graphics, C As Color, x1 As Single, y1 As Single)

_**DrawLogicRect**_(gr As Graphics, C As Color, RX0 As Single, RY0 As Single, Xw As Single, Yh As Single)

_**GetPhysicalCoords**_(ByVal XL As Single, ByVal YL As Single, ByRef XP As Single, ByRef YP As Single)








