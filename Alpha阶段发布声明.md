# 这一版本的新功能
## 支持用户新建项目并上传空白表单，其中新建项目项只需要填写名字
<div align="left"><img src="https://img2020.cnblogs.com/blog/1975516/202004/1975516-20200429100118067-105298473.png" alt="drawing" width="800"/></div>

## 支持用户对空白表单进行编辑，标注所需要的标签。

<div align="left"><img src="https://img2020.cnblogs.com/blog/1975516/202004/1975516-20200427120853892-688219532.png" alt="drawing" width="800"/></div>

## 支持用户手动截出所需的信息位置、选择要生成的信息的格式
### 标签类别：
- NAME(名字)
- NUMBER(数字：电话号码)
- ADDRESS(地址)
- CURRENCY(现金)
- DATE(日期)
- STRING(字符串)
- EMAIL(邮件)
- SIGNATURE(签名)
### 标注方法：
- 按“Backspace”键进入标记模式。在此模式下鼠标点击两个点（对角线）会框出一个范围框。再次按“Backspace”键可以退出标记模式！
- 鼠标点击模板上的范围框，再点击tag栏中想要绑定的标签。当范围框的颜色和对应标签的颜色一致时绑定成功。
> 使用“Delete”键可以删除绑定的关系。
- 点击标签的下拉栏，第一个属性选择generate（默认为string）。
- 第二个属性选择需要的类别属性。

<div align="left"><img src="https://img2020.cnblogs.com/blog/1975516/202004/1975516-20200427121019649-1218463098.png" alt="drawing" width="800"/></div>

<div align="left"><img src="https://img2020.cnblogs.com/blog/1975516/202004/1975516-20200427183933463-930301373.png" alt="drawing" width="800"/></div>


## 支持用户选择想要生成的PDF文件的数量
<div align="left"><img src="https://img2020.cnblogs.com/blog/1975516/202004/1975516-20200427184254855-980090115.png" alt="drawing" width="800"/></div>

## 支持对生成好的PDF文件、JSON文件进行下载
<div align="left"><img src="https://img2020.cnblogs.com/blog/1975516/202004/1975516-20200427184309557-770642897.png" alt="drawing" width="800"/></div>

<div align="left"><img src="https://img2020.cnblogs.com/blog/1975516/202004/1975516-20200427184407566-824370080.png" alt="drawing" width="800"/></div>


# 对运行环境的要求

无运行环境要求，但至少要有个浏览器

# 安装方法

可以直接访问网页 

入口1：

[https://wheremeow.com/](https://wheremeow.com/)

入口2：

[https://namenotfound.wheremeow.com/](https://namenotfound.wheremeow.com/)

<br>
也可以从github上下载本项目，在本地部署使用npm编译运行前端工具 
<br>
# 使用方法

[视频教程](https://www.bilibili.com/video/bv1Lz411z7D6)
[步骤教程](https://github.com/BUAANameNotFound/OCR-Form-Tools)
[英文版步骤教程](https://www.cnblogs.com/Name-NotFound/p/12799339.html)
[中文版步骤教程](https://www.cnblogs.com/Name-NotFound/p/12818495.html)

# 描述系统已知的问题和限制

* 只支持对固定布局表单的处理，暂时无法处理变长表单
* 截取出的空白部分无法删除，切换页面后无法保留
* 对用户的某些权限问题没有加以限制
* 生成界面的生成按钮必须等待生成结束后才可以开始新的生成，否则会导致数据混乱
* 删除项目后源文件夹内容仍存在导致新建同名项目初始时有文件

# 说明软件的发布方式以及发布地址
[github](https://github.com/BUAANameNotFound/OCR-Form-Tools)上发布，同时在同学之间进行宣传。