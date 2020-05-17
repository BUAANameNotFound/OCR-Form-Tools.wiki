# Azure
## Azure Functions
> 通过 Functions（一个**事件驱动型无服务器计算平台**，还可以解决复杂的业务流程问题）更加高效地进行开发。在本地构建和调试，而无需额外的设置，在云中大规模部署和操作，并使用触发器和绑定集成服务。
> ——[Azure Functions](https://azure.microsoft.com/zh-cn/services/functions/)

## Azure Storage
> Azure 存储平台是适用于新式数据存储方案的 Microsoft 云存储解决方案。 核心存储服务为数据对象、适用于 Azure 虚拟机（Vm）的磁盘存储、适用于云的文件系统服务、用于可靠消息传送的消息存储和 NoSQL 存储提供高度可缩放的对象存储。
> ——[Azure Storage](https://docs.microsoft.com/zh-cn/azure/storage/common/storage-introduction)

**注：想要使用Azure，必须有visa卡才可以注册成功！**

## python开发Http服务

Azure Functions提供了Http触发器，在接收到Http请求的时候函数就会被触发执行。

Azure Python开发的好处是不需要自己解析Request的Header、body等等，可以通过Azure Functions现成的接口来获取需要的数据。

目前Azure Functions的开发支持VS Code和VS Studio，笔者愿意使用轻量级的编辑器，所以选择了VS Code开发，不过VS Studio应该差不了太多的。

> 似乎还有一个CLI版本，但是因为笔者不熟悉，感兴趣的可以自行探索——[传送门](https://docs.microsoft.com/en-us/azure/azure-functions/functions-create-first-azure-function-azure-cli?tabs=bash%2Cbrowser&pivots=programming-language-python)

### 接下来用一个例子介绍：
> 喜欢英文可以直接阅读[参考文档](https://docs.microsoft.com/en-us/azure/azure-functions/functions-create-first-function-vs-code?pivots=programming-language-python)

#### 环境配置
- Azure account: 使用visa卡注册，可以获得一年的免费使用权（一定程度上的，你懂的）以及价值200$的为期一个月的**白嫖券**！
- Node.js: Windows下npm需要——[下载](https://nodejs.org/en/about/releases/)
- Python 3.8，Python 3.7，Python 3.6均可。但是笔者强烈建议使用Python 3.6，笔者在开发期间遇到了各种无法调试的Bug，原因大概是因为pylint以及python版本导致的谜之BUG，但是换成了3.6后暂时清爽。不过如果你使用较高版本没有问题，那么说明BUG已经被修复了，自然是最好的
- VS Code


## azure 


## 坑
### 没有更新最新的azure core之前，VS Code会在调试的时候卡死，经常调试一次卡一次，体验极差，而且
### Vs code 更新导致的插件不能用
目前的解决方案：


### 代码提醒
>~~pylint真是个弟弟，哦，或许是他和VS Code在一起的时候是个弟弟~~
虽然因为Python语言本身的属性原因导致很多错误不会提醒，但是pycharm的那种体验是不可比拟的，
因为Azure Functions独特的文件结构，在python中导入模块时是这样子的
e.g.

强迫症玩家请卸载pylint，虽然不建议就是了，因为忽略掉这些问题，pylint还是有一点点的作用的。~~也可能是笔者用不来吧。~~
### 本地调试的时候下载storage文件，第二次会因为套接字被使用而直接中断，只能够重新调试
而且，每次下载后关闭调试后，得等一会才可以继续调试，否则也会出现套接字重用。
笔者分析这一问题时因为本地调试的时候配置的环境只有一个套接字（但是总感觉不应该）然后导致第二次就错误，目前没找到解决办法

#### 吐槽
- Google上的文档和相关参考较少，而且因为时效性的问题也往往无法解决问题
- 微软官方的文档也是气人
- 最新版的 azure-storage-blob 在python中甚至很多函数没有注释，得点进去自己看怎么用参数，属实😢

总之~~笔者已经被折磨的能用就行，不求甚解了！~~

望后来人不要轻易尝试，如果不可避免要入坑，那么希望这篇博客有一些作用吧（只求微软不会再次更新版本！）🛌