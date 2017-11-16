## 自动化工具
1. 选择webpack或者rollup
2. 配置开发环境(配好devServer热加载)和生产环境，构建命令包含 npm run build 和 npm run dev，根据
   命令不同，构建的方式也不同，如生产环境包含代码压缩、切割、hash值等等

## 架构
1. 脚手架搭建，框架的选择（Vue, React, Angular）
2. 从框架的角度找出一个入口放自己的Javascript工具库(String, Array, DOM操作等等)
3. 同上，把Ajax工具依附到框架（自己写的或者第三方AJAX工具），做好不同状态码的处理，如403跳转到登录
   404跳转到404页面
4. css做好resize去除默认样式，通用的颜色、文本、按钮、输入框等等提取到公共的样式表, 如common.css
   以免在写业务逻辑的时候再写很多不必要的样式
5. 如果每个组件的根组件有className，其中的classname就已 className(root)-className(function)
   来命名，如果使用scoped, 那就不需要复杂的classname了，，但也注意不能与公共样式冲突
6. 写function的时候，通用的功能可以提出来到一个通用的库,如关于操作时间的可以提取到time.js，关于用户
   管理可以放置user.js中，需要使用其中某部分功能时import {func1, func2} form *.js

## 目录
1. 根目录下三个必须的文件夹：/dist、/src、/static，其它配置文件如package.json、.babelrc等文件也
   可以放在根目录下
2. 静态文件放置 /static目录，构建时候自动复制一份到dist文件夹
3. ajax,工具类等等可以放在/src/util，根据功能性质可以再分类建子文件夹
4. 通用组件可以放在/src/components文件夹
5. 页面组件可以放在/src/view文件夹中，根据业务类型进行分类
   