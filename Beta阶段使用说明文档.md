## Beta阶段 —— NameNotFound

### 实体识别模式

  - 用户需要首先建立项目，并且需要选择实体识别模式。项目名用来在后端建立路径和保存用户的资源
 
  - 选择上传按钮：
    <div align="left"><img src="https://raw.githubusercontent.com./wiki/BUAANameNotFound/OCR-FORM-Tools/images/ly_upload.jpg" alt="drawing" width=20></div>
    
    **用户需要上传至少5个同种类型的pdf文档**，之后等待训练过程结束即可！

  - 训练结束后，可以开始预测（处理表单），在预测页面上传需要处理的pdf，点击预测等待结果即可，之后下载结果的Excel文件，同时支持结果数据可视化查看

可以看到，这一模式对于用户来说，使用难度大大下降。预测结果的处理和可视化支持也使得用户可以更轻松获得自己的需要数据，观察数据的多维度特点！👍

### 批量处理
原项目在预测时只支持单一表单的预测，我们扩展了这一部分，新增了批量预测的功能，匹配结果Excel处理，用户可以轻松获得大量表单中自己需要的某些数据信息，数据可视化可以直观分析处理的数据：
 <div align="left"><img src="https://raw.githubusercontent.com./wiki/BUAANameNotFound/OCR-FORM-Tools/images/ly_keshihua.jpg" alt="drawing" width=600></div>