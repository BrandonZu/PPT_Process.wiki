# PPT_Corrector
> PPT_Corrector is a tool specially designed for taking photos of PPT in class. This tool is also the course project of iOS Development Course, 2019 Fall.   
PPT_Corrector is written in Swift 5, based on XCode 11.
## Overview
**PPT修正器** 是一个PPT矫正工具，想法来源于上课使用系统默认相机拍摄ppt时出现的问题：
1. ppt页面占照片中的比例过小
2. ppt页面往往发生形变
3. 课程结束后需要手动整合课程ppt
## Function Description
**PPT修正器** 功能   
根据拍摄ppt的时间和课程表，自动将获取的ppt保存到对应课程的笔记本，课程笔记本可导出为pdf文件。     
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

### 课程表界面
课程表基本界面如下

<img src="https://raw.githubusercontent.com/wiki/BrandonZu/PPT_Process/10.jpg" width="200"> 

按照NJU课程表进行了如下设置:
1. 每周五天，每天共11节课  
2. 每节课的开始时间分别为 8:00 9:00 10:00 11:00 14:00 15:00 16:00 18:30 19:30 20:30  

* 添加课程   
点击右上角的 **+** 按钮，弹出添加课程界面，按照提示输入课程信息即可添加课程

<img src="https://raw.githubusercontent.com/wiki/BrandonZu/PPT_Process/11.jpg" width="200">  

若输入信息错误，则会弹出相应的错误提示

<img src="https://raw.githubusercontent.com/wiki/BrandonZu/PPT_Process/add_wrong_1.jpg" width="200"> 
<img src="https://raw.githubusercontent.com/wiki/BrandonZu/PPT_Process/add_wrong_2.jpg" width="200"> 
<img src="https://raw.githubusercontent.com/wiki/BrandonZu/PPT_Process/add_wrong_3.jpg" width="200"> 

添加课程成功后，课程表和笔记本均会更新

<img src="https://raw.githubusercontent.com/wiki/BrandonZu/PPT_Process/12.jpg" width="200"> 
<img src="https://raw.githubusercontent.com/wiki/BrandonZu/PPT_Process/13.jpg" width="200"> 

现在时间处于图形学课程，此时选中一张 **瀑布** 图片并保存时，会自动加入新建的 **图形学笔记本**

<img src="https://raw.githubusercontent.com/wiki/BrandonZu/PPT_Process/14.jpg" width="200"> 

* 修改课程   
**单击** 课程表中单元格，弹出修改页面如下，正确输入信息即可完成修改

<img src="https://raw.githubusercontent.com/wiki/BrandonZu/PPT_Process/15.jpg" width="200"> 
<img src="https://raw.githubusercontent.com/wiki/BrandonZu/PPT_Process/16.jpg" width="200"> 

* 删除课程   
**长按** 课程表中单元格超过0.5s，弹出删除确认界面

<img src="https://raw.githubusercontent.com/wiki/BrandonZu/PPT_Process/17.jpg" width="200"> 

点击确认，即可删除课程，同时对应的笔记本也会被删除

<img src="https://raw.githubusercontent.com/wiki/BrandonZu/PPT_Process/18.jpg" width="200"> 
