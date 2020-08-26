# 1 Vue入门

## 1.1 重点

- Vue及Vue的特点和优势
- Vue的下载及如何引入并应用
- Vue基本指令的使用方法和使用场景

## 1.2 Vue简介

### 1.2.1 什么是Vue.js

​		vue.js是一套响应式系统，前端开发库。其他前端开发库也有很多，比如jQuery、ExtJS、Angular等，在现在的市场上，Vue是非常流行的JavaScript技术开发框架之一。Vue的作者是尤雨溪（Evan You），尤雨溪是一位美籍华人，在上海复旦大学附中读完高中后，在美国完成大学学业。2014年2月，尤雨溪开源了一个前端开发库Vue.js，它是构建Web界面的JavaScript库，也是一个通过简洁的API提供高效数据绑定和灵活组件的系统。2016年9月3日，在南京的JSConf上，尤雨溪正式宣布以技术顾问的身份加盟阿里巴巴Weex团队，来做Vue和Weex和JavaScript runtime整合，目标是让大家能用Vue的语法跨三端。目前，他全职投入Vue.js的开发与维护，立志将Vue.js打造成与Angular、React平起平坐的世界顶级框架。

​		Vue (读音 /vjuː/，类似于 view) 是一套用于构建用户界面的渐进式框架。与其它大型框架不同的是，Vue 被设计为可以自底向上逐层应用。Vue 的核心库只关注视图层，不仅易于上手，还便于与第三方库或既有项目整合。另一方面，当与现代化的工具链以及各种支持类库结合使用时，Vue 也完全能够为复杂的单页应用提供驱动。

​		在Vue.js中，数据模型层（Model）只是普通的JavaScript对象，修改它就会更新相应的HTML片段也就是视图层（View），这样会让状态管理变得非常简单且直观，可以实现数据的双向绑定，所以Vue.js是响应式系统。

### 1.2.2 为什么要使用Vue

​		我们都知道完整的网页是由DOM元素组成的视图结构，再加上CSS样式修饰，结合JavaScript实现与用户进行交互。我们把最基本的视图结构称为视图层，这部分就是Vue核心库关注的部分，为什么关注它呢？因为一些页面元素非常多，结构庞大的页面如果使用传统开发方式，数据和视图会全部混合在HTML结构中，处理起来非常不容易，并且结构之间还存在依赖或者依存关系，代码上就会出现更多的问题。

​		用过jQuery的开发人员都有这样的体会，在页面元素不多的时候，有时需要一层层地不断向上寻找父辈元素，随着项目规模的不断扩大，页面结构和代码会变得越来越臃肿，而jQuery选择器及DOM操作本身也存在性能缺失问题，原本轻巧简洁的jQuery代码，也变得无从下手增加维护的成本。

​		但是Vue.js解决了这些问题，这些问题都将在Vue中消失。

### 1.2.3 Vue的特点及优势

​		Vue.js是一个优秀的前端界面开发JavaScript库，它之所以非常火，与其他框架相比，Vue最为轻量化，而且已经形成了完整的一套生态系统，可以快速迭代更新，作为前端人员的首选入门框架，Vue有很多特点和优势，主要有以下几个：

 				（1）轻量级的框架

 				（2）双向数据绑定

 				（3）指令

 				（4）组件化

 				（5）客户端路由

 				（6）状态管理

注意：Vue必须在ES5版本以上的环境上使用，一些不支持ES5的旧浏览器中无法运行Vue。

## 1.3 下载和引用

我们来学习Vue.js的使用，首先我们需要下载Vue.js

### 1.3.1 下载

Vue.js有两个版本，一个是开发版本，一个是生产版本，它们的下载地址分别是：

- 开发版：https://cn.vuejs.org/js/vue.js
- 生产版：https://cn.vuejs.org/js/vue.min.js

开发版本包含完整的警告和调试模式，生产版本删除了警告。在开发环境下，最好使用开发版本，不要使用压缩版本，不然你就失去了所有常见错误相关的警告。

### 1.3.2  引用

1，下载了Vue.js，使用<script>标签引入

```
<script src="文件路径/vue.js"></script>
```

2，使用cdn来引入Vue.js

```
<script src="https://cdn.jsdelivr.net/npm/vue@2.6.0"></script>
```

## 1.4 设计模式

​		设计模式是软件开发人员在软件开发过程中面临的一般问题的解决方案，这些解决方案是众多软件开发人员经过相当长的一段时间的试验和错误总结出来的。在Web开发中常见的设计模式有MVC和MVVM，我们来详细的了解一下这两个设计模式。

### 1.4.1 MVC模式

​		客户端的模型-视图-控制器（Model-View-Controller，MVC）模式提供的架构蓝图，已经被众多的现代Web应用开发框架采用，主要用于将应用程序的分层开发。

- Model：通常模型对象负责在数据库中存取数据。
- View：显示数据部分。通常视图是依据模型数据创建的。
- Controller：是应用程序中处理用户交互的部分。通常控制器负责从视图读取数据，控制用户输入，并向模型发送数据。

![](./imgs/01/img01.png)

### 1.4.2 MVVM模式

​		MVVM 是Model-View-ViewModel 的缩写，它是一种基于前端开发的架构模式，其核心是提供对View 和 ViewModel 的双向数据绑定，这使得ViewModel 的状态改变可以自动传递给 View，即所谓的数据双向绑定。在MVVM架构下，View和 Model之间并没有直接的联系，而是通过ViewModel进行交互，Model和ViewModel之间的交互是双向的，因此View 数据的变化会同步到Model中，而Model数据的变化也会立即反应到View 上。

![](./imgs/01/img02.png)

​		Vue.js 是一个提供了 MVVM 风格的双向数据绑定的 Javascript 库，专注于View 层。它的核心是 MVVM 中的VM，也就是ViewModel。 ViewModel负责连接 View和Model，保证视图和数据的一致性，这种轻量级的架构让前端开发更加高效、便捷。

## 1.5 实例化

### 1.5.1 Vue对象

​		每个 Vue 应用的核心是 Vue 根实例，通过构造函数 Vue()创建一个 Vue 实例，初始化所有的初始化数据，并绑定数据和事件，使应用程序具备交互性。 Vue 实例需要通过new关键词来进行实例化：

```
new Vue({ //（选项） }) 
```

​		Vue 构造函数要求实例化时需要传入一个选项对象，选项对象包括挂载元素el、数 据data、方法methods、模板template、生命周期钩子函数等选项。我们要向 Vue 构造函数提供构造应用程序所需要的全部选项。

​		选项 el 是用来指定一个 DOM 元素，在该元素上挂载应用程序。 

```
    <!-- app 是挂载点 -->
    <div id="app"></div>
    <script>
        //实例化Vue对象,需要传递一个选项对象        
        new Vue({
            //el:element需要获取的元素,一定是html中的根容器元素             
            el: "#app"
        })
    </script>
```

### 1.5.2 Vue数据的定义 

​		在 Vue 挂载点内，要展示内容或改变内容时，需要先在 Vue 构造函数中通过 data 选项 来定义数据。

​		展示数据时使用 mustache 语法（文本插值），也就是{{ 变量名 }}来进行数据的展示。

​		在 mustache 语法中除了可以输出预先定义好的变量内容之外，还可以使用单行 JavaScript 语法，比如进行简单的数学运算、逻辑判断、三目运算等。

```
    <div id="app">
        <h1>{{msg}}</h1>
    </div>
    <script>
        new Vue({
            el: "#app",
            data: function () {
                return {
                    msg: "vue学习"
                }
            }
        })
    </script>
```

### 1.5.3 Vue 中的函数 

​		在 Vue.js 中，可以自定义函数，调用上下文中的函数，还可以操作对象中定义好的初 始数据，自定义函数也叫做方法，要定义在 Vue 选项 methods 里。

 

```
    <div id="app">
        <h1>{{say()}}</h1>
    </div>
    <script>
        new Vue({
            el: "#app",
            methods: {
                say: function () {
                    return "欢迎光临！"
                }
            }
        })
    </script>
```

## 1.6 基本指令 

​		指令（Directives）是 带有 v-前缀的特殊属性，指令属性的预期值是单一 JavaScript 表达式（除了 v-for）。指令的 职责是当其表达式的值改变时相应地将某些行为应用到 DOM 上。 

​		常用的指令包括 v-text 更新元素的 textContent，v-html 更新元素的 innerHTML，v-bind 绑定元素属性，v-on 绑定事件，v-model 在表单上创建双向数据绑定，v-for 多次渲染元素或 模板块等。 

### 1.6.1 v-text 

​		在 Vue 中输出预定义变量或者指定内容时，除了使用 mustache 语法，还可以使用 v-text 指令来实现。使用 mustache 语法来输出内容时，当页面频繁刷新或者网速加载很慢的时候， 页面会先出现“{{ 变量名}}”，再一闪而过出现真实的数据，v-text 解决插值表达式闪烁问 题，因为它是属性不是插值表达式。 

```
    <div id="app">
        <h1 v-text="msg"></h1>
    </div>
    <script>      
        new Vue({             
            el: "#app",
            data: function () {
                return {
                    msg: "vue学习"
                }
            }
        })
    </script>
```

### 1.6.2 v-html

​		在页面中展示的内容包含 HTML 标签时，用文本插值语法或者 v-text 指令都会在 页面原样输出内容，不会解析成正常的 HTML 语法，可以使用 v-html 指令来对 HTML 标签进 行解析。 

```
    <div id="app">
        <h1 v-html="str"></h1>
    </div>
    <script>       
        new Vue({            
            el: "#app",
            data: function () {
                return {
                    str: "<input type='button' value='登录按钮'/>"
                }
            }
        })
    </script>
```

注意：在网站上动态渲染任意 HTML 是非常危险的，因为容易导致 XSS 攻击，只在可信内 容上使用 v-html，永不用在用户提交的内容上使用。 

### 1.6.3 条件语句

#### 1.6.3.1 v-if

​		v-if 指令可以根据表达式的值在 DOM 中生成或移除一个元素。如果 v-if 的表达式赋值为 false，那么对应的元素就会从 DOM 中移除，否则对应元素将会被插入到 DOM 中。 

