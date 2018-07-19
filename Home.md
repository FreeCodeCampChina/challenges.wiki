欢迎参与翻译志愿者计划，一边学编程、一边练英文、还能帮到人、何乐而不为。

## 翻译规范：
1、简单词汇、原样输出，例如：freecodecamp、web、true、false

2、复杂词汇、重点翻译，例如：portfolio、palindrome

3、如果遇到拿捏不准的专业术语，一切以 [MDN](https://developer.mozilla.org/zh-CN/docs/Web) 为准。

4、中文与英文、中文与数字间须用空格隔开（参考[盘古](https://github.com/vinta/pangu.js)）

5、中英文各自选择对应的标点符号（如括号内中英文混用，应用中文括号）

6、简洁短小、避免冗长，例如：

我们的算法挑战将会教会你用程序员的方式去思考问题（冗长）

我们的算法挑战教你用程序员的思维去思考问题（简洁）

6、语句通顺、阅读顺畅，例如：

回文就是一个字符串正反读起来一模一样，如果字符串忽略标点符号、大小写和空格的话（绕口）

如果一个字符串忽略标点符号、大小写和空格，正反读起来一模一样，那么它就是回文（流畅）

## 翻译流程
1、fork （点击右上角 Fork 按钮，Fork 此仓库到你的个人仓库）

2、clone（ git clone 你的个人仓库到本地）

3、translate （本地花费时间最多的地方）

4、git add .  (添加文件到暂存区) 

4、git commit -m 'translate' (提交修改到本地仓库) 

5、git push (推送本地仓库到远程 GitHub 仓库) 

6、pull request (在自己的GitHub 仓库中 New Pull Request)

提示：如果你对上面的流程仍旧不熟悉，请先熟悉 Git，详情请传送：[廖雪峰 Git 教程](https://www.liaoxuefeng.com/wiki/0013739516305929606dd18361248578c67b8067c8c017b000)

## 翻译示例
1、只翻译 description 和 tests。

2、title 和 files 中的注释部分无需翻译。
```
"title": "Say Hello to HTML Elements",
"description": [
  "欢迎来到 FreeCodeCamp 的第一个编码挑战: HTML",
  "整个课程的设计围绕两个原则：所见即所得、循序渐进。",
  "界面简洁直观，左边是课程区、中间是编辑区和控制台、右边是显示区。",
  "HTML是英文Hyper Text Markup Language(超文本标记语言)的缩写。",
  "你看到<code>&#60;h1&#62;Hello&#60;/h1&#62;</code>了吗? ",
  "<code>h1</code>就是一个HTML<code>元素</code>，<code>h1</code>是<code>header1</code>的简写，意思是一级标题。",
  "大部分元素都有一个<code>开始标记</code>和一个<code>结束标记</code>。",
  "开始标记像这样：<code>&#60;h1&#62;</code>",
  "结束标记像这样：<code>&#60;/h1&#62;</code>",
  "开始标记和结束标记的唯一区别就是结束标记多了一个<code>/</code>。",
  "每个挑战都有测试，当你写完代码后可以点击<code>Run tests</code>，如果代码通过测试，将会弹出成功窗口，你就可以提交你的代码并顺利进入下一个挑战。",
  "如果你点击<code>Run tests</code>后没反应，说明测试没通过，用鼠标拖动课程区的滚动条到最下面，可以看到你没有通过测试的详细原因。",
  "<hr>",
  "任务：请更改<code>h1</code>标签中的Hello为Hello World，然后点击<code>Run tests</code>。"
],
"tests": [
  {
    "text": "你的 <code>h1</code> 元素应该包含文本 \"Hello World\".",
    "testString": "assert.isTrue((/hello(\\s)+world/gi).test($('h1').text()), '你的 <code>h1</code> 元素应该包含文本 \"Hello World\".');"
  }
]
```

## 翻译手册
领取原则：请先仔细阅读对应章节的 json 文件，根据自己的兴趣和能力酌情领取。

如何领取：点击 [我要上英雄榜](https://github.com/FreeCodeCampChina/challenges/wiki/Home/_edit) ，在 Wiki 中找到英雄榜，按照 MarkDown 的格式签上你的大名。

对比翻译：光看 json 文件很容易眼花，建议对比英文在线课程来翻译，这样会轻松许多，我们都是这么干的。 ^_^

进度更新：有些章节内容很长，任务分解很重要，坚持每天翻译一部分，Pull request 后记得在英雄榜中更新你的进度。

## 英雄榜
| 课程             | 章节          | 对比         | 翻译        | 进度          |
| :------------- | :------------- | :------------- |:------------- | :------------- |
| 响应式网页设计|[HTML 基础](https://github.com/freecodecampchina/challenges/blob/translate/01-responsive-web-design/basic-html-and-html5.json)|[在线课程](https://learn.freecodecamp.org/responsive-web-design/basic-html-and-html5)|[胡落阳](https://github.com/huluoyang)| 30% |
| 响应式网页设计|[CSS 基础](https://github.com/freecodecampchina/challenges/blob/translate/01-responsive-web-design/basic-css.json)|[在线课程](https://learn.freecodecamp.org/responsive-web-design/basic-css)|[吴泽晴](https://github.com/silentsvv)| 0% |
| 响应式网页设计|[视觉设计](https://github.com/freecodecampchina/challenges/blob/translate/01-responsive-web-design/applied-visual-design.json)|[在线课程](https://learn.freecodecamp.org/responsive-web-design/applied-visual-design)|[ZhichengChen](https://github.com/ZhichengChen) | 0% |
| 响应式网页设计|[辅助功能](https://github.com/freecodecampchina/challenges/blob/translate/01-responsive-web-design/applied-accessibility.json)|[在线课程](https://learn.freecodecamp.org/responsive-web-design/applied-accessibility)|[Yexinlei](https://github.com/xinleiye)| 0% |
| 响应式网页设计|[设计原则](https://github.com/freecodecampchina/challenges/blob/translate/01-responsive-web-design/responsive-web-design-principles.json)|[在线课程](https://learn.freecodecamp.org/responsive-web-design/responsive-web-design-principles)|[灿灿](https://github.com/rainpure) | 0% |
| 响应式网页设计|[弹性盒子](https://github.com/freecodecampchina/challenges/blob/translate/01-responsive-web-design/css-flexbox.json)|[在线课程](https://learn.freecodecamp.org/responsive-web-design/css-flexbox)|[ssshooter](https://github.com/ssshooter) | 0% |
| 响应式网页设计|[网格](https://github.com/freecodecampchina/challenges/blob/translate/01-responsive-web-design/css-grid.json)|[在线课程](https://learn.freecodecamp.org/responsive-web-design/css-grid)|[练智雯](https://github.com/LynnLian) | 0% |
| 响应式网页设计|[项目实战](https://github.com/freecodecampchina/challenges/blob/translate/01-responsive-web-design/responsive-web-design-projects.json)|[在线课程](https://learn.freecodecamp.org/responsive-web-design/responsive-web-design-projects)|[XERO75](https://github.com/XERO75) | 20% |
| 算法和数据结构|[js 基础](https://github.com/freecodecampchina/challenges/blob/translate/02-javascript-algorithms-and-data-structures/basic-javascript.json)|[在线课程](https://learn.freecodecamp.org/javascript-algorithms-and-data-structures/basic-javascript)|[伍裕平](https://github.com/fs523577192)| 5% |
| 算法和数据结构|[es6](https://github.com/freecodecampchina/challenges/blob/translate/02-javascript-algorithms-and-data-structures/es6.json)|[在线课程](https://learn.freecodecamp.org/javascript-algorithms-and-data-structures/es6)|[书香墨剑](https://github.com/demongodYY) | 8% |
| 算法和数据结构|[正则表达式](https://github.com/freecodecampchina/challenges/blob/translate/02-javascript-algorithms-and-data-structures/regular-expressions.json)|[在线课程](https://learn.freecodecamp.org/javascript-algorithms-and-data-structures/regular-expressions)|[赵廷瑞](https://github.com/Robin-zero) | 20% |
| 算法和数据结构|[调试](https://github.com/freecodecampchina/challenges/blob/translate/02-javascript-algorithms-and-data-structures/debugging.json)|[在线课程](https://learn.freecodecamp.org/javascript-algorithms-and-data-structures/debugging)|[Micheal_Y](https://github.com/ivanberry) | 0% |
| 算法和数据结构|[数据结构基础](https://github.com/freecodecampchina/challenges/blob/translate/02-javascript-algorithms-and-data-structures/basic-data-structures.json)|[在线课程](https://learn.freecodecamp.org/javascript-algorithms-and-data-structures/basic-data-structures)|[YanLIU0822](https://github.com/YanLIU0822)| 0% |
| 算法和数据结构|[算法基础](https://github.com/freecodecampchina/challenges/blob/translate/02-javascript-algorithms-and-data-structures/basic-algorithm-scripting.json)|[在线课程](https://learn.freecodecamp.org/javascript-algorithms-and-data-structures/basic-algorithm-scripting)|[伍裕平](https://github.com/fs523577192)| 40% |
| 算法和数据结构|[面向对象编程](https://github.com/freecodecampchina/challenges/blob/translate/02-javascript-algorithms-and-data-structures/object-oriented-programming.json)|[在线课程](https://learn.freecodecamp.org/javascript-algorithms-and-data-structures/object-oriented-programming/create-a-basic-javascript-object)|[傅小罗](https://github.com/XiaoLuo01)| 0% |
| 算法和数据结构|[函数式编程](https://github.com/freecodecampchina/challenges/blob/translate/02-javascript-algorithms-and-data-structures/functional-programming.json)|[在线课程](https://learn.freecodecamp.org/javascript-algorithms-and-data-structures/functional-programming)|[gong12339](https://github.com/gong12339)| 0% |
| 算法和数据结构|[中级算法](https://github.com/freecodecampchina/challenges/blob/translate/02-javascript-algorithms-and-data-structures/intermediate-algorithm-scripting.json)|[在线课程](https://learn.freecodecamp.org/javascript-algorithms-and-data-structures/intermediate-algorithm-scripting)|[gong12339](https://github.com/gong12339)| 0% |
| 算法和数据结构|[项目实战](https://github.com/freecodecampchina/challenges/blob/translate/02-javascript-algorithms-and-data-structures/javascript-algorithms-and-data-structures-projects.json)|[在线课程](https://learn.freecodecamp.org/javascript-algorithms-and-data-structures/javascript-algorithms-and-data-structures-projects)|[gong12339](https://github.com/gong12339) | 0% |
| 前端库和框架|[Bootstrap](https://github.com/freecodecampchina/challenges/blob/translate/03-front-end-libraries/bootstrap.json)|[在线课程](https://learn.freecodecamp.org/front-end-libraries/bootstrap)|[暗释](https://github.com/thewindsword) | 20% |
| 前端库和框架|[jQuery](https://github.com/freecodecampchina/challenges/blob/translate/03-front-end-libraries/jquery.json)|[在线课程](https://learn.freecodecamp.org/front-end-libraries/jquery)]|[暗释](https://github.com/thewindsword) | 0% |
| 前端库和框架|[Sass](https://github.com/freecodecampchina/challenges/blob/translate/03-front-end-libraries/sass.json)|[在线课程](https://learn.freecodecamp.org/front-end-libraries/sass)|[汤伟](https://github.com/biglemontree) | 0% |
| 前端库和框架|[React](https://github.com/freecodecampchina/challenges/blob/translate/03-front-end-libraries/react.json)|[在线课程](https://learn.freecodecamp.org/front-end-libraries/react)|[赵廷瑞](https://github.com/Robin-zero) | 0% |
| 前端库和框架|[Redux](https://github.com/freecodecampchina/challenges/blob/translate/03-front-end-libraries/redux.json)|[在线课程](https://learn.freecodecamp.org/front-end-libraries/redux)|[赵廷瑞](https://github.com/Robin-zero) | 0% |
| 前端库和框架|[React 和 Redux](https://github.com/freecodecampchina/challenges/blob/translate/03-front-end-libraries/react-and-redux.json)|[在线课程](https://learn.freecodecamp.org/front-end-libraries/react-and-redux)|[赵廷瑞](https://github.com/Robin-zero) | 0% |
| 前端库和框架|[项目实战](https://github.com/freecodecampchina/challenges/blob/translate/05-apis-and-microservices/managing-packages-with-npm.json)|[在线课程](https://learn.freecodecamp.org/front-end-libraries/front-end-libraries-projects)|[魏朝欣](https://github.com/Samhanx) | 0% |
| 数据可视化|[D3](https://github.com/freecodecampchina/challenges/blob/translate/04-data-visualization/data-visualization-with-d3.json)|[在线课程](https://learn.freecodecamp.org/data-visualization/data-visualization-with-d3)|[叶昕祎](https://github.com/mercy811) | 0% |
| 数据可视化|[Ajax](https://github.com/freecodecampchina/challenges/blob/translate/04-data-visualization/json-apis-and-ajax.json)|[在线课程](https://learn.freecodecamp.org/data-visualization/json-apis-and-ajax)|[XERO75](https://github.com/XERO75) | 0% |  |  |
| 数据可视化|[实战](https://github.com/freecodecampchina/challenges/blob/translate/04-data-visualization/data-visualization-projects.json)|[在线课程](https://learn.freecodecamp.org/data-visualization/data-visualization-projects)|[魏朝欣](https://github.com/Samhanx) | 0% |
| API和微服务|[NPM](https://github.com/freecodecampchina/challenges/blob/translate/05-apis-and-microservices/managing-packages-with-npm.json)|[在线课程](https://learn.freecodecamp.org/apis-and-microservices/managing-packages-with-npm)|[明明](https://github.com/ifyour)| 60% |
| API和微服务|[Node 和 Express](https://github.com/freecodecampchina/challenges/blob/translate/05-apis-and-microservices/basic-node-and-express.json)|[在线课程](https://learn.freecodecamp.org/apis-and-microservices/basic-node-and-express)|[明明](https://github.com/ifyour)| 0% |
| API和微服务|[Mongodb 和 Mongoose](https://github.com/freecodecampchina/challenges/blob/translate/05-apis-and-microservices/mongodb-and-mongoose.json)|[在线课程](https://learn.freecodecamp.org/apis-and-microservices/mongodb-and-mongoose)|[明明](https://github.com/ifyour)| 0% |
| API和微服务|[项目实战](https://github.com/freecodecampchina/challenges/blob/translate/05-apis-and-microservices/apis-and-microservices-projects.json)|[在线课程](https://learn.freecodecamp.org/apis-and-microservices/apis-and-microservices-projects)|[明明](https://github.com/ifyour)| 0% |
| 信息安全和质量保证|[Helmet](https://github.com/freecodecampchina/challenges/blob/translate/06-information-security-and-quality-assurance/helmetjs.json)|[在线课程](https://learn.freecodecamp.org/information-security-and-quality-assurance/information-security-with-helmetjs)|[刘满霆](https://github.com/stanleyyylau) | 0% |
| 信息安全和质量保证|[Chai](https://github.com/freecodecampchina/challenges/blob/translate/06-information-security-and-quality-assurance/testing-with-chai.json)|[在线课程](https://learn.freecodecamp.org/information-security-and-quality-assurance/quality-assurance-and-testing-with-chai)|[刘满霆](https://github.com/stanleyyylau) | 0% |
| 信息安全和质量保证|[高级工具](https://github.com/freecodecampchina/challenges/blob/06-information-security-and-quality-assurance/advanced-express-tools.json)|[在线课程](https://learn.freecodecamp.org/information-security-and-quality-assurance/advanced-node-and-express)|[刘满霆](https://github.com/stanleyyylau) | 0% |
| 信息安全和质量保证|[项目实战](https://github.com/freecodecampchina/challenges/blob/translate/06-information-security-and-quality-assurance/quality-assurance-and-information-security-projects.json)|[在线课程](https://learn.freecodecamp.org/information-security-and-quality-assurance/information-security-and-quality-assurance-projects)|[刘满霆](https://github.com/stanleyyylau) | 0% |
| 面试前期准备|[算法](https://github.com/freecodecampchina/challenges/blob/translate/08-coding-interview-prep/algorithms.json)|[在线课程](https://learn.freecodecamp.org/coding-interview-prep/algorithms)|[Lee李杰](https://github.com/leejay1992) | 0% |
| 面试前期准备|[数据结构](https://github.com/freecodecampchina/challenges/blob/translate/08-coding-interview-prep/data-structures.json)|[在线课程](https://learn.freecodecamp.org/coding-interview-prep/data-structures)|[暗释](https://github.com/thewindsword) | 0% |
| 面试前期准备|[私人项目](https://github.com/freecodecampchina/challenges/blob/translate/08-coding-interview-prep/take-home-projects.json)|[在线课程](https://learn.freecodecamp.org/coding-interview-prep/take-home-projects)|[刘满霆](https://github.com/stanleyyylau) | 0% |
| 面试前期准备|[罗塞塔](https://github.com/freecodecampchina/challenges/blob/translate/08-coding-interview-prep/rosetta-code.json)|[在线课程](https://learn.freecodecamp.org/coding-interview-prep/rosetta-code)|[韩亦乐](https://github.com/hylerrix)| 0% |
| 面试前期准备|[欧拉计划](https://github.com/freecodecampchina/challenges/blob/translate/08-coding-interview-prep/project-euler.json)|[在线课程](https://learn.freecodecamp.org/coding-interview-prep/project-euler)|[韩亦乐](https://github.com/hylerrix)| 0% |
| 面试前期准备|[欧拉计划指南](https://github.com/freecodecampchina/challenges/blob/translate/08-coding-interview-prep/project-euler-guide.md)||[韩亦乐](https://github.com/hylerrix)| 0% |