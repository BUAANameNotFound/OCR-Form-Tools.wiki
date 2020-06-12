# 后端接口API说明文档

> 遵循RESTful API规范

## API使用说明

> 注意替换账户名和对应的参数值

| 方法 | API                                               | 功能                  |
| ---- | ------------------------------------------------- | --------------------- |
| POST | https://< AccountName >.azurewebsites.net/api/UpLoadJson? | 上传标注的Json文件    |
| POST | https://< AccountName >.azurewebsites.net/api/UpLoadPdf?  | 上传PDF文件（多模式） |
| GET  | https://< AccountName >.azurewebsites.net/api/Generate?   | 生成PDF文档和Json文件 |
| GET  | https://< AccountName >.azurewebsites.net/api/DownLoad?   | 下载生成的文件        |
| GET  | https://< AccountName >.azurewebsites.net/api/DeletePro?  | 删除项目              |
| GET  | https://< AccountName >.azurewebsites.net/api/FileControll? | 识别Json中text字段 |
| GET  | https://< AccountName >.azurewebsites.net/api/ExcelVisual? | 下载预测结果的Excel |
| GET  | https://< AccountName >.azurewebsites.net/api/DownloadWorld? |  下载展示html   |

**注**：所有的方法都必须传递路径参数，否则会返回**400**的错误码

> e.g. : < AccountName >.azurewebsites.net/api/UpLoadJson?path=< project path >

------

- 上传PDF文件的PDF目前支持两种上传模式，由参数type确定，type=1代表是空白模板，type=2代表是训练文件

  > 1. < AccountName >.azurewebsites.net/api/UpLoadPdf?path=< project path>&type=1   上传的文件是训练用的
  >
  > 2. < AccountName >.azurewebsites.net/api/UpLoadPdf?path=< project path>&type=2   上传的文件是空白文档

- 生成的API可以指定生成的数量，由参数genNum指定，上限是49，默认是5

  > 1. < AccountName >.azurewebsites.net/api/Generate?path=< project path>&genNum=< number >  生成number个PDF文档和对应的Json文件
  > 2. < AccountName >.azurewebsites.net/api/Generate?path=< project path>  默认生成5个PDF文档和5个对应Json文件

## 后端文件结构
-container

---|type1

------|file1

------|file2

---|type2

------|file1

------|file2

---|type3

------|file1

------|file2

---|type4

------|file1

------|file2

---|*.fott

---|tmp.*