```
    <div id="app">
        <h1 v-if="show">努力学习</h1>
    </div>
    <script>      
        new Vue({            
            el: "#app",
            data: function () {
                return {
                    show: true
                }
            }
        })
    </script>
```

#### 1.6.3.2 v-else

​		v-else 指令一般与 v-if 搭配使用，当 v-if 指令中的表达式值为 false 时，则会输出 v-else 对应 的标签内容。 

```
    <div id="app">
        <h1 v-if="show">努力学习</h1>
        <h2 v-else>加油！</h2>
    </div>
    <script>
        new Vue({
            el: "#app",
            data: function () {
                return {
                    show: false
                }
            }
        })
    </script>
```

#### 1.6.3.3 v-else-if

​		如果需要有多重判断条件，那么可以使用 v-else-if。

```
    <div id="app">
        <h1 v-if="number<=1">数字是==1</h1>
        <h1 v-else-if="number==2">数字是2</h1>
        <h1 v-else>数字大于2</h1>
    </div>
    <script>
        new Vue({
            el: "#app",
            data: function () {
                return {
                    number: 2
                }
            }
        })
    </script>
```

### 1.6.4 v-show 

​		v-show 的用法与 v-if 基本一致，只不过 v-show 是改变元素的 CSS 属性 display。 

​		当 v-show 表达式的值为 false 时，元素会隐藏，查看元素加载 内联样式 display:none。

```
    <div id="app">
        <p v-show="show">学以致用，活学活用</p>
        <button @click="show=!show">点击显示/隐藏</button>
    </div>
    <script>
        new Vue({
            el: "#app",
            data: function () {
                return {
                    show: false
                }
            }
        })
    </script>
```

v-show 与 v-if 的区别： 

- v-if是动态地向DOM树内添加或者删除DOM元素， v-show是通过设置DOM元素的display 样式属性控制元素的显示或隐藏； 
- v-if 是真实的条件渲染，因为它会确保条件块在切换中适当地销毁与重建条件块内的事件 监听器和子组件，v-show 只是简单的基于 css 切换； 
- v-if 是惰性的，如果在初始渲染时条件为假，则什么也不做，在条件第一次变为真时才开 始局部编译（编译会被缓存起来）。v-show 是在任何条件下（首次条件是否为真）都被编 译，然后被缓存，而且 DOM 元素被保留； 
- v-show 简单得多，只是简单地基于 CSS 切换
- v-if 有更高的切换消耗，而 v-show 有更高的初始渲染消耗。因此，如果需要 频繁切换，则使用 v-show 较好，如果在运行时条件不大可能改变，则使用 v-if 较好。 

### 1.6.5 v-for 

​		v-for 指令可以根据一组数据的内容进行遍历渲染。

#### 1.6.5.1 遍历数组 

```
    <div id="app">
        <ul>
            <li v-for='item in arr'>{{ item }}</li>
        </ul>
    </div>
    <script>
        new Vue({
            el: "#app",
            data: {
                arr: ['香蕉', '西瓜', '菠萝', '奇异果'],
            }
        })
    </script>
```

​		v-for 有对父作用域属性的完全访问权限，支持可选的第二个参数为当前项的索引，修改为 (item,index) in arr 可以访问索引。 

```
<li v-for='(item,index) in arr'>{{ index }}-----{{ item }}</li> 
```

​		可以用 of 代替 in 作为分隔符。

```
<li v-for='(item,index) of arr'>{{ index }}-----{{ item }}</li> 
```

#### 1.6.5.2 遍历对象

1，遍历对象

```
<ul> 
	<li v-for='value in object'>{{ value }}</li>
</ul> 
```

2，第二个参数为键名 

```
<ul>     
	<li v-for='(value,key) in object'>{{ key }}----{{ value }}</li>
</ul> 
```

3，第三个参数作为索引 

```
<ul>
	<li v-for='(value,key,index) in object'>{{ index }}----{{ key }}----{{ value }}</li> </ul> 
```

代码案例：

```
 	<div id="app">
        <ul>
            <li v-for="(value,key,index) in objs">
                {{ key }}<p>备注说明：{{ index }}:{{ value }}</p>
            </li>
        </ul>
    </div>
    <script>
        new Vue({
            el: "#app",
            data: {
                objs: {
                    '蔬菜': '蔬菜是好东西',
                    '水果': '水果是好东西',
                    '牛奶': '牛奶也是好东西'
                }
            }
        })
    </script>
```

#### 1.6.5.3 v-if与v-for

​		当 v-if 与 v-for 一起使用时，v-for 具有比 v-if 更高的优先级。这意味着 v-if 将分别重复运行于每个 v-for 循环中。当你想为仅有的一些项渲染数据节点时，这种优先级的机制 会十分有用。 

```
    <div id="app">
        <div v-for="i in numarr">
            <span v-for="j in numarr" v-if="i>=j">
                {{ i }} * {{ j }} ={{ i * j }}&nbsp;&nbsp;</span>
        </div>
    </div>
    <script>
        new Vue({
            el: "#app",
            data: {
                numarr: [1, 2, 3, 4, 5, 6, 7, 8]
            }
        })
    </script>
```

### 1.6.6 v-model

​		v-model 指令在表单控件元素上创建双向数据绑定，根据控件类型能够自动选取正确的 方法更新数据。

```
    <div id="app">
        <input type="text" v-model="msg">
        <p>文本框内容：{{ msg }}</p>
    </div>
    <script>
        new Vue({
            el: "#app",
            data: {
                msg: "提示信息"
            }
        })
    </script>
```

### 1.6.7  v-on

​		事件绑定(event binding)将元素绑定到任何标准 DOM 事件：单击事件、鼠标事件、键盘事件等。事件绑定使用 v-on 指令将 JavaScript 片段或者函数绑定到 DOM 元素。  

​	1，函数名称：将事件与实例中定义的函数绑定在一起，例如：v-on:click="clickHandler()"

​	2，内联 JavaScript： 例如：v-on:click="num+=1"

v-on 指令可以使用@符号替换，例如@click

案例：

```
<div id="app">
        {{ num }}
        </br>
        <button @click="num+=1">点击计数</button>
        </br>
        <button @click="say('小王')">{{msg}}</button>
    </div>
    <script>
        new Vue({
            el: "#app",
            data: {
                num: 2,
                msg: "你好"
            },
            methods: {
                say: function (name) {
                    this.msg = name + this.msg;
                }
            }
        })
    </script>
```

### 1.6.8 v-bind 

​		v-bind 指令用于给 html 标签设置属性。

#### 1.6.8.1 绑定属性 

```
<a v-bind:href="url">...</a> 
```

href 是参数，告知 v-bind 指令将该元素的 href 特性与表达式 url 的值进行绑定。可以简写成:属性。 

```
    <div id="app">
        <span v-bind:title="message">鼠标悬停几秒出现提示信息！</span>
        <a v-bind:href="url">努力学习</a>
    </div>
    <script>
        new Vue({
            el: "#app",
            data: {
                message: '页面加载于：' + new Date().toLocaleTimeString(),
                url: 'http://www.baidu.com'
            }
        })
    </script>
```

#### 1.6.8.2 动态绑定class 

如果需要对class属性进行动态设置时，就需要使用动态绑定了。

样式：

```
<style>
        div {
            width: 100px;
            height: 100px;
        }

        .red {
            background: red;
        }

        .orange {
            background: orange;
        }

        .yellow {
            background: yellow;
        }

        .pink {
            background: pink;
        }

        .blue {
            background: blue;
        }

        .select {
            background: #ccc
        }
    </style>
```

代码：

```
        <!--动态绑定方式第一种直接写一个变量赋值-->
        <h1 :class="classN"></h1>
        <!--动态绑定方式第二种为 class 添加一个动态对象用 true 或者 false 去控制 -->
        <h1 :class='classJson'></h1>
        <!--动态绑定方式第三种为 class 添加一个[] 用三元运算符去控制要显示的样式 -->
        <h1 :class='[1!=1?"pink":"orange"]'></h1> <!-- 原本存在样式 动态为它在后面拼接一个样式 记得在原有类名之后添加空格 -->
        <h1 :class='"red "+className'></h1>
        <ul>
            <li v-for="(i,index) in arr" :class='[index%2==0 ?"red":"orange"]'>{{i}}</li>
        </ul> <!-- 动态样式还可以进行判断，如果表达式的值为 true 表示使用指定的类名 -->
        <ol>
            <li v-for="(i,index) in arr" :class='{"select":index==num}'>{{i}}</li>
        </ol>
    </div>
    <script>
        new Vue({
            el: "#app",
            data: {
                classN: 'pink',
                classJson: {
                    "red": true,
                    "pink": true,
                    "blue": true
                },
                className: 'pink',
                arr: ['aa',
                    'bb', 'cc', 'dd'
                ],
                num: 0
            }
        })
    </script>
```

#### 1.6.8.3 动态绑定style

​		变量里面赋予样式， 如果有“-”就需要驼峰命名法，比如 font-size 改写成 fontSize 

​            这个时候如果有“-”那么就需要变成驼峰命名法         

​            比如 font-size 改写成 fontSize 

```
    <div id="app">
        <div :style="{background: color}">云想衣裳花想容</div>
        <!-- 还有一种用法是在 style 内容里面给属性值赋一个变量 -->
        <div :style="styleObj">春风拂槛露华浓</div>
        <!-- 数组方式绑定 style -->
        <div :style="[styleA,styleB]">锄禾日当午午</div>
    </div>
    <script>
        new Vue({
            el: "#app",
            data: {
                color: 'red',
                styleObj: {
                    color: "pink",
                    fontSize: "50px"
                },
                styleA: {
                    border: "5px solid green",
                    fontSize: "30px"
                },
                styleB: {
                    transform: 'rotate(20deg)',
                    color: 'red',
                    marginTop: '150px'
                }
            }
        })
    </script>
```

## 1.7 面试题

- 为什么要选 vue？与其它框架对比的优势和劣势？
- mvvm 框架是什么？它和其它框架（jquery）的区别是什么？哪些场景适合？
- vue 等单页面应用及其优缺点
- 说出至少 4 种 vue 当中的指令和它的用法？
- v-if 和 v-show 区

