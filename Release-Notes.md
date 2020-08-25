# 1.2.0
2020-08-25
* Xross Unit编辑器支持并发分支的编辑
* Xross Decision Tree编辑器支持自定义XDecisionTreeParser和PathEvaluator

# 1.1.8
2017-08-18
* 修正Xross Unit编辑器在拖动图形窗口时连线会穿过编辑单元的显示问题。
* Xross Unit 0.9.3发布。包含一个MapContext的Context接口实现。方便用户快速开始新项目。

原来存在的图形显示问题如下：
![display issue](https://github.com/hejiehui/xross-tools-installer/blob/master/doc/display_issue.PNG)

# 1.1.7
2017-08-16
* 目前支持对单个的machine图形设置大小。设置方式为选择machine的节点后修改对应的height和width属性。
* 支持高度优先和宽度优先的状态转移路径的显式风格设置。加上缺省的直连方式，一共提供3种状态节点间的连接方式。方便图形更优化的布局。避免两个节点间存在多个变迁时互相重叠的问题。

# 1.1.4
2017-07-03

* 支持所有xross编辑器对包含汉字的模型文件读写
* xross unit编辑器支持任意单元引用外部模块包含的单元
* 修复创建xross state machine时报错
* 扩大缺省的xross state machine的编辑窗口

# 1.1.1
2017-06-21

* 编辑区缩放功能
* 截屏功能，把图形保存为文件
* 属性自动识别功能。系统可以自动识别组件里定义的以PROP_KEY为开头的静态String常量作为可编辑的属性
* 鸟瞰图。方便在图形很大的时候，迅速定位需要显示的区域

![sample](https://github.com/hejiehui/xross-tools-installer/blob/master/doc/v1.1.1.png)