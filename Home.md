欢迎参与翻译志愿者计划，一边学编程、一边练英文、还能帮到人、何乐而不为。

## 翻译规范：
* 简单词汇、原样输出，例如：freecodecamp、web、true、false

* 复杂词汇、重点翻译，例如：portfolio、palindrome

* 如果遇到拿捏不准的专业术语，一切以 [MDN](https://developer.mozilla.org/zh-CN/docs/Web) 为准。

* 中文与英文、中文与数字间须用空格隔开（参考[盘古之白](https://github.com/vinta/pangu.js)）

* 中英文各自选择对应的标点符号（如括号内中英文混用，应用中文括号）

* 简洁短小、避免冗长，例如：

  ~~我们的算法挑战将会教会你用程序员的方式去思考问题~~

  我们的算法挑战教你用程序员的思维去思考问题

* 语句通顺、阅读顺畅，例如：

  ~~回文就是一个字符串正反读起来一模一样，如果字符串忽略标点符号、大小写和空格的话。~~

  如果一个字符串忽略标点符号、大小写和空格，正反读起来一模一样，那么它就是回文。

## 翻译流程
* `fork`（点击右上角 Fork 按钮，Fork 此仓库到你的个人仓库）

* `clone`（克隆你的个人仓库到本地）

* `git remote add upstream https://github.com/freeCodeCampChina/challenges.git`（关联上游仓库）

* `git pull --rebase upstream translate`（拉取上游仓库到本地仓库，保持文件一致。）

* `translate`（本地花费时间最多的地方）

* `git add .`（添加文件到暂存区）

* `git commit -m 'translate'`（提交修改到本地仓库）

* `git push`（推送本地仓库到远程 GitHub 仓库）

* `pull request`（在自己的 GitHub 仓库中 New Pull Request）

  提示：如果你对上面的流程仍旧不熟悉，请先熟悉 Git，详情请传送：[廖雪峰 Git 教程](https://www.liaoxuefeng.com/wiki/0013739516305929606dd18361248578c67b8067c8c017b000)

## 翻译示例
* description、tests 和 contents 中的注释部分必须翻译。

* 每个章节对应的文档部分必须翻译。

* name 和 title 部分不要翻译。
```
"description": [
  "欢迎来到 freeCodeCamp 的 HTML 编码挑战，这些挑战将会帮助你逐步掌握 Web 开发。",
  "HTML 是英文 Hyper Text Markup Language（超文本标记语言）的缩写。首先，使用 HTML 来制作一个简单的网页，你可以直接在本网页内置的代码编辑器中编辑代码。"
  "你看到代码编辑器中的 <code>&#60;h1&#62;Hello&#60;/h1&#62;</code> 了吗? 那就是一个 HTML 标签。",
  "大部分 HTML 标签都有一个 <code>开始标记</code> 和一个 <code>结束标记</code>。",
  "开始标记像这样：<code>&#60;h1&#62;</code>",
  "结束标记像这样：<code>&#60;/h1&#62;</code>",
  "开始标记和结束标记的唯一区别就是结束标记多了一个 <code>/</code>。",
  "每个挑战都有测试，任何时候点击<strong>运行测试</strong>按钮就可以运行测试。如果代码通过测试，将会弹出一个窗口，你就可以提交你的代码并顺利进入下一个挑战。",
  "<hr>",
  "请把 <code>h1</code> 标签的内容改为：<code>Hello World</code>。"
],
"tests": [
  {
    "text": "<code>h1</code> 标签的内容应该为：<code>Hello World</code>。",
    "testString": "assert.isTrue((/hello(\\s)+world/gi).test($('h1').text()), '<code>h1</code> 标签的内容应该为：<code>Hello World</code>。');"
  }
]
```

## 翻译手册
领取前提：请先在英雄榜中找到你感兴趣的章节，然后去浏览章节对应的在线课程页面。

领取原则：为了保证翻译质量和翻译进度，每人最多只能领取2个章节，等翻译完后才能继续领取。

如何领取：点击 [我要上英雄榜](https://github.com/FreeCodeCampChina/challenges/wiki/Home/_edit) ，在 Wiki 中找到英雄榜，按照 MarkDown 的格式签上你的大名。

对比翻译：光看 json 文件很容易眼花，建议对比英文在线课程来翻译，这样会轻松许多。

进度更新：任务分解很重要，坚持每天翻译一部分，Pull request 后记得在英雄榜中更新你的进度。

## 英雄榜
| 课程            | 章节           | 目录           |  对比         | 翻译            | 进度           |
| :------------- | :------------- | :------------- |:------------- | :------------- | :------------- |
| 响应式网页设计|[HTML 基础](https://github.com/freecodecampchina/challenges/blob/translate/01-responsive-web-design/basic-html-and-html5.json)| [文档](https://github.com/freecodecampchina/challenges/blob/translate/01-responsive-web-design/basic-html-and-html5.md)|[在线课程](https://learn.freecodecamp.org/responsive-web-design/basic-html-and-html5)|[胡落阳](https://github.com/huluoyang)| 12/27 |
| 响应式网页设计|[CSS 基础](https://github.com/freecodecampchina/challenges/blob/translate/01-responsive-web-design/basic-css.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/01-responsive-web-design/basic-css.md)|[在线课程](https://learn.freecodecamp.org/responsive-web-design/basic-css)|[吴泽晴](https://github.com/silentsvv)| 6/43 |
| 响应式网页设计|[视觉设计](https://github.com/freecodecampchina/challenges/blob/translate/01-responsive-web-design/applied-visual-design.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/01-responsive-web-design/applied-visual-design.md)|[在线课程](https://learn.freecodecamp.org/responsive-web-design/applied-visual-design)|[陈志成](https://github.com/ZhichengChen) | 0/52 |
| 响应式网页设计|[应用无障碍](https://github.com/freecodecampchina/challenges/blob/translate/01-responsive-web-design/applied-accessibility.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/01-responsive-web-design/applied-accessibility.md)|[在线课程](https://learn.freecodecamp.org/responsive-web-design/applied-accessibility)|[叶新雷](https://github.com/xinleiye)| 1/22 |
| 响应式网页设计|[设计原则](https://github.com/freecodecampchina/challenges/blob/translate/01-responsive-web-design/responsive-web-design-principles.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/01-responsive-web-design/responsive-web-design-principles.md)|[在线课程](https://learn.freecodecamp.org/responsive-web-design/responsive-web-design-principles)|[灿灿](https://github.com/rainpure) | 4/4 |
| 响应式网页设计|[弹性盒子](https://github.com/freecodecampchina/challenges/blob/translate/01-responsive-web-design/css-flexbox.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/01-responsive-web-design/css-flexbox.md)|[在线课程](https://learn.freecodecamp.org/responsive-web-design/css-flexbox)|[射手](https://github.com/ssshooter) | 17/17 |
| 响应式网页设计|[网格](https://github.com/freecodecampchina/challenges/blob/translate/01-responsive-web-design/css-grid.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/01-responsive-web-design/css-grid.md)|[在线课程](https://learn.freecodecamp.org/responsive-web-design/css-grid)|[练智雯](https://github.com/LynnLian) | 2/22 |
| 响应式网页设计|[项目实战](https://github.com/freecodecampchina/challenges/blob/translate/01-responsive-web-design/responsive-web-design-projects.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/01-responsive-web-design/responsive-web-design-projects.md)|[在线课程](https://learn.freecodecamp.org/responsive-web-design/responsive-web-design-projects)|[赖绍良](https://github.com/XERO75) | 2/5 |
| 算法和数据结构|[JavaScript 基础](https://github.com/freecodecampchina/challenges/blob/translate/02-javascript-algorithms-and-data-structures/basic-javascript.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/02-javascript-algorithms-and-data-structures/basic-javascript.md)|[在线课程](https://learn.freecodecamp.org/javascript-algorithms-and-data-structures/basic-javascript)|[刘颜](https://github.com/YanLIU0822) [伍裕平](https://github.com/fs523577192)| 1/107 |
| 算法和数据结构|[ES6](https://github.com/freecodecampchina/challenges/blob/translate/02-javascript-algorithms-and-data-structures/es6.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/02-javascript-algorithms-and-data-structures/es6.md)|[在线课程](https://learn.freecodecamp.org/javascript-algorithms-and-data-structures/es6)|[书香墨剑](https://github.com/demongodYY) | 2/26 |
| 算法和数据结构|[正则表达式](https://github.com/freecodecampchina/challenges/blob/translate/02-javascript-algorithms-and-data-structures/regular-expressions.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/02-javascript-algorithms-and-data-structures/regular-expressions.md)|[在线课程](https://learn.freecodecamp.org/javascript-algorithms-and-data-structures/regular-expressions)|[赵廷瑞](https://github.com/Robin-zero) | 32/32 |
| 算法和数据结构|[调试](https://github.com/freecodecampchina/challenges/blob/translate/02-javascript-algorithms-and-data-structures/debugging.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/02-javascript-algorithms-and-data-structures/debugging.md)|[在线课程](https://learn.freecodecamp.org/javascript-algorithms-and-data-structures/debugging)|[Micheal_Y](https://github.com/ivanberry) | 0/12 |
| 算法和数据结构|[数据结构基础](https://github.com/freecodecampchina/challenges/blob/translate/02-javascript-algorithms-and-data-structures/basic-data-structures.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/02-javascript-algorithms-and-data-structures/basic-data-structures.md)|[在线课程](https://learn.freecodecamp.org/javascript-algorithms-and-data-structures/basic-data-structures)|[伍裕平](https://github.com/fs523577192)| 12/20 |
| 算法和数据结构|[算法基础](https://github.com/freecodecampchina/challenges/blob/translate/02-javascript-algorithms-and-data-structures/basic-algorithm-scripting.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/02-javascript-algorithms-and-data-structures/basic-algorithm-scripting.md)|[在线课程](https://learn.freecodecamp.org/javascript-algorithms-and-data-structures/basic-algorithm-scripting)|[伍裕平](https://github.com/fs523577192)| 16/16 |
| 算法和数据结构|[面向对象编程](https://github.com/freecodecampchina/challenges/blob/translate/02-javascript-algorithms-and-data-structures/object-oriented-programming.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/02-javascript-algorithms-and-data-structures/object-oriented-programming.md)|[在线课程](https://learn.freecodecamp.org/javascript-algorithms-and-data-structures/object-oriented-programming/create-a-basic-javascript-object)|[傅小罗](https://github.com/XiaoLuo01)| 10/26 |
| 算法和数据结构|[函数式编程](https://github.com/freecodecampchina/challenges/blob/translate/02-javascript-algorithms-and-data-structures/functional-programming.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/02-javascript-algorithms-and-data-structures/functional-programming.md)|[在线课程](https://learn.freecodecamp.org/javascript-algorithms-and-data-structures/functional-programming)|[gong12339](https://github.com/gong12339)| 0/23 |
| 算法和数据结构|[中级算法](https://github.com/freecodecampchina/challenges/blob/translate/02-javascript-algorithms-and-data-structures/intermediate-algorithm-scripting.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/02-javascript-algorithms-and-data-structures/intermediate-algorithm-scripting.md)|[在线课程](https://learn.freecodecamp.org/javascript-algorithms-and-data-structures/intermediate-algorithm-scripting)|[S1ngS1ng](https://github.com/S1ngS1ng)| 0/21 |
| 算法和数据结构|[项目实战](https://github.com/freecodecampchina/challenges/blob/translate/02-javascript-algorithms-and-data-structures/javascript-algorithms-and-data-structures-projects.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/02-javascript-algorithms-and-data-structures/javascript-algorithms-and-data-structures-projects.md)|[在线课程](https://learn.freecodecamp.org/javascript-algorithms-and-data-structures/javascript-algorithms-and-data-structures-projects)| [练智雯](https://github.com/LynnLian)| 2/5 |
| 前端库和框架|[Bootstrap](https://github.com/freecodecampchina/challenges/blob/translate/03-front-end-libraries/bootstrap.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/03-front-end-libraries/bootstrap.md)|[在线课程](https://learn.freecodecamp.org/front-end-libraries/bootstrap)|[暗释](https://github.com/thewindsword) | 11/31 |
| 前端库和框架|[jQuery](https://github.com/freecodecampchina/challenges/blob/translate/03-front-end-libraries/jquery.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/03-front-end-libraries/jquery.md)|[在线课程](https://learn.freecodecamp.org/front-end-libraries/jquery)|[暗释](https://github.com/thewindsword) | 0/18 |
| 前端库和框架|[Sass](https://github.com/freecodecampchina/challenges/blob/translate/03-front-end-libraries/sass.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/03-front-end-libraries/sass.md)|[在线课程](https://learn.freecodecamp.org/front-end-libraries/sass)|[汤伟](https://github.com/biglemontree) | 0/9 |
| 前端库和框架|[React](https://github.com/freecodecampchina/challenges/blob/translate/03-front-end-libraries/react.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/03-front-end-libraries/react.md)|[在线课程](https://learn.freecodecamp.org/front-end-libraries/react)|[赵廷瑞](https://github.com/Robin-zero) | 0/48 |
| 前端库和框架|[Redux](https://github.com/freecodecampchina/challenges/blob/translate/03-front-end-libraries/redux.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/03-front-end-libraries/redux.md)|[在线课程](https://learn.freecodecamp.org/front-end-libraries/redux)|[董凯旋](https://github.com/sameer1994kiki) | 0/17 |
| 前端库和框架|[React 和 Redux](https://github.com/freecodecampchina/challenges/blob/translate/03-front-end-libraries/react-and-redux.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/03-front-end-libraries/react-and-redux.md)|[在线课程](https://learn.freecodecamp.org/front-end-libraries/react-and-redux)|[崔苹苹](https://github.com/Hectlles) | 0/10 |
| 前端库和框架|[项目实战](https://github.com/freecodecampchina/challenges/blob/translate/05-apis-and-microservices/managing-packages-with-npm.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/05-apis-and-microservices/managing-packages-with-npm.md)|[在线课程](https://learn.freecodecamp.org/front-end-libraries/front-end-libraries-projects)|[魏朝欣](https://github.com/Samhanx) | 0/5 |
| 数据可视化|[D3](https://github.com/freecodecampchina/challenges/blob/translate/04-data-visualization/data-visualization-with-d3.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/04-data-visualization/data-visualization-with-d3.md)|[在线课程](https://learn.freecodecamp.org/data-visualization/data-visualization-with-d3)|[叶昕祎](https://github.com/mercy811) | 0/29 |
| 数据可视化|[Ajax](https://github.com/freecodecampchina/challenges/blob/translate/04-data-visualization/json-apis-and-ajax.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/04-data-visualization/json-apis-and-ajax.md)|[在线课程](https://learn.freecodecamp.org/data-visualization/json-apis-and-ajax)|[赖绍良](https://github.com/XERO75) | 0/9 |
| 数据可视化|[实战](https://github.com/freecodecampchina/challenges/blob/translate/04-data-visualization/data-visualization-projects.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/04-data-visualization/data-visualization-projects.md)|[在线课程](https://learn.freecodecamp.org/data-visualization/data-visualization-projects)|[魏朝欣](https://github.com/Samhanx) | 0/5 |
| API 和 微服务|[NPM](https://github.com/freecodecampchina/challenges/blob/translate/05-apis-and-microservices/managing-packages-with-npm.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/05-apis-and-microservices/managing-packages-with-npm.md)|[在线课程](https://learn.freecodecamp.org/apis-and-microservices/managing-packages-with-npm)|[明明](https://github.com/ifyour)| 10/10 |
| API 和 微服务|[Node 和 Express 基础](https://github.com/freecodecampchina/challenges/blob/translate/05-apis-and-microservices/basic-node-and-express.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/05-apis-and-microservices/basic-node-and-express.md)|[在线课程](https://learn.freecodecamp.org/apis-and-microservices/basic-node-and-express)|[明明](https://github.com/ifyour)| 0/12 |
| API 和 微服务|[MongoDB 和 Mongoose](https://github.com/freecodecampchina/challenges/blob/translate/05-apis-and-microservices/mongodb-and-mongoose.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/05-apis-and-microservices/mongodb-and-mongoose.md)|[在线课程](https://learn.freecodecamp.org/apis-and-microservices/mongodb-and-mongoose)|[姜姜](https://github.com/jiangyuzhen)| 0/12 |
| API 和 微服务|[项目实战](https://github.com/freecodecampchina/challenges/blob/translate/05-apis-and-microservices/apis-and-microservices-projects.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/05-apis-and-microservices/apis-and-microservices-projects.md)|[在线课程](https://learn.freecodecamp.org/apis-and-microservices/apis-and-microservices-projects)|[姜姜](https://github.com/jiangyuzhen)| 0/5 |
| 信息安全和质量保证|[Helmet](https://github.com/freecodecampchina/challenges/blob/translate/06-information-security-and-quality-assurance/information-security-with-helmetjs.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/06-information-security-and-quality-assurance/information-security-with-helmetjs.md)|[在线课程](https://learn.freecodecamp.org/information-security-and-quality-assurance/information-security-with-helmetjs)|[刘满霆](https://github.com/stanleyyylau) | 3/14 |
| 信息安全和质量保证|[Chai](https://github.com/freecodecampchina/challenges/blob/translate/06-information-security-and-quality-assurance/quality-assurance-and-testing-with-chai.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/06-information-security-and-quality-assurance/quality-assurance-and-testing-with-chai.md)|[在线课程](https://learn.freecodecamp.org/information-security-and-quality-assurance/quality-assurance-and-testing-with-chai)|[刘满霆](https://github.com/stanleyyylau) | 0/24 |
| 信息安全和质量保证|[Node 和 Express 高级](https://github.com/FreeCodeCampChina/challenges/blob/translate/06-information-security-and-quality-assurance/advanced-node-and-express.json)|[文档](https://github.com/FreeCodeCampChina/challenges/blob/translate/06-information-security-and-quality-assurance/advanced-node-and-express.md)|[在线课程](https://learn.freecodecamp.org/information-security-and-quality-assurance/advanced-node-and-express)| [小希子❀](https://github.com/xiaoxizi333) | 0/22 |
| 信息安全和质量保证|[项目实战](https://github.com/freecodecampchina/challenges/blob/translate/06-information-security-and-quality-assurance/information-security-and-quality-assurance-projects.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/06-information-security-and-quality-assurance/information-security-and-quality-assurance-projects.md)|[在线课程](https://learn.freecodecamp.org/information-security-and-quality-assurance/information-security-and-quality-assurance-projects)| [eden](https://github.com/vermogo)| 0/5 |
| 面试前期准备|[算法](https://github.com/freecodecampchina/challenges/blob/translate/08-coding-interview-prep/algorithms.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/08-coding-interview-prep/algorithms.md)|[在线课程](https://learn.freecodecamp.org/coding-interview-prep/algorithms)|[Lee李杰](https://github.com/bigfacemaster) | 3/9 |
| 面试前期准备|[数据结构](https://github.com/freecodecampchina/challenges/blob/translate/08-coding-interview-prep/data-structures.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/08-coding-interview-prep/data-structures.md)|[在线课程](https://learn.freecodecamp.org/coding-interview-prep/data-structures)|[李序锴](https://github.com/Jupiter-Lee)| 0/47 |
| 面试前期准备|[私人项目](https://github.com/freecodecampchina/challenges/blob/translate/08-coding-interview-prep/take-home-projects.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/08-coding-interview-prep/take-home-projects.md)|[在线课程](https://learn.freecodecamp.org/coding-interview-prep/take-home-projects)|[夏仕坤](https://github.com/Echocruise)| 0/20 |
| 面试前期准备|[罗塞塔](https://github.com/freecodecampchina/challenges/blob/translate/08-coding-interview-prep/rosetta-code.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/08-coding-interview-prep/rosetta-code.md)|[在线课程](https://learn.freecodecamp.org/coding-interview-prep/rosetta-code)|[李序锴](https://github.com/Jupiter-Lee)| 0/87 |
| 面试前期准备|[欧拉计划](https://github.com/freecodecampchina/challenges/blob/translate/08-coding-interview-prep/project-euler.json)|[文档](https://github.com/freecodecampchina/challenges/blob/translate/08-coding-interview-prep/project-euler-guide.md)|[在线课程](https://learn.freecodecamp.org/coding-interview-prep/project-euler)|[韩亦乐](https://github.com/hylerrix)| 0/480 |