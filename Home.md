# PPT_Corrector
> PPT_Corrector is a tool specially designed for taking photos of PPT in class. This tool is also the course project of iOS Development Course, 2019 Fall.
## General Description
**PPT修正器** 是一个PPT矫正工具，想法来源于上课使用系统默认相机拍摄ppt时出现的问题：
1. ppt页面占照片中的比例过小
2. ppt页面往往发生形变
3. 课程结束后需要手动整合课程ppt
## Function Description
**PPT修正器** 功能为根据拍摄ppt的时间和课程表，自动将获取的ppt保存到对应课程的笔记本，课程笔记本可导出为pdf文件。  
**PPT修正器** 分为三个界面:
### 拍摄界面
* 拍摄基础界面  
中间区域为图片预览区，显示修正过后的图片;下方为选择照片按钮，可以拍摄或从图片库选择图片;  
上方标签标识了当前课程信息;右上角 **Save** 按钮用于保存图片到笔记本;  

<img src="https://raw.githubusercontent.com/wiki/BrandonZu/PPT_Process/1.jpg" width="200">  

* 修正图片  
> Warning:   
修正图片功能目前无法做到准确修正出所有图片，在 **未分类笔记本中** 提供了两个可以正确修正的图片样例

通过 **Take Photo** 按钮选择图片

<img src="https://raw.githubusercontent.com/wiki/BrandonZu/PPT_Process/2.jpg" width="200">  

图片会根据 **Vision** 框架识别出的矩形进行修正，下图是修正前后对比:

<img src="https://raw.githubusercontent.com/wiki/BrandonZu/PPT_Process/4.jpeg" width="200">  
<img src="https://raw.githubusercontent.com/wiki/BrandonZu/PPT_Process/3.jpg" width="200">  

如果给定图片中没有检测到ppt，则会保持原样并提示

<img src="https://raw.githubusercontent.com/wiki/BrandonZu/PPT_Process/5.jpg" width="200">  

* 保存
点击 **保存** 按钮将图片保存至笔记本，由于目前无课程，因此自动保存至 **未分类笔记本**

<img src="https://raw.githubusercontent.com/wiki/BrandonZu/PPT_Process/6.jpg" width="200">  
<img src="https://raw.githubusercontent.com/wiki/BrandonZu/PPT_Process/8.jpg" width="200">  

### 笔记本界面
笔记本基础界面如下  
列表中包括所有存在课程的笔记本和一个默认的 **未分类笔记本**

<img src="https://raw.githubusercontent.com/wiki/BrandonZu/PPT_Process/7.jpg" width="200">  

点击笔记本后，进入笔记详情界面，展示所有内容

<img src="https://raw.githubusercontent.com/wiki/BrandonZu/PPT_Process/8.jpg" width="200">  

* 导出  
点击 **导出** 按钮可以将笔记本导出为PDF文件

<img src="https://raw.githubusercontent.com/wiki/BrandonZu/PPT_Process/9.jpg" width="200">  

### 课程表
课程表基础界面如下