# 2 表单数据绑定、修饰符和生命周期 

## 2.1 重点

- 常见表单元素数据的双向绑定
- 事件修饰符和表单修饰符的使用
- vue 生命周期和相关钩子函数的作用 

## 2.2 表单数据绑定 

### 2.2.1 文本

​		表单中的文本包括文本框和文本域，都可以通过 v-model 进行数据的双向绑定。

```
    <div id="app">
        <h3>文本框和文本域</h3> <input type="text" v-model="msg">
        <p>{{ msg }}</p>
        <textarea v-model="content" cols="20" rows="4"></textarea>
        <span>文本域内容：{{ content }}</span>
    </div>
    <script>
        new Vue({
            el: "#app",
            data: function () {
                return {
                    msg: '',
                    content: ''
                }
            }
        })
    </script>
```

### 2.2.2 复选框 

​		复选框单个勾选，当选中复选框时 check 的值为 true，取消选中时 check 的值为 false。 复选框多个勾选时，被勾选的选项会自动绑定到指定变量名对应的值上。

```
<div id="app">
        <h3>复选框</h3>
        <input type="checkbox" v-model="check">
        <label>{{ check }}</label>
        <br>
        <span>爱好：</span>
        <input type="checkbox" v-model="hobby" value="唱歌">
        唱歌
        <input type="checkbox" v-model="hobby" value="跳舞">
        跳舞
        <h3>您选择的兴趣爱好是：{{ hobby }}</h3>
    </div>
    <script>
        new Vue({
            el: "#app",
            data: function () {
                return {
                    check: '',
                    hobby: []
                }
            }
        })
    </script>
```

### 2.2.3 单选框 

```
    <div id="app">
        <h3>单选框</h3>
        <span>性别：</span>
        </br>
        <input type="radio" value="男" v-model="sex">男
        <input type="radio" value="女" v-model="sex">女
        <span>您选择的性别是：{{ sex }}</span>
    </div>
    <script>
        new Vue({
            el: "#app",
            data: function () {
                return {
                    sex: ''
                }
            }
        })
    </script>
```

### 2.2.4 选择列表

​		通过 v-model 可以非常轻松的给选择列表 select 绑定。

#### 2.2.4.1 单选

```
    <div id="app">
        <h3>选择列表</h3>
        <div> <span>职业：</span> <select v-model="job">
                <option value="" disabled>--请选择--</option>
                <option value="WEB">WEB工程师</option>
                <option value="PHP">PHP工程师</option>
                <option value="JAVA">JAVA工程师</option>
                <option value="Python">Python工程师</option>
            </select>
            <h3>您的职业是：{{ job }}</h3>
        </div>
    </div>
    <script>
        new Vue({
            el: "#app",
            data: function () {
                return {
                    job: "",
                }
            }
        })
    </script>
```

#### 2.2.4.2 多选 

​		选择列表实现多选，只需要给 select 添加 mutiple 属性即可。 

```
<div id="app">
        <span>喜欢的歌曲：</span>
        <select multiple v-model="songs">
            <option value="" disabled>请选择</option>
            <option v-for="item in options" :value="item.value">{{item.text}}</option>
        </select>
        <h3>您的选择是：{{ songs }}</h3>
    </div>
    <script>
        new Vue({
            el: "#app",
            data: function () {
                return {
                    options: [{
                        text: "沙漠骆驼",
                        value: "A"
                    }, {
                        text: "可不可以",
                        value: "B"
                    }],
                    songs: []
                }
            }
        })
    </script>
```

## 2.3 修饰符

### 2.3.1 事件修饰符

​		修饰符主 要有.prevent、.stop、.capture、.self、.once 和键盘事件修饰符。

#### 2.3.1.1 prevent

​		prevent 修饰符等同于 JavaScript 中的 event.preventDefault()，防止执行预设的行为。

```
<style>
        .red {
            width: 100px;
            height: 100px;
            background: red;
            margin-top: 10px;
        }
    </style>

<body>
    <div id="app">
        <!-- 阻止默认事件 -->
        <div class="red" @contextmenu="getClick($event)"></div>
        <div class="red" @contextmenu.prevent="getInfo()"></div>
    </div>
    <script>
        new Vue({
            el: "#app",
            methods: {
                getClick(e) {
                    e.preventDefault();
                    console.log('我是右键')
                },
                getInfo() {
                    console.log('我是 Vue 的修饰符')
                }
            },


        })
    </script>
```

#### 2.3.1.2 stop

​		stop 修饰符等同于 JavaScript 中的 event.stopPropagation()，防止事件冒泡。 

​		冒泡事件：嵌套两三层父子关系，然后所有都有点击事件，点击子节点，就会触发从内 至外  子节点-》父节点的点击事件。

```
<div id="app">
        <!-- 阻止事件冒泡 -->
        <div class="box" @click="getBox()">
            我是大盒子
            <p class="red" @click.stop="getLitle()">我是小盒子</p>
        </div>
    </div>
    <script>
        new Vue({
            el: "#app",
            methods: {
                getBox() {
                    console.log("我是大盒子")
                },
                getLitle() {
                    console.log("我是小盒子")
                },
            },
        })
    </script>
```

#### 2.3.1.3 capture

​		capture 修饰符即是给元素添加一个监听器，当元素发生冒泡时，先触发带有该修饰符 的元素。若有多个该修饰符，则由外而内触发。就是谁有该事件修饰符，就先触发谁。 

```
<div id="app">
        <!-- 阻止事件冒泡 -->
        <div class="box" @click.capture="getBox()">
            我是大盒子
            <p class="red" @click.stop="getLitle()">我是小盒子</p>
        </div>
    </div>
    <script>
        new Vue({
            el: "#app",
            methods: {
                getBox() {
                    console.log("我是大盒子")
                },
                getLitle() {
                    console.log("我是小盒子")
                },
            },
        })
    </script>
```

正常事件冒泡的执行顺序是：小盒子>大盒子，给两个盒子的点击事件都添加了.capture 修 饰符后，执行顺序变成了：大盒子>小盒子，也就是当元素发生冒泡时，先触发带有该修饰 符的元素。

#### 2.3.1.4 self

​		修饰符只会触发自己范围内的事件，不会包含子元素。

```
<div id="app">

        <div class="box" @click.self="getBox()">
            我是大盒子
            <p class="red" @click="getLitle()">我是小盒子</p>
        </div>
    </div>
    <script>
        new Vue({
            el: "#app",
            methods: {
                getBox() {
                    console.log("我是大盒子")
                },
                getLitle() {
                    console.log("我是小盒子")
                },
            },
        })
    </script>
```

#### 2.3.1.5 once

​		修饰符控制指定的事件只执行一次。

```
    <div id="app">

        <div class="box" @click.once="getBox()">
            我是大盒子
            <p class="red" @click="getLitle()">我是小盒子</p>
        </div>
    </div>
    <script>
        new Vue({
            el: "#app",
            methods: {
                getBox() {
                    console.log("我是大盒子")
                },
                getLitle() {
                    console.log("我是小盒子")
                },
            },
        })
    </script>
```

#### 2.3.1.6 键盘修饰符 

​		Vue 中允许 v-on 在监听键盘事件时添加关键修饰符。

- enter：回车键
- tab：制表键
- delete：含 delete 和 backspace 键
- esc：返回键
- space: 空格键
- up：向上键
- down：向下键
- left：向左键
- right：向右

代码：

```
<div id="app">
        <!-- 原生 JS 键盘修饰符 -->
        <input type="text" @keydown.38="up" placeholder="键盘方向键向上">
        <br />
        <input type="text" @keydown.40="down" placeholder="键盘方向键向下">
        <br />
        <input type="text" @keydown.39="right" placeholder="键盘方向键向右">
        <br />
        <input type="text" @keydown.37="left" placeholder="键盘方向键向左">
        <br />
        <input type="text" @keydown.13="enter" placeholder="键盘回车键">
        <br />
        <!-- vue 键盘修饰符 -->
        <input type="text" @keydown.up="up" placeholder="键盘方向键向上">
        <br />
        <input type="text" @keydown.down="down" placeholder="键盘方向键向下">
        <br />
        <input type="text" @keydown.right="right" placeholder="键盘方向键向右">
        <br />
        <input type="text" @keydown.left="left" placeholder="键盘方向键向左">
        <br />
        <input type="text" @keydown.enter="enter" placeholder="键盘回车键">
        <br />
    </div>
    <script>
        new Vue({
            el: "#app",
            methods: {
                up() {
                    console.log("点击了 up")
                },
                down() {
                    console.log("点击了 down")
                },
                right() {
                    console.log("点击了 right")
                },
                left() {
                    console.log("点击了 left")
                },
                enter() {
                    console.log("点击了 enter")
                }
            },
        })
    </script>
```

#### 2.3.1.7 鼠标修饰符 

​		鼠标修饰符用来限制处理程序监听特定的滑鼠按键

- left：鼠标左键
- middle：鼠标中间滚轮
- right：鼠标右键 

### 2.3.2 表单修饰符 

v-model 的常用修饰符有：.lazy、.number、.trim

#### 2.3.2.1 lazy

 v-model 后添加一个修饰符.lazy，那么就不会实时的进行数据双向绑定，而是在 change 事件中进行绑定数据。 

```
    <div id="app">
        <!-- .lazy 修饰符 -->
        <input type="text" v-model="msg">
        <span>表单数据绑定：{{ msg }}</span>
        <h3>lazy 改变数据双向绑定从 input->change</h3>
        <input type="text" v-model.lazy="str">
        <span>表单数据绑定：{{ str }}</span>
    </div>
    <script>
        new Vue({
            el: "#app",
            data: function () {
                return {
                    msg: "",
                    str: ""
                }
            },
        })
    </script>
```

​		第一个输入框输入了内容后，马上页面上就会显示出已输入的内容；第二 个输入框输入内容后，页面上并没有马上显示出输入的内容，而是在当焦点离开输入框时， 才会让页面中的内容和输入框中保持一致。.lazy 修饰符延迟了同步更新属性值的时机，将原 本绑定在 input 事件的同步逻辑转变为绑定在 change 事件上。 

