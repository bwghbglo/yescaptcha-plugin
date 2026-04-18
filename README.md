# yescaptcha插件：一分钱一次的自动验证码神器，完整使用指南

有没有那种时刻——打开一个网页，弹出来一张九宫格，让你识别红绿灯、找公共汽车、圈出消防栓，盯着模糊的小图看了半天，点完了还给你来一轮新的？

或者做自动化脚本，跑到验证码这里就卡住，整个流程断掉，让人抓狂。

这不是个别现象。reCaptcha、hCaptcha、Cloudflare Turnstile、AWS验证码……这些东西几乎无处不在，成了开发者和普通用户绕不过去的坎。

YesCaptcha 就是专门来解决这件事的。它提供一个浏览器插件和 API 接口，能自动识别并通过主流验证码——插件直接装上浏览器就能用，API 则面向开发者做程序集成。本篇会从头到尾把 yescaptcha插件的安装、配置、使用和计费逻辑讲清楚，省得你东翻西找。

---

## 一、YesCaptcha 是什么

YesCaptcha 是一家验证码自动识别服务商，主要面向两类人：

一类是**普通用户**——不需要写代码，只想让浏览器自动帮忙过验证码。他们用浏览器插件版本，安装好、填入密钥，之后碰到验证码基本自动解决，几乎不需要手动操作。

另一类是**开发者**——需要在自动化脚本、爬虫、测试工具里集成验证码识别能力。他们调用 API 接口，把验证码图片或参数发给 YesCaptcha 的服务器，拿回 token 或点击坐标，再继续自己的程序逻辑。

两种用法共用同一套账号和积分体系，注册一个账号都能用。

