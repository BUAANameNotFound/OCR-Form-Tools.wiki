# 后端接口API说明文档

> 遵循RESTful API规范

## API使用说明

| 方法 | API                                       | 功能                  |
| ---- | ----------------------------------------- | --------------------- |
| POST | lyniupi.azurewebsites.net/api/UpLoadJson? | 上传标注的Json文件    |
| POST | lyniupi.azurewebsites.net/api/UpLoadPdf?  | 上传PDF文件（多模式） |
| GET  | lyniupi.azurewebsites.net/api/Generate?   | 生成PDF文档和Json文件 |
| GET  | lyniupi.azurewebsites.net/api/DownLoad?   | 下载生成的文件        |
| GET  | lyniupi.azurewebsites.net/api/DeletePro?  | 删除项目              |

**注**：所有的方法都必须传递路径参数，否则会返回**400**的错误码

> e.g. : lyniupi.azurewebsites.net/api/UpLoadJson?path=< project path >

------

- 上传PDF文件的PDF目前支持两种上传模式，由参数type确定，type=1代表是空白模板，type=2代表是训练文件

  > e.g. : lyniupi.azurewebsites.net/api/UpLoadPdf?path=ly&type=2