#### 2.3.2.2 number

​		number 修饰符是用来将输入内容的数据类型自动转换成数值

```
    <div id="app">
        <h1>{{age}}</h1>
        <input v-model.number="age" type="number">
    </div>
    <script>
        new Vue({
            el: "#app",
            data: function () {
                return {
                    age: "",
                }
            },
        })
    </script>
```

#### 2.3.2.2  trim

​		trim自动过滤用户输入的首尾空白字符

```
    <div id="app">
        <h1>{{msg}}</h1>
        <input type="text" v-model.trim="msg">
    </div>
    <script>
        new Vue({
            el: "#app",
            data: function () {
                return {
                    msg: "",
                }
            },
        })
    </script>
```

## 2.4 生命周期 

​		Vue 实例在被创建之前都要有一个初始化过程，有一个完整的生命周期，也就是从开始 创建、初始化数据、编译模板、挂载 DOM、渲染、更新、卸载等一系列过程，被称为 Vue 的生命周期，通俗的说就是 Vue 实例从创建到销毁的过程，就是生命周期

Vue 生命周期可以分为 8 个阶段：

- beforeCreate：创建之前 el,data,methods 都为 undefined
- created：创建完成，data,methods 初始化完成，el 为 undefined
- beforeMount：挂载之前，el 为挂载标签，但是{{}}还在
- mounted：挂载完成，页面完成
- beforeUpdate：更新之前
- updated：更新完成
- beforeDestroy：销毁之前
- destroyed：销毁完成

![](./imgs/02/04/img01.png)

1. beforeCreate：在实例初始化之后，数据观测和事件配置之前被调用，此时组件的选项对 象还未创建，el 和 data 并未初始化，因此无法访问 methods， data， computed 等上的 方法和数据。 
2. created：实例已经创建完成之后被调用，在这一步，实例已完成以下配置：数据观测、 属性和方法的运算，watch/event 事件回调，完成了 data 数据的初始化，el 没有。 然而， 挂载阶段还没有开始, $el 属性目前不可见，这是一个常用的生命周期，因为你可以调用 methods 中的方法，改变 data 中的数据，并且修改可以通过 vue 的响应式绑定体现在页面 上，获取 computed 中的计算属性等等，通常我们可以在这里对实例进行预处理，也有一些 人喜欢在这里发 ajax 请求，值得注意的是，这个周期中是没有什么方法来对实例化过程进 行拦截的，因此假如有某些数据必须获取才允许进入页面的话，并不适合在这个方法发请求。
   beforeMount，挂载开始之前被调用，相关的 render 函数首次被调用（虚拟 DOM），实 例已完成以下的配置： 编译模板，把 data 里面的数据和模板生成 html，完成了 el 和 data 初 始化，注意此时还没有挂在 html 到页面上。
3. mounted：挂载完成，也就是模板中的 HTML 渲染到 HTML 页面中，此时一般可以做一些 ajax 操作，mounted 只会执行一次。 
4. beforeUpdate：在数据更新之前被调用，发生在虚拟 DOM 重新渲染和打补丁之前，可以 在该钩子中进一步地更改状态，不会触发附加地重渲染过程。
5. updated：更新完成，在由于数据更改导致地虚拟 DOM 重新渲染，调用时，组件 DOM 已 经更新，所以可以执行依赖于 DOM 的操作，然后在大多是情况下，应该避免在此期间更改 状态，因为这可能会导致更新无限循环，该钩子在服务器端渲染期间不被调用。 
6. beforeDestroy：在实例销毁之前调用，实例仍然完全可用，这一步还可以用 this 来获取实 例，一般在这一步做一些重置的操作，比如清除掉组件中的定时器和监听的 dom 事件。 
7. destroyed：在实例销毁之后调用，调用后，所以的事件监听器会被移出，所有的子实例 也会被销毁，该钩子在服务器端渲染期间不被调用

## 2.5 面试题

- Vue 的双向绑定数据的原理
- 常用的修饰符都有哪些？分别说明它们的作用
- 什么是 Vue 的生命周期？
- 解析 Vue 生命周期中各个钩子函数分别在什么场景下执行

# 3 侦听器、计算属性、过滤器和动画

## 3.1 重点 

1. 监听的使用
2. 使用计算属性方法
3. 过滤器的定义和使用

## 3.2 侦听器 

​		Vue 提供了 watch 选项，提供了一个更通用的方法，来响应数据的变化。当需要在数据 变化时执行异步或开销较大的操作时，这个方式是最有用的。 

### 3.2.1 普通监听

```
<div id="app">
        <h3>watch 侦听器</h3>
        <input type="text" v-model="msg">
        <h2>{{msg}}</h2>
    </div>
    <script>
        new Vue({
            el: "#app",
            data: function () {
                return {
                    msg: "",
                    str: ""
                }
            },
            watch: {
                msg(newVal, oldVal) {
                    console.log("msg 被改变了，原来的值是：" + oldVal + "，新的值是" + newVal)
                }
            }
        })
    </script>
```

​		在 watch 侦听器中写的内容就是要监听变量名(变化之后的值,变化之前的值)，只要监听的值 发生了变化，那么侦听器中的函数就会被触发

### 3.2.2 深度监听 

​		watch 里面 msg(){} 这种形式是浅监听，只适合监听一层，如果想监听对象或者数组内 部的值，这种方式就不适用了，这个时候选择深度监听，deep 属性，它的默认值是 false。 

```
    <div id="app">
        <input type="text" v-model="json.aa">
    </div>
    <script>
        new Vue({
            el: "#app",
            data: function () {
                return {
                    json: {
                        aa: 10
                    }
                }
            },
            watch: {
                json: {
                    handler: function (val) {
                        console.log(val);
                        console.log(val.aa, 777)
                    },
                    deep: true
                }
            }
        })
    </script>
```

## 3.3 计算属性

### 3.3.1 基本使用 

​		Vue 提供了计算属性 computed。在 vue 挂载内用到的变量必须在 data 中定义，但 computed 它不需要在 data 里面定义，就能返回需要的值，而且还能进行大量计算。

```
<div id="app">
        <div id="app">
            <p>商品名称：{{title}}</p>
            <p>购买数量：{{num}}</p>
            <p>商品总价：{{allPrice}}</p>
        </div>
        <script>
            new Vue({
                el: "#app",
                data: function () {
                    return {
                        price: 100,
                        num: 5
                    }
                },
                computed: {
                    title() {
                        return 'web 前端从入门到精通'
                    },
                    allPrice() {
                        return this.price * this.num
                    }
                },
            })
        </script>
```

### 3.3.2 getter 和 setter

​		在Vue 中，computed 的属性可以被视为是 data 一样，可以读取和设值，因此在 computed 中可以分成 getter和setter。

```
 <div id="app">
            <p>a={{a}}</p>
            <p>b={{b}}</p>
            <p>c={{c}}</p>
        </div>
        <script>
            new Vue({
                el: "#app",
                data: function () {
                    return {
                        a: 1,
                        b: 2
                    }
                },
                computed: {
                    c: {
                        get() {
                            // c 被获取时执行的代码 
                            console.log('get');
                            return this.a + this.b;
                        },
                        set(v) {
                            // c 被设置时执行的代码
                            console.log('set:', v)
                        }
                    }
                },
            })
        </script>
```

### 3.3.3 计算属性和 methods 的区别 

```
<div id="app">
        <p>商品名称：{{title}}</p>
        <p>购买数量：{{num}}</p>
        <p>商品总价：{{getSum()}}</p>
    </div>
    <script>
        new Vue({
            el: "#app",
            data: function () {
                return {
                    title: 'web 前端从入门到精通',
                    price: 100,
                    num: 5
                }
            },
            methods: {
                getSum() {
                    return this.price * this.num;
                }
            }
        })
    </script>
```

​		计算属性是基于变量的值进行缓存的，只要在它关联 的变量值发生变化时计算属性就会重新执行，这意味着只要价格和数量信息不发生变化，计 算属性就会返回之前的计算结果，而必须再次执行函数。而 methods 没有缓存，所以每次 访问都要重新执行。 

区别：

- 计算属性使数据处理结构清晰；
- 依赖于数据，如果数据有更新，则计算属性的结果自动更新；
- 计算属性的结果无须在 data 中定义就能够在页面中直接使用；
- 相较于 methods，如果依赖的数据不更新，则读取缓存，不会重新计算。 

### 3.3.4 计算属性和 watch 的区别 

​		共同点：都是以 Vue 的依赖追踪机制为基础的，都是希望在依赖数据发生改变的时候， 被依赖的数据根据预先定义好的函数，发生“自动”的变化。 

​		不同点：watch 擅长处理一个数据影响多个数据；computed 擅长处理 一个数据受多个数据影响。虽然计算属性在大多数情况下更合适，但有时也需要一个自定义 的侦听器，当需要在数据变化时执行异步或开销较大的操作时，通过侦听器最有用。 



总结：

​		当在模板内使用了复杂逻辑的表达式时，应当使用计算属性。 虽然方法也能实现同样的效果，但是因为计算属性可以基于它们的依赖进行缓存，所以 选择计算属性会比方法更优。 

​		当需要在数据变化时执行异步或开销较大的操作时，可以使用 watch。 

## 3.4 过滤器 

​		Vue.js 允许自定义过滤器，过滤器被添加在JavaScript表达式的尾部，由“管道”符号来使用。

```
<!-- 在 `v-bind` 中 --> 
<div v-bind:id="变量 | 过滤器名称"></div>
```

### 3.4.1 全局定义 

```
 <div id="app">
        <p>{{title|msg}}</p>
    </div>
    <script>
        Vue.filter("msg", (args) => {
            args = "超级" + args
            return args;
        })
        new Vue({
            el: "#app",
            data: function () {
                return {
                    title: '数据',
                }
            }
        })
    </script>
```

### 3.4.2 局部定义 

