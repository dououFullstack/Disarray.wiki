#### 预备知识
1. Babel转码器
   
 ```
    //转码前
    input.map(item => item + 1);
    //转码后
    input.map(function (item) {
      return item + 1;
    });
 ```
1. 配置文件.babelrc
   
    Babel的配置文件是.babelrc，存放在项目的根目录下。使用Babel的第一步，就是配置这个文件。

    该文件用来设置转码规则和插件，基本格式如下。
 ```
    {
      "presets": [],
      "plugins": []
    }
 ```
   presets字段设定转码规则，官方提供以下的规则集，你可以根据需要安装。


#### 搭建开发环境