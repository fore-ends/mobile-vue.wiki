## 一、准备
* 为了适应潮流，响应前端技术发展趋势，这里不选择jQuery。不是jQuery不好，只是jQuery更类似一个工具库，需要用的话可以在引入，不冲突。
### 框架技术选择
目前最流行的三大web前端框架 **React**，**Angular**，**Vue**
* React（Facebook）MVC，
高效、灵活、React-native应用较广，单向响应的数据流模式，掌握不足的话容易入坑。
* Angular(Google) MVVM
Google出品，功能强大，但ag2及以上版本改动较大，学习成本比较大。
* Vue MVVM
轻巧、高性能、可组件化，同时拥有非常容易上手的API，学习成本较低。
***
这三大框架都可以满足前端的开发工作，并且各有各自的特点，在这里我推荐使用vue，有以下几个理由：
* 1.双向绑定，组件式开发，提升开发效率；
* 2.上手开发比较容易，有大量的开源项目借鉴，利于公司项目的平稳发展；
* 3.灵活轻便，对于中小团队开发是最佳选择；
* 4.vue是目前发展最快的一个前端框架，有很好的应用前景。
* 5.学习成本低，适应开发人员变动；利于项目的长期发展、迭代、维护。
### 项目方案选择
* 多页面（MultiPage Application，**MPA**）
多页面跳转刷新所有资源，每个公共资源(js、css等)需选择性重新加载。页面切换加载缓慢，流畅度不够。适合做**活动页、推广页、分享页等落地页**。
* 单页面（SinglePage Web Application，**SPA**）
只有一张Web页面的应用，是一种从Web服务器加载的富客户端，单页面跳转仅刷新局部资源 ，公共资源(js、css等)仅需加载一次。页面片段间的切换快，用户体验良好，适合手机端 **web app、后台管理系统、以及完整的一个系统网站**开发。
* 根据项目具体进行选择
## 二、具体实现（以单页面为例）
### 1、项目框架组合：[Webpack](https://www.webpackjs.com) + [Vue](https://cn.vuejs.org) + [Vuex](https://vuex.vuejs.org/zh/) + [mint-Ui](http://mint-ui.github.io/#!/zh-cn)
* Webpack 基本配置
```javascript
const config = {
    entry: {
        'ventor': ['vue', 'vue-router', 'vuex'],
        'tools': ['promise-polyfill'],
        'main': './src/main.js'
    },
    output: {
        path: path.resolve('./dist'),
        filename: '[name].js',
        chunkFilename: '[id].chunk.js',
        publicPath: '/dist/'
    },
    resolve: {
        extensions: ['.js', '.vue', '.json'],
        alias: {
            '@': resolve('src'),
            'vue$': 'vue/dist/vue.common.js'
        }
    },
    module: {
        rules: [
            {
                test: /\.(js|vue)$/,
                loader: 'eslint-loader',
                enforce: 'pre',
                exclude: [/node_modules/],
                options: {
                    formatter: require('eslint-friendly-formatter')
                }
            },
            {
                test: /\.vue$/,
                loader: 'vue-loader'
            },
            {
                test: /\.js$/,
                loader: 'babel-loader'
            }
        ]
    },
    plugins: [
        new CleanWebpackPlugin(['./dist', './html']),
        new CommonsChunkPlugin({
            names: ['ventor', 'tools'],
            minChunks: Infinity
        }),
        new HtmlWebpackPlugin({
            title: '标题',
            favicon: './src/images/logo.png',
            chunks: ['ventor', 'tools', 'main'],
            inject: 'body',
            filename: path.resolve(__dirname, 'html/index.html'),
            template: './index.ejs',
            minify: {
                removeComments: true,    
                collapseWhitespace: true    
            }
        }),
        new FriendlyErrorsPlugin()
    ]

}   
```
### 2、目录结构
* 如src/ 下所示
* containers 为展示组件，每个页面对应该目录下的一个vue文件
* components 为公用组件，如Toast，Alert等
* 采用less编译样式
* tools 下为自己封装工具文件类
* images 下使用图片，webpack配置会一起打包编译
* router 控制单页面路由

## 三、代码规范
* 简单的规范，详细可以参考 [腾讯alloyteam团队前端代码规范](http://alloyteam.github.io/CodeGuide/)
### 1、命名规则
* js，less文件用小写字母命名，单词之间以 - 分割，image文件实际上也应该如此
* Vue 文件首字母大写，多个单词组成时，所有首字母大写，比如 Toast，BirthdayList
* 函数，变量名使用驼峰命名规则 ,比如user ,getUser
* 样式的class 用小写字母命名，单词之间以 - 分割，比如.login ,.login-tab
### 2、样式书写规则
* 每个less文件由独立，唯一的class包裹，通常为该less的文件名，比如login.less如下
```less
.login {
    width: 100%;
    height: 100%;
    .other{
    ...
    }
}
```
这样可避免样式冲突，每个container组件对应一个less文件

* 使用变量，常用的字体颜色以及背景颜色变量存放于less/variables.less文件里，使用时只需引入该文件

* 使用rem，设计稿基于iphone6 ，less/rem.less以针对不同机型做了适配，
使用时将设计师标注的px数值除以20变算为rem数值，rem数值精确到0.05.
* 使用padding或者margin来控制边距，通常为0.8rem
* 这样可以使.index占满宽度，并且边上由一定空隙,比如
```less
.index {
    position:relative;
    padding:0.5rem 0.8rem;
}
```
### 3、服务端通信
* 使用axios，api封装于tools/api.js 内，便于使用与配置
### 3、使用es6
* 使用es6语法
* 为保证兼容性，不可以使用es6新增的原型方法 ，比如 Array.prototype.filter ,String.prototype.startWith等
 因为要使用这些方法，必须引入 babel-polyfill ,然后这个文件巨大。
*  如有需要可使用lodash/core里等方法,链接[lodash/core](https://github.com/lodash/lodash/wiki/build-differences)
## 四、下面是项目参考地址：
* [单页面](https://github.com/delehei6309/birthday-vue)
* [多页面](https://github.com/delehei6309/landing-page)