```
<div id="app">
        <!-- 使用局部过滤器 -->
        <p v-bind:id="name | toLower">{{ name }}</p>
        <!-- 过滤器传参数 -->
        <p>商品价格：{{ price | formatPrice(2) }}</p>
    </div>
    <script>
        new Vue({
            el: "#app",
            data: function () {
                return {
                    name: "Zhange",
                    price: 500
                }
            },
            filters: {
                toLower: function (str) {
                    return str.toLowerCase();
                },
                formatPrice: function (price, n) {
                    return
                    price.toFixed(n)
                }
            }
        })
    </script>
```

​		过滤器第一个参数指的是过滤的对象，还可以传递额外的参数，第一个参数写在管道 符的左侧，其他参数写在管道符的右侧并且用小括号括起来。 

## 3.5 过渡动画 

​		Vue 导航切换过渡动画很常见，页面上使用了过渡动画，用户体验更加友好，过渡动 画主要是配合 CSS 样式来实现动画效果的。

- 条件渲染 (使用 v-if) 
- 条件展示 (使用 v-show) 
- 动态组件 
- 组件根节点 

### 3.5.1  transition组件 

当插入或删除包含在 transition 组件中的元素时，Vue 将会做以下处理： 

- 自动嗅探目标元素是否应用了 CSS 过渡或动画，在恰当的时机添加/删除 CSS 类名。
- 过渡组件提供了 JavaScript 钩子函数，这些钩子函数将在恰当的时机被调用。 
- 没有找到 JavaScript 钩子并且也没有检测到CSS过渡/动画，DOM 操作 (插入/删除) 在下一帧中立即执行。 

### 3.5.2 内置的过渡类名 

Vue内置了6个类名

1，v-enter 

​		定义进入过渡的开始状态。在元素被插入之前生效，在元素被插入之后的下一帧移除。 

2，v-enter-active 

​		定义进入过渡生效时的状态。在整个进入过渡的阶段中应用，在元素被插入之前生效，在过 渡/动画完成之后移除。这个类可以被用来定义进入过渡的过程时间，延迟和曲线函数。 

3，v-enter-to 

​		定义进入过渡的结束状态。在元素被插入之后下一帧生效 (与此同时 v-enter 被移除)，在过渡/动画完成之后移除。 

4，v-leave 

​		定义离开过渡的开始状态。在离开过渡被触发时立刻生效，下一帧被移除。 

5，v-leave-active 

​		定义离开过渡生效时的状态。在整个离开过渡的阶段中应用，在离开过渡被触发时立刻生效， 在过渡/动画完成之后移除。这个类可以被用来定义离开过渡的过程时间，延迟和曲线函数。

6，v-leave-to

​		定义离开过渡的结束状态。在离开过渡被触发之后下一帧生效 (与此同时 v-leave 被删除)，在过渡/动画完成之后移除。 

```
	    <style>
        /*六大属性控制过渡动画  */
        /* 进入状态 */
        .v-enter {
            opacity: 0
        }

        .v-enter-active {
            transition: opacity 2s
        }

        .v-enter-to {
            opacity: 1
        }

        /* 离开状态 */
        .v-leave {
            opacity: 1
        }

        .v-leave-active {
            transition: opacity 2s
        }

        .v-leave-to {
            opacity: 0
        }

        /* transition 命名 */
        .ujiuye-enter {
            opacity: 0
        }

        .ujiuye-enter-active {
            transition: opacity 2s
        }

        .ujiuye-enter-to {
            opacity: 1
        }

        .ujiuye-leave {
            opacity: 1
        }

        .ujiuye-leave-active {
            transition: opacity 2s
        }

        .ujiuye-leave-to {
            opacity: 0
        }
    </style>
	
	
	<div id="app">
        <button @click="show=!show">切换</button>
        <transition>
            <p v-show="show">hello</p>
        </transition>
        <transition name="ujiuye">
            35
            <p v-show="show">web学习</p>
        </transition>

    </div>
    <script>
        Vue.filter("msg", (args) => {
            args = "超级" + args
            return args;
        })
        new Vue({
            el: "#app",
            data: function () {
                return {
                    show: true
                }
            }
        })
    </script>
```

### 3.5.3 过渡动画 

 animate.css 等第三方开发好的 库来实现过渡动画

1，下载插件

```
yarn add animate.css
```

2，cdn地址

```
<link
    rel="stylesheet"
    href="https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.0.0/animate.min.css"
  />
```

3，代码

```
	<div id="app">
        <button @click="toggle()">切换</button>
        <transition leave-active-class=" animate__animated animate__fadeOutDown"
            enter-active-class="animate__animated animate__flipInX">
            <div v-show="show">欢迎用户-小 U</div>
        </transition>
    </div>
    <script>
        new Vue({
            el: "#app",
            data: function () {
                return {
                    show: true
                }
            },
            methods: {
                toggle() {
                    this.show = !this.show
                }
            }
        })
    </script>
```

## 3.6 面试题 

- watch 和 computed 的作用与区别
- watch 和 methods 的作用与区别
- Vue 中过滤器如何定义和使用？
- 使用计算属性实现实现日期的格式化，只显示年月日。
- 过渡动画在什么场景下使用？有哪几个内置的类名

# 4 组件和脚手架 

## 4.1 重点

- 组件的定义和使用
- 组件传值的方式 

## 4.2 组件

### 4.2.1 什么是组件

​		组件是 Vue.js 最强大的功能之一。组件可以扩展 HTML 元素，封装可复用 的代码，在大型应用中为了分工、代码复用，不可避免地需要将应用抽象为多个相对独立的 模块，组件的出现，就是为了拆分 Vue 实例的代码量的，能够让我们以不同的组件，来划 分不同的功能模块，将来我们需要什么样的功能，就可以去调用对应的组件即可。 

​		组件系统让我们可以用独立可复用的小组件来构建大型应用，几乎任意类型的应用的界 面都可以抽象为一个组件树。 

![](./imgs/04/img01.png)

### 4.2.2 组件的定义 

#### 4.2.2.1 全局注册 

​		注册组件就是利用 Vue.component()方法，先传入一个自定义组件的名字，然后传入这 个组件的配置。这种方式创建的组件也叫做全局组件。 

```
    <div id="app">
        <mycomponent></mycomponent>
    </div>
    <script>
        Vue.component("mycomponent", {
            template: `<div>自定义全局组件</div>`,
        });
        new Vue({
            el: "#app"
        })
    </script>
```

#### 4.2.2.2 局部注册 

​		在某个 Vue 实例中注册只有自己能使用的组件，也叫做局部组件。 

```
    <div id="app">
        <!--局部组件的使用-->
        <my-div></my-div>
    </div>
    <script>
        new Vue({
            el: "#app",
            components: {
                "myDiv": {
                    template: `<div>局部的自定义组件</div>`,
                }
            }
        })
    </script>
```

#### 4.2.2.3 组件的嵌套 

​		Vue 两大核心思想是组件化和数据驱动，组件化就是将一个整体合理拆分为各个小块 （组件），组件可重复使用；数据驱动是前端未来发展方向，其释放了对 DOM 的操作，让 DOM 随着数据的变化自然而然地变化，不过多的关注 DOM，只需要将数据组织好即可。 

```
 <div id="app">
        <parent></parent>
    </div>
    <script>
        var child = Vue.extend({
            template: "<div>这是一个子组件</div>"
        });
        var parent = Vue.extend({
            template: "<div>这是一个父组件<child></child> </div>",
            components: {
                child: child
            }
        })
        new Vue({
            el: "#app",
            components: {
                parent
            }
        })
    </script>
```

### 4.2.4 props传递数据 

​		组件嵌套后，就形成了一个父子组件的关系，并且这两个组件都有自己的独立作用域， 也就是说在子组件中无法直接访问父组件的数据。我们要采用自上而下 的方式传递数据，传递的数据被称为 props，子组件必须使用 props 选项显示地声明它期望 接收的每个属性。 

​		props 选项将驻留在 Vue.js 实例中，并包含一个数组，格式为：props:[‘自定义属性 1’,...]。 如果在父组件上要传递多个属性，那么就用逗号分隔开。props 是单向的，从父组件传递到 子组件，形成了一种单向数据绑定，当父组件更新属性时，属性向下流动到子组件，反过来 却行不通，因为这样可以防止子组件意外地改变父组件的状态。

​		props 用于将数据从父组件传递到子组件，props 仅用于单向通信，可以将 props 视为子 组件中只能在父组件中赋值的变量。props 也可以被验证，我们可以确保传递的值遵循某种 类型的验证。 

#### 4.2.4.1 字面量 props 

​		props 类型是字面量 props，它们是普通字符串，我们可以将他们传递给组件。

```
<div id="app">
        <input type="text" v-model="age"> <!-- 动态 props -->
        <mycomponent name="小华" v-bind:age="age"></mycomponent>
    </div>
    <script>
        Vue.component("mycomponent", {
            props: ['name', 'age'],
            template: `<div>姓名：{{ name }}</br>年龄：{{ age }}</div>`

        })
        new Vue({
            el: "#app",
            data: {
                age: ''
            }
        })
    </script>
```

#### 4.2.4.2 props 验证

​		 确保父组件接收到的 props 已经过验证。 

- String：字符串验证器
- Number：数字验证器
- Boolean：布尔值验证器
- Function：函数验证器
- Object：对象验证器
- Array：数组验证器
- Symbol：表示独一无二的

```
<div id="app">
        <mycomponent name="小华" :age="20" :phone="19911112222"></mycomponent>
    </div>
    <script>
        Vue.component("mycomponent", {
            template: `<div>姓名：{{ name }}<br />年龄：{{ age }}<br /> 手机号：{{ phone }}<br />
            爱好：<span v-for="item of hobbys">{{ item }}</span> </div>`,
            props: {
                name: String,
                age: {
                    type: Number,
                    validator: function (value) {
                        return value >= 0 && value <= 110
                    }
                },
                phone: {
                    type: [String, Number],
                    required: true
                },
                hobbys: {
                    type: Array,
                    default: function () {
                        return [];
                    }
                }
            }
        })
        new Vue({
            el: "#app"
        })
    </script>
```

- type：验证器类型，如果是多个可能类型，则用数组包含所有可能的类型 
- required：必填项 
- default：默认值 
- validator：自定义验证函

### 4.2.5  template 模板