👉 [点击注册 YesCaptcha 账号，新用户免费领积分](https://yescaptcha.com/i/0WXxe1)

---

## 二、支持哪些验证码类型

这是很多人会先问的问题。YesCaptcha 目前支持的验证码类型相当全面：

**协议接口类（返回 token，直接替换，无需模拟点击）：**
- reCaptcha V2（含企业版）
- reCaptcha V3（含企业版，支持强制分值 0.7）
- hCaptcha
- Cloudflare Turnstile
- Cloudflare 5秒盾（CloudFlareTask，返回 cookies）

**图像识别类（返回坐标，需要配合模拟点击）：**
- reCaptcha V2 图像识别（九宫格点选）
- hCaptcha 图像识别
- FunCaptcha 图像识别
- AWS 图像识别

**通用图片识别：**
- 不定长英文数字图片验证码（ImageToTextTask）

基本上市面上常见的验证码类型都覆盖了。需要注意的是，FuncaptchaTaskProxyless（协议接口版）已经下线，现在只支持图像识别版。

---

## 三、yescaptcha插件：安装和配置全流程

### 第一步：注册账号，获取密钥

先去注册一个 YesCaptcha 账号。注册时需要通过一个谷歌人机验证，所以需要能访问谷歌（需要代理），否则注册页面会卡住。

👉 [前往注册，新用户可获得免费积分](https://yescaptcha.com/i/0WXxe1)

注册完成后登录后台，在仪表盘（Dashboard）页面往下拉，可以看到你的 **ClientKey**，这就是插件和 API 都需要的账户密钥，复制保存好。

---

### 第二步：安装浏览器插件

**Chrome 浏览器（推荐方式）：**

打开 Chrome，右上角「⋮」→ 更多工具 → 扩展程序 → 右上角菜单「☰」→ 打开 Chrome 应用商店 → 搜索"yescaptcha"→ 找到"YesCaptcha 人机助手"，点安装。

或者直接在浏览器地址栏粘贴这个链接跳转：
`https://chrome.google.com/webstore/detail/yescaptcha-assistant/jiofmdifioeejeilfkpegipdjiopiekl`

安装完成后，插件图标会出现在浏览器工具栏右侧。

**Firefox 浏览器：**

打开 Firefox 应用商店，搜索"yescaptcha"安装。官方也提供离线安装包，可以在文档页面下载手动安装。

**安卓手机：**

安卓上可以安装 **Kiwi Browser**，这个浏览器支持 Chrome 扩展。安装好 Kiwi 之后，按照 Chrome 的方式搜索安装 YesCaptcha 插件即可。

**指纹浏览器（比特浏览器等）：**

打开比特浏览器 → 扩展中心 → 添加自定义扩展 → 添加 Chrome 商店扩展 → 输入插件详情页 URL 确定即可。

---

### 第三步：配置密钥

插件安装好之后，点击插件图标打开设置面板，找到密钥（ClientKey）输入框，把刚才复制的密钥粘贴进去，保存。

之后插件就会在后台静默工作：每当检测到当前页面有验证码，会自动调用 YesCaptcha 的识别服务，完成识别后自动填入或点击，不需要你手动操作。

---

## 四、API 接口简明介绍（面向开发者）

如果你需要在程序里调用，YesCaptcha 提供的 API 非常标准，和 2captcha 的接口格式基本兼容。

核心流程只有两步：

1. **创建任务**：向 `https://api.yescaptcha.com/createTask` 发送 POST 请求，携带你的 ClientKey 和任务参数（验证码类型、目标网站 URL、网站 key 等）
2. **获取结果**：用返回的 taskId 轮询 `getTaskResult` 接口，直到状态变为 `ready`，取出 solution 字段里的结果

官方提供了 Python SDK，直接 `pip install yescaptcha` 就能用，封装了任务创建和结果等待逻辑，不用自己写轮询。中国区用户需要初始化时指定中国节点参数，否则可能连接不稳定。

---

## 五、计费说明：按点数消耗，1元能用多久

YesCaptcha 不是按月订阅，而是**按积分（POINTS）消耗**，用多少扣多少，没有过期限制。

**汇率：1元人民币 = 1000 POINTS**

新用户注册后会赠送一定积分，可以先试用。

各类型验证码的点数消耗如下：

---

## 六、全任务类型及价格对照表

| 验证码类型 | 接口名称 | 点数消耗 | 购买入口 |
|---|---|---|---|
| 图片英文数字（普通） | ImageToTextTaskMuggle | 2 POINTS |  [充值积分](https://yescaptcha.com/i/0WXxe1) |
| 图片英文数字（高精度） | ImageToTextTaskM1 | 15 POINTS |  [充值积分](https://yescaptcha.com/i/0WXxe1) |
| reCaptcha V2 协议接口 | NoCaptchaTaskProxyless | 15 POINTS |  [充值积分](https://yescaptcha.com/i/0WXxe1) |
| reCaptcha V2（备用） | RecaptchaV2TaskProxyless | 20 POINTS |  [充值积分](https://yescaptcha.com/i/0WXxe1) |
| reCaptcha V2 企业版 | RecaptchaV2EnterpriseTaskProxyless | 20 POINTS |  [充值积分](https://yescaptcha.com/i/0WXxe1) |
| reCaptcha V2 图像识别 | ReCaptchaV2Classification | 6 POINTS |  [充值积分](https://yescaptcha.com/i/0WXxe1) |
| reCaptcha V3 协议接口 | RecaptchaV3TaskProxyless | 20 POINTS |  [充值积分](https://yescaptcha.com/i/0WXxe1) |
| reCaptcha V3（高质量） | RecaptchaV3TaskProxylessM1 | 25 POINTS |  [充值积分](https://yescaptcha.com/i/0WXxe1) |
| reCaptcha V3（强制0.7分） | RecaptchaV3TaskProxylessM1S7 | 30 POINTS |  [充值积分](https://yescaptcha.com/i/0WXxe1) |
| reCaptcha V3 企业版 | RecaptchaV3EnterpriseTask | 20 POINTS |  [充值积分](https://yescaptcha.com/i/0WXxe1) |
| reCaptcha V3 企业版高质量 | RecaptchaV3EnterpriseTaskM1 | 25 POINTS |  [充值积分](https://yescaptcha.com/i/0WXxe1) |
| hCaptcha 协议接口 | HCaptchaTaskProxyless | 30 POINTS |  [充值积分](https://yescaptcha.com/i/0WXxe1) |
| hCaptcha 图像识别 | HCaptchaClassification | 8 POINTS |  [充值积分](https://yescaptcha.com/i/0WXxe1) |
| AWS 图像识别 | AwsClassification | 8 POINTS |  [充值积分](https://yescaptcha.com/i/0WXxe1) |
| FunCaptcha 图像识别 | FunCaptchaClassification | 3 POINTS |  [充值积分](https://yescaptcha.com/i/0WXxe1) |
| Cloudflare Turnstile | TurnstileTaskProxyless | 25 POINTS |  [充值积分](https://yescaptcha.com/i/0WXxe1) |
| Cloudflare Turnstile（高质量） | TurnstileTaskProxylessM1 | 30 POINTS |  [充值积分](https://yescaptcha.com/i/0WXxe1) |
| Cloudflare 5秒盾 | CloudFlareTaskS2 | 25 POINTS |  [充值积分](https://yescaptcha.com/i/0WXxe1) |

> **换算参考**：1元=1000点，reCaptcha V2 协议接口每次15点，约等于 **0.015元一次**；最便宜的 FunCaptcha 图像识别只要3点，约合 **0.003元一次**。日常轻量使用充个几十元能用相当久。

---

## 七、VIP等级与充值赠送

YesCaptcha 设有 VIP 等级体系，按累计充值金额自动升级，级别越高充值赠送越多。这里有个小技巧：**通过邀请链接注册**，可以直接获得一定的初始 VIP 等级，充值时享受更高赠送比例。

| VIP等级 | 累计充值金额 | 赠送比例 |
|---|---|---|
| VIP 1 | ¥10 | 2% |
| VIP 2 | ¥100 | 5% |
| VIP 3 | ¥500 | 8% |
| VIP 4 | ¥1,000 | 10% |
| VIP 5 | ¥2,000 | 15% |
| VIP 6 | ¥3,000 | 20% |
| VIP 7 | ¥6,000 | 25% |
| VIP 8 | ¥12,000 | 30% |

累计充值不需要一次性完成，历史充值金额全部合并计算。一次性充值达到门槛，会立即升级并享受该次充值的赠送比例。比如直接充1000元，进入VIP4，当次就多得10%，到账1100元积分。

---

## 八、使用技巧和常见问题

**插件没有自动识别验证码怎么办？**

先确认密钥填写正确，然后检查账户积分余额是否充足。如果余额为零，插件会停止工作但不会有明显提示。另外，部分网站在 YesCaptcha 的不支持列表里（文档里有专门列出），碰到这类网站识别就会失败。

**Cloudflare 5秒盾和 Turnstile 有什么区别？**

5秒盾是整个网页都显示 Cloudflare 验证页面，过了才跳转到真实内容；Turnstile 是嵌在页面里的一个验证控件，验证完打勾，页面不跳转。两者是不同类型，接口也不同，别搞混了。

**中国用户连接不稳定怎么处理？**

YesCaptcha 有国内节点，使用 API 时在初始化 Client 对象时指定中国区节点参数就好。插件版本使用官方服务器，如果网络环境有问题，可以试试挂代理访问。

**reCaptcha V3 的"强制分值0.7"是什么意思？**

reCaptcha V3 本质上是一个风险评分系统，分值越高越像真人。部分网站要求分值达到0.7以上才会放行，普通档位返回的分值不保证达到这个门槛。如果你遇到 V3 识别通过了但网站还是拒绝的情况，可以试试 M1S7 档位（强制0.7），多花10个点数换更高通过率。

---

## 九、适合哪些人用

**不需要写代码的普通用户：** 装插件就完事，碰到九宫格、点选验证码，插件自动处理。适合需要频繁注册账号、填写表单、刷题抢号等场景。

**做自动化、爬虫的开发者：** API 接口标准、文档清晰、Python SDK 直接可用，集成成本低。按量计费，小项目不需要包月，跑多少花多少。

**渗透测试和安全研究：** 支持多类验证码，可以用于测试自动化登录流程、表单提交等场景。

**需要处理 Cloudflare 防护的场景：** 支持 Turnstile 和5秒盾，这两类在其他服务里有时候支持得不好，YesCaptcha 都有对应方案。

---

## 总结

YesCaptcha 的核心竞争力就两个字：**便宜**和**全**。

0.015元一次 reCaptcha V2，0.003元一次 FunCaptcha，对于大多数使用场景来说，充个几十元能覆盖相当长时间的使用。支持的验证码类型从 reCaptcha 全系、hCaptcha，到 Cloudflare 系列，基本上主流的都有。

插件版本对不写代码的人友好，API 版本对开发者友好，同一套账号两种用法都能用。

如果你经常被验证码搞得头疼，值得试一次。

👉 [立即注册 YesCaptcha，开始免费试用](https://yescaptcha.com/i/0WXxe1)