​		定义组件时设置 template 属性来确定组件的内容，这种方式 叫做字符串模板写法，这种写法比较直观，适用于 html 代码不多的场景，但是如果模板里 html 代码太多,不便于维护,不建议这么写，我们还可以 html5 中新增加的标签<template>来 存放模板内容，它不会在网页中显示，它能够更加规范和语义化，然后进行批量渲染。 

```
	<div id="app">
        <first></first>
        <second></second>
    </div>
    <template id="first">
        <div>
            <h1>这是 first 组件</h1>
        </div>
    </template>
    <template id="second">
        <div>
            <h1>这是 second 组件</h1>
            42
        </div>
    </template>
    <script>
        var second = {
            template: "#second"
        }
        var app = new Vue({
            el: "#app",
            components: {
                first: {
                    template: "#first"
                },
                second: second //key 和 value 的值相同时可以进行简写成 key 
            }
        })
    </script>
```

### 4.2.6 data必须是函数 

​		每个组件都是一个 Vue 实例，所以 Vue 实例中配置的 data、methods、watch、computed、 filters、components 等都可以在组件中进行配置。

​		注册组件时传入的配置和创建 Vue 实例差不多，但是data属性必须是一个函数。 这是因为 JS 中对象类型的变量实际上保存 的是对象的引用，所以当存在多个这样的组件时，会共享数据，导致一个组件中数据的改变 会引起其他组件数据的改变。 而使用一个返回对象的函数，每次使用组件都会创建一个新的对象，这样就不会出现共 享数据的问题来了。 



## 4.3 脚手架

​		vue 脚手架指的是 vue-cli 它是 vue 官方提供的一个快速构建单页面（SPA）环境配置的 工具，cli 就是(command-line-interface) 命令行界面。 

​		vue-cli 是基于 node 环境利用 webpack 对文件进行编译、打包、压缩、es6 转 es5 等一 系列操作。

​		使用 vue-cli 脚手架的最基本前提是电脑上已安装 node.js 环境，可以去 node 官网下载 node.js 并安装(http://nodejs.cn/download/)。

​		安装完毕后可以登录[官网](https://cli.vuejs.org/)了解详情。

### 4.3.1 安装

1，安装webpack 

```
npm install webpack -g 
```

2，安装脚手架 

```
npm install vue-cli -g 
```

​		为了在其他任何目录下都能使用到 webpack 和 vue-cli，进行全局安装， "-g" 全称是"global (全 局) 

### 4.3.2 创建项目

1，创建项目

```
vue create my-project
```

2，运行项目

```
npm run serve
```

3，目录介绍

```
build              文件夹：webpack 的一些相关配置； 
config             文件夹：项目开发环境和生产环境的一些相关配置； 
	dev.env.js     文件：开发环境变量 
	index.js       文件：项目一些配置变量 
	prod.env.js    文件：生产环境变量 
	test.env.js    文件：测试环境变量 
node_modules       文件夹 ：这里存放的是 webpack、第三方插件库、项目的依赖文件； 
src                文件夹：我们将要写的代码放在这里面，打包上线时会进行编译、压缩等 
	assets         文件夹：资源目录 
	components     文件夹：组件目录 
	App.vue        文件：根组件 
	main.js        文件：页面入口 JS 文件 
static             文件夹：这里存放的是一些静态文件比如图片、css 文件、不需要进行压    缩的 js 文件，打包时这个文件夹将原封不动的放到 dist 文件夹下面。
.babelrc           文件：ES6 语法编译配置，主要是将 ES6 转成 ES5 需要适配哪些浏览器 
.editorconfig      文件：定义代码格式，对代码的风格进行一个统一。 
.gitignore         文件：git 上传需要忽略的文件格式 
.postcssrc.js      文件：postcss 配置文件 
 index.html        文件：要进行访问的首页面 
 package-lock.json 文件：锁定依赖模块和子模块的版本号 
 package.json      文件：项目基本信息,包依赖信息等 
 README.md         文件：项目说明文
```

## 4.4 组件通信

### 4.4.1 父子组件

​		在父组件中使用子组件时，通过自定义属性来进行数据的传递，在子组件中，要主动的 接收父组件传递的数据，通过 props 来接收。 

1，Child.vue

```
<template>
  <div>
    <h2>父组件给的礼物--{{ gift }}</h2>
  </div>
</template> 
<script>
export default {
  // 子组件通过 props 来接收父组件传递的数据
  props: ["gift"],
};
</script>
```

2，Father.vue

```
<template>
  <div>
    <h1>这是父组件--{{ car }}</h1>
    <!-- 使用子组件时，通过自定义属性来进行传值 -->
    <v-child :gift="car"></v-child>
  </div>
</template>
<script>
import vChild from "./Child";
export default {
  components: {
    vChild,
  },
  data() {
    return {
      car: "劳斯莱斯",
    };
  },
};
</script>

```

### 4.4.2 子父组件 

​		在父组件中使用子组件时，通过自定义事件来传递函数，在子组件中通过$emit('父组件 的自定义事件名')来进行触发事件，同时可以传递多个参数，第一个参数为要触发的事件， 第二个参数为要传递的数据。通过自定义事件来传递对应的函数，以便子组件可以执行父组 件里的函数并传递参数。 

1，Child.vue

```
<template>
  <div>
    <h2>父组件给的礼物--{{ gift }}</h2>
    <p>父亲给的生活费:{{money}}</p>
    <button @click="send()">反馈给父组件</button>
  </div>
</template> 
<script>
export default {
  props: ["gift", "money"],
  // 子组件通过 props 来接收父组件传递的数据
  methods: {
    send() {
      this.$emit("giveToParent", 200000);
      //通过$emit 来触发父组件的事件
    },
  },
};
</script>
```

2，Father.vue

```
<template>
  <div>
    <h1>这是父组件--{{ car }}</h1>
    <h2>这是子组件反馈的礼物---{{ childGift }}</h2>
    <!-- 使用子组件时，通过自定义属性来进行传值 -->
    <!-- 使用子组件时，通过自定义事件来进行函数的传递 -->
    <v-child :gift="car" money="1000000" @giveToParent="changeGift($event)"></v-child>
  </div>
</template> 
<script>
import vChild from "./Child";
export default {
  components: {
    vChild,
  },
  data() {
    return {
      car: "劳斯莱斯",
      childGift: "",
    };
  },
  methods: {
    changeGift(e) {
      console.log("父组件的函数被子组件触发。。。。", e);
      this.childGift = e;
    },
  },
};
</script>

```

### 4.4.3 非父子组件传值 

平行组件/兄弟组件之间要进行数据通信，需要/src/main.js 文件中设置一个 公用的容器（EventBus）： 

```
Vue.prototype.容器的名称 = new Vue()
```

在一个组件中通过公用的容器来执行数据的发送操作 

```
this.容器名称.$emit(‘事件名’,数据) 
```

在其他平行组件中，通过$on 来监听平行组件发送过来的数据 

```
this.容器名称.$on(‘事件名’,(e)=>{ 
	//处理逻辑 
}) 
```

## 4.5 面试题 

- vue 中组件的定义方式有哪几种？
- 组件中的 data 为什么必须是函数？
- vue.cli 中怎样定义和使用组件？
- 请说出 vue.cli 项目中 src 目录每个文件夹和文件的用法？
- Vue 中组件之间如何进行传值，有哪几种方式？ 

# 5 组件进阶 

## 5.1重点

- ref 实现原生 JS 语法、组件传值 
- 了解 is 基本使用并实现动态组件
- 熟悉 scoped 属性的作

## 5.2 ref

​		ref 被用来给元素或子组件注册引用信息。引用信息将会注册在父组件的$refs 对象上。 如果在普通的 DOM 元素上使用，引用指向的就是 DOM 元素；如果用在子组件上，引用就 指向组件实例，简单一点儿理解就是我们可以通过 ref 获取 DOM 元素或组件实例。 

​		在 Vue 实例中默认有一个$refs，它是一个对象，持有已注册过 ref 的所有的子组件。 

三种用法： 

- ref 加在普通的元素上，用 this.refs.自定义名称，获取到的是 DOM 元素;
- 如何利用 v-for 和 ref 获取一组数组或者 DOM 节点。
- ref 加在子组件上，用 this.​refs.自定义名称，获取到的是组件实例，可以获取或使用组件 的所有数据和方法; 

注意： 

- ref 需要在 DOM 渲染完成后才会有，在使用的时候确保 DOM 已经渲染完成。比如在生命 周期 mounted 钩子中调用。
- 如果 ref 是循环出来的，有多个重名，那么 ref 的值会是一个数组 ，此时要拿到单个的 ref 只需要循环就可以了。 

### 5.2.1 普通DOM

```
<template>
  <div>
    <div>
      <h2 ref="myh2">学 IT，就选中公优就业</h2>
      <button @click="getContent">获取内容</button>
    </div>
  </div>
</template>
<script>
export default {
  methods: {
    getContent() {
      console.log(this.$refs.myh2.innerHTML);
    },
  },
};
</script>
```

 		vue 实例上有一个 $refs 属性，而且该属性就有我们通过 ref 注册的 DOM 对象，于是我们可以这样获取 DOM 对象。 

### 5.2.2 循环渲染 

```
<template>
  <div>
    <div>
      <div>
        <ul>
          <li v-for="(item, index) of arr" :key="index" ref="list">
            {{ item }}
          </li>
        </ul>
      </div>
    </div>
  </div>
</template>
<script>
export default {
  data() {
    return {
      arr: [
        "web 大前端",
        "UI 设计",
        "互联网营销",
        "JAVA 开发",
        "Python 开发",
        "大数据",
        "云计算",
        "Unity",
        "软件测试",
      ],
    };
  },
  mounted() {
    console.log(this.$refs.list);
  },
};
</script>
```

### 5.2.3 子组件

通过 ref 来获取/设置子组件的内容

1，子组件

```
<template>
  <div>
    <h1>{{ msg }}</h1>
  </div>
</template>
<script>
export default {
  data() {
    return { msg: "这是一个子组件" };
  },
};
</script>
```

2，父组件

```
<template>
  <div>
    <v-child ref="child"></v-child>
    <button @click="getChild">获取子组件</button>
  </div>
</template>
<script>
import vChild from "./study03child";
export default {
  components: {
    vChild,
  },
  methods: {
    getChild() {
      console.log(this.$refs.child);
    },
  },
};
</script>

```

## 5.3 jquery

​		在vue项目中，需要实现某些特定的功能时，使用 mvvm 模式不易实现。因此可以引入 jquery 包来完成需求，有两种方式可以引入 jquery，分别是外部链接和通过 npm 安装依赖包。

### 5.3.1 安装

1，外部链接

```
<script src="https://cdn.bootcss.com/jquery/3.4.1/jquery.min.js"></script> 
```

2，npm 安装依赖包

```
cnpm install jquery -D 
```

### 5.3.2 应用

#### 5.3.2.1 局部使用 

```
<script> 
	import $ from 'jquery' 
</script> 
```

#### 5.3.2.2 全局使用 

​		局部使用是在需要使用 jquery 的页面中进行依赖包的引入，如果一个项目有很多个页面组 件中都需要用到 jquery 时，局部使用的方式就不合适了。我们可以利用 Javascript 原型链来 把 jquery 放到 vue 实例上，这样只需要引入一个即可在所有页面组件中使用了。

1，引入jquery

```
import $ from 'jquery' 

Vue.prototype.$ = $;  
new Vue({   
	el: '#app',   
	components: { App },   
	template: '<App/>' 
}) 
```

2，应用

```
<template>
  <div id="app">
    <div id="box"></div>
    <button @click="toggle">开始</button>
  </div>
</template>

<script>
export default {
  methods: {
    toggle() {
      this.$("#box").slideUp(1000);
    },
  },
};
</script>

<style>
#app {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  width: 100%;
  height: 100%;
  position: absolute;
}
#box {
  width: 400px;
  height: 500px;
  background: #334455;
}
</style>

```

## 5.4 slot 插槽 

### 5.4.1 什么是插槽

​		插槽（Slot）是 Vue 提出来的一个概念，正如名字一样，插槽用于决定将所携带的内容， 插入到指定的某个位置，从而使模板分块，具有模块化的特质和更大的重用性。 

​		将 < slot> 元素作为承载分发内容的出口。可以理解为模板中的占位符, 在实例化时用 自定义标签元素替代。 

### 5.4.2 匿名插槽 

1，child

```
<template>
  <div>
    <div>我是子组件</div>
    <slot></slot>
  </div>
</template>

<script>
	export default {};
</script>

```

2，father

```
<template>
  <div>
    <v-child> <p style="color:red">我是父组件插槽内容</p> </v-child>
  </div>
</template>
<script>
import vChild from "./Child";
export default {
  components: {
    vChild,
  },
};
</script>

```

​		在父组件引用的子组件中写入想要显示的内容，在子组件不 添加 slot 组件时，只能显示子组件中 div 中的内容，而不会显示要显示的内容，在子组件中 写入 slot，slot 所在的位置就是父组件要显示的内容。

### 5.4.3 具名插槽

​		给子组件分发多个内容，这时使用单个 slot 或者使用多个 slot 的方式就不合适了，因为 slot 标签代表的是显示插槽的所有的内容， 此时我们就可以用具名插槽来实现。  

​		给 slot 元素指定一个 name 属性后可以分发多个内容，具名 slot 可以与单个 slot 共存。
​		将 slot 放在子组件里不同的位置，父组件在要分发的标签里添加 slot=”name 名” 属性，子 组件在对应分发的位置的 slot 标签里，添加 name=”name 名” 属性，然后就会将对应的标签 放在对应的位置了。 

1，child

```
<template>
  <div>
    <slot name="header">这是 header</slot>
    <div>我是子组件</div>
    <slot name="footer">这是 footer</slot>
  </div>
</template>

<script>
export default {};
</script>

```

2，father

```
<template>
  <div>
    <v-child>
      <!-- 匿名插槽 -->
      <p style="color:red">我是子组件插槽内容</p>
      <!-- 具名插槽 -->
      <div slot="header">我是子组件头部内容</div>
      <div slot="footer">我是子组件底部内容</div>
    </v-child>
  </div>
</template>
<script>
import vChild from "./Child";
export default {
  components: {
    vChild,
  },
};
</script>

```

### 5.4.4 作用域插槽 

​		当子组件做循环或者某一部分它的 DOM 结构应该由外部传递进来的时候，这个时 候我们就要用到作用域插槽了。 

​		使用作用域插槽，子组件会向父组件的作用域里传递数据。父组件使用插槽，要包含在 template 标签中。 

1，child

```
<template>
  <div>
    <ul>
      <slot name="list" v-for="item of arr" :item="item"></slot>
    </ul>
  </div>
</template> <script>
export default {
  data() {
    return {
      arr: [
        "web 大前端",
        "UI 设计",
        "互联网营销",
        "JAVA 开发",
        "Python 开发",
        "大数据",
        "云计算",
        "Unity",
        "软件测试",
      ],
    };
  },
};
</script>
```

2，father

```
<template>
  <div>
    <v-child>
      <!-- 作用域插槽 -->
      <template v-slot:list="props">
        <li>{{ props.item }}</li>
      </template>
    </v-child>
  </div>
</template>
<script>
import vChild from "./Child";
export default {
  components: {
    vChild,
  },
};
</script>

```

​		通过使用作用域插槽，就实现了由父组件决定实现的内容，其中如果 slot 标签 设置了 name 属性，可以使用 v-slot:name 属性，如果没有设置 name 属性可以使用 v-slot:default 来进行分发。 

## 5.5 is 属性 

### 5.5.1 改变默认标签约束

​		众所周知，有些 HTML 元素，诸如 <ul>、<ol>、<table>和<select>，对于哪些元素可以 出现在其内部是有严格限制的。而有些元素，诸如 <li>、<tr> 和 <option>，只能出现在其 它某些特定的元素内部，正是因为 html 模板的限制，于是就诞生了 is

1，child

```
<template>
  <div><h3>这是一个表格</h3></div>
</template>

<script>
export default {};
</script>

```

2，father

```
<template>
  <div>
    <v-child>
      <table>
        <tr is="v-child"></tr>
      </table>
    </v-child>
  </div>
</template>
<script>
import vChild from "./Child";
export default {
  components: {
    vChild,
  },
};
</script>

```

### 5.5.2 动态组件 

通过 is 特性 来实现组件的动态切换

1，Student

```
<template>
  <div>
    <h3>学生列表</h3>
    <table>
      <thead>
        <th>学号</th>
        <th>姓名</th>
        <th>性别</th>
        <th>手机号</th>
      </thead>
      <tbody>
        <tr v-for="item of users" :key="item.id">
          <td>{{ item.id }}</td>
          <td>{{ item.name }}</td>
          <td>{{ item.sex }}</td>
          <td>{{ item.phone }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>
<script>
export default {
  data() {
    return {
      users: [
        { id: "X000001", name: "小飞", sex: "男", phone: 15500001111 },
        { id: "X000002", name: "小茗", sex: "女", phone: 15500002222 },
      ],
    };
  },
};
</script>

```

2，Teacher

```
<template>
  <div>
    <h3>教师列表</h3>
    <table>
      <thead>
        <th>工号</th>
        <th>姓名</th>
        <th>性别</th>
        <th>授课科目</th>
      </thead>
      <tbody>
        <tr v-for="item of users" :key="item.id">
          <td>{{ item.id }}</td>
          <td>{{ item.name }}</td>
          <td>{{ item.sex }}</td>
          <td>{{ item.subject }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>
<script>
export default {
  data() {
    return {
      users: [
        { id: "T000001", name: "李老师", sex: "男", subject: "web 大前端" },
        { id: "T000002", name: "唐老师", sex: "女", subject: "UI 设计" },
      ],
    };
  },
};
</script>

```

3，Father

```
<template>
  <div>
    <button @click="changeView">切换组件</button>
    <div :is="tagname"></div>
  </div>
</template>
<script>
import vStudent from "./Student";
import vTeacher from "./Teacher";
export default {
  components: { vStudent, vTeacher },
  data() {
    return { tagname: "v-student" };
  },
  methods: {
    changeView() {
      if (this.tagname == "v-student") {
        this.tagname = "v-teacher";
      } else {
        this.tagname = "v-student";
      }
    },
  },
};
</script>
```

## 5.6 面试题 

- vue 中的 ref 是什么？如何使用 ref？

- vue 中如何使用 jquery？

- 说说你对 slot 的理解有多少？slot 使用场景有哪些？

- vue 的 is 这个属性你有用过吗？主要用在哪些方面

# 6 路由

## 6.1 重点

掌握并熟练使用路由的基本定义

掌握并熟练使用路由导航的使用

掌握并熟练使用嵌套路由

掌握并熟练使用动态路由

掌握并熟练使用路由导航守卫

## 6.2 路由安装 

​		Vue 的单页面应用是基于路由和组件的，路由用于设定访问 路径，并将路径和组件映射起来。

### 6.2.1 安装插件

```
npm install vue-router
```

### 6.2.2 创建路由

 src 目录下创建 router 文件夹，并在该文件夹中创建index.js

```
import Vue from "vue"; //引入路由插件
import Router from "vue-router";
Vue.use(Router);
export default new Router({
  //定义路由规则
  routes: [],
});

```

### 6.2.3 引入路由

```
import router from "./router";

new Vue({
  router,
  render: (h) => h(App),
}).$mount("#app")
```

### 6.2.4 内置组件

```
<router-view/> 
```

## 6.3 基本路由 

​		创建 Home.vue、User.vue、 Product.vue 三个普通页面，在/src/router/index.js 路由配置文件中引入这三个页面组件，并设置路由地址和组 件的映射规则。

```
import Vue from "vue"; //引入路由插件
import Router from "vue-router";
import Home from "../views/Home.vue";
import User from "../views/User.vue";
import Product from "../views/Product.vue";
Vue.use(Router);
export default new Router({
  //定义路由规则
  routes: [
    { path: "/", component: Home },
    { path: "/user", component: User },
    { path: "/product", component: Product },
  ],
});

```

​		path 属性用来规定路由地址的关键词，component 属性用来设置关键词对应的 组件。



## 6.4 路由重定向 

​		在路由配置中，如果没有输入设置好的路由规则时，会出现空白页面，为了避免出现这 样的情况，可以通过路由重定向设置默认访问页面或者友好的 404 页面。

```
import Vue from "vue"; //引入路由插件
import Router from "vue-router";
import Home from "../views/Home.vue";
import User from "../views/User.vue";
import Product from "../views/Product.vue";
import R404 from "../views/R404.vue";
Vue.use(Router);
export default new Router({
  //定义路由规则
  routes: [
    { path: "/", component: Home },
    { path: "/user", component: User },
    { path: "/product", component: Product },
    { path: "*", component: R404 },
  ],
});
```

​		设置路由重定向时，重定向的路由规则必须在所有路由规则的最后。 其中：path 属性的值为*，表示以上所有的路由规则都没有匹配到时，才会匹配到重定向规 则，redirect 属性的值为要重定向的路由规则。

## 6.5 路由导航 

### 6.5.1 内置组件导航 

​		vue-router 中内置了一个 router-link 组件，通过过它就可以在页面上显示 路由导航，方便用户通过点击导航按钮进行页面组件的切换。 

​		App.vue 根组件中使用 router-link 组件。

```
<template>
  <div id="app">
    <!-- 内置路由导航 -->
    <router-link to="/">首页</router-link>
    <router-link to="/product">产品页面</router-link>
    <router-link to="/user">用户页面</router-link>
    <router-view />
  </div>
</template>
```

​		router-link 组件会在页面中生成超链接 a 标签，用来进行页面切换跳转。 它有一个必填属性 to，用来设置该导航的目标路由地址；

### 6.5.2 编程式导航 

通过 $router 访 问路由实例。 

#### 6.5.2.1 push

```
// 字符串
this.$router.push("user");

//对象 
this.$router.push({ path: "product" });

//带查询参数，变成 /user?name=小刚 
this.$router.push({ path: "user", query: { name: "小刚" } });
```

#### 6.5.2.2 replace 

​		router.replace(location)，它不会向 history 添加新记录，替换掉当前的 history 记录。 

```
// 字符串
this.$router.replace("user");

//对象 
this.$router.replace({ path: "product" });

//带查询参数，变成 /user?name=小刚 
this.$router.replace({ path: "user", query: { name: "小刚" } });
```

#### 6.5.2.3  go 

​		router.go(n) 在 history 记录中向前或者后退多少步

```
等同于 history.forward() 
router.go(1) 
// 后退一步记录，等同于 history.back() 
router.go(-1) 
// 前进 3 步记录 
router.go(3)
```

## 6.6 动态路由

​		vue-router 的路由路径中使用“动态路径参数”(dynamic segment) 来实现动态路由。

### 6.6.1 路由规则

```
export default new Router({
  //定义路由规则
  routes: [
    { path: "/user/:id", component: User },
    { path: "/product/:id", component: Product },
  ],
});
```

### 6.6.2 路由动作

```
this.$router.push({
        path: "/user/3",
      });
```

### 6.6.3 接收参数

​		一个“路径参数”使用冒号 : 标记。当匹配到一个路由时，参数值会被设置 到 this.$route.params。

```
this.$route.params.id
```



## 6.7 嵌套路由 

​		应用界面通常由多层嵌套的组件组合而成。

```
/user/foo/profile                     /user/foo/posts
+------------------+                  +-----------------+
| User             |                  | User            |
| +--------------+ |                  | +-------------+ |
| | Profile      | |  +------------>  | | Posts       | |
| |              | |                  | |             | |
| +--------------+ |                  | +-------------+ |
+------------------+                  +-----------------+
```

​		使用嵌套路由配置需要在 VueRouter 的参数中使用 children 配置。 

### 6.7.1 配置路由

```
import Vue from "vue"; //引入路由插件
import Router from "vue-router";
import Index from "../views/Index.vue";
import Home from "../views/Home.vue";
import User from "../views/User.vue";
import Product from "../views/Product.vue";
Vue.use(Router);
export default new Router({
  //定义路由规则
  routes: [
    {
      path: "/",
      component: Index,
      children: [
        { path: "", component: Home },
        { path: "user", component: User },
        { path: "product", component: Product },
      ],
    },
  ],
});
```

### 6.7.2 index页面

```
<template>
  <div id="box">
    <router-view />
    <div id="menu">
      <div class="button">
        <router-link active-class="active" to="/">首页</router-link>
      </div>
      <div class="button">
        <router-link active-class="active" to="/user">用户</router-link>
      </div>
      <div class="button">
        <router-link active-class="active" to="/product">产品</router-link>
      </div>
    </div>
  </div>
</template>
<script>
export default {
  data() {
    return {
      title: "home页面",
    };
  },
};
</script>
<style>
#box {
  display: flex;
  flex-direction: column;
  width: 100%;
  height: 100%;
  align-items: center;
  justify-content: space-between;
}
#menu {
  display: flex;
  width: 70%;
  flex-direction: row;
  justify-content: space-between;
  margin-bottom: 5%;
}

.button {
  width: 200px;
  height: 80px;
  border-radius: 5px;
  display: flex;
  flex-direction: row;
  align-items: center;
  justify-content: center;
  border: 1px #2e1f1f solid;
  background: #cad0d6;
}
</style>
```

### 6.7.3 home页面

```
<template>
  <div>
    <div>
      <h2>{{title}}</h2>
    </div>
  </div>
</template>
<script>
export default {
  data() {
    return {
      title: "主页面",
    };
  },
};
</script>

```

### 6.7.4 user页面

```
<template>
  <div>
    <div>
      <h2>{{title}}</h2>
    </div>
  </div>
</template>
<script>
export default {
  data() {
    return {
      title: "用户页面",
    };
  },
};
</script>

```

### 6.7.5 product页面

```
<template>
  <div>
    <div>
      <h2>{{title}}</h2>
    </div>
  </div>
</template>
<script>
export default {
  data() {
    return {
      title: "产品页面",
    };
  },
};
</script>

```

## 6.8 路由进阶

### 6.8.1 配置选项 

#### 6.8.1.1 路由模式 

​		路由的 history 模式利用 history.pushState 的 API 来完成 URL 跳转而无须重新加载页面。 

```
export default new Router(
	{ 
		mode: 'history', 
		routes: [...] 
	}) 
```

​		当你使用 history 模式时，URL 就像正常的 url，例如 http://yoursite.com/user/id

#### 6.8.1.2 命名路由  

​		通过一个名称来标识一个路由显得更方便。 

```
export default new Router(
	{ routes: [     
			{ path: '/user/:userId',
		 	  name: 'user',
		  	  component: User } 
		  ] 
	}) 
```

```
<router-link :to="{ name: 'user', params: { userId: 123 }}">User</router-link> 
```

#### 6.8.1.1 alias 

```
export default new Router(
	{   
		routes: [
					{
						path: '/user',
						name: 'user',
						alias:’/u’
						component: User     
					}   
				] 
	}) 
```

#### 6.8.1.1 命名视图

同时同级展示多个视图，而不是嵌套展示。



### 6.8.2 导航守卫

​		在开发过程经常会遇到譬如在没有登录时点击页面内容，提醒用户登录，跳转到登录页 面的需求等等；vue-router 提供了导航守卫主要用来通过跳转或者取消的方式守卫导航。 

#### 6.8.2.1 全局守卫 

1，全局前置守卫 

使用 router.beforeEach 注册一个全局前置守卫。

```
router.beforeEach((to, from, next) => {   
	// ... 
}) 
```

- to: Route: 即将要进入的目标 路由对象； 
- from: Route: 当前导航正要离开的路由； 
- next: Function: 一定要调用该方法来 resolve 这个钩子；



next解释：

- next(): 进行管道中的下一个钩子。

- next(false): 中断当前的导航。

- next('/') 或者 next({ path: '/' }): 跳转到一个不同的地址。

- next(error): (2.4.0+) 如果传入 next 的参数是一个 Error 实例，则导航会被终止且该错误会 被传递给 router.onError() 注册过的回调。 

#### 6.8.2.2 组件守卫 

```
beforeRouteEnter (to, from, next) {     
	// 在渲染该组件的对应路由被 confirm 前调用     
	// 不能获取组件实例 `this`     
	// 因为当守卫执行前，组件实例还没被创建 
}, 
beforeRouteUpdate (to, from, next) {     
	// 在当前路由改变，但是该组件被复用时调用     
	// 举例来说，对于一个带有动态参数的路径 /foo/:id，在 /foo/1 和 /foo/2 之间跳转 的时候，     
	// 由于会渲染同样的 Foo 组件，因此组件实例会被复用。而这个钩子就会在这个情况 下被调用。     
	// 可以访问组件实例 `this` 
}, 
beforeRouteLeave (to, from, next) {     
	// 导航离开该组件的对应路由时调用     
	// 可以访问组件实例 `this` 
}
```

#### 6.8.2.3 路由独享守卫 

```
export default new Router({   
	routes: [     
		       {    path: '/foo',       
			        component: Foo,       
			        beforeEnter: (to, from, next) => {         
					   // ...       
					}     
				}   
			]
	}) 
```

#### 6.8.2.4 导航解析流程 

- 导航被触发
- 在失活的组件里调用离开守卫
- 调用全局的 beforeEach 守卫
- 在重用的组件里调用 beforeRouteUpdate 守卫
- 在路由配置里调用 beforeEnter
- 解析异步路由组件
- 在被激活的组件里调用 beforeRouteEnter
- 调用全局的 beforeResolve 守卫 
- 导航被确认
- 调用全局的 afterEach 钩子
- 触发 DOM 更新
- 用创建好的实例调用 beforeRouteEnter 守卫中传给 next 的回调函数。



## 6.9 面试题

- vue-router 是什么？有哪些组件？
- active-class 是哪个组件的属性？它的作用是什么？
- 怎么定义 vue-router 的动态路由？怎么获取传过来的值？
- vue-router 有哪几种导航钩子？
- route 和 $router 的区别是什么？ 