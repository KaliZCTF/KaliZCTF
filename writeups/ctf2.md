# [HCTF 2018]WarmUp
[[HCTF 2018]WarmUp - 一只本本 - 博客园](https://www.cnblogs.com/abenben/p/18539444)

# [极客大挑战 2019]EasySQL
这道题是SQL 注入入门题，通过万能密码绕过登录验证即可获取 Flag，核心利用单引号闭合和恒真条件绕过 。  
🎯 怎么解这道题

1. 确认注入点：在用户名输入框输入单引号 `'`，密码随意，页面返回 SQL 语法错误提示，确认存在字符型 SQL 注入漏洞 。
2. 构造万能密码：在用户名框输入 `admin' or 1=1`，密码框输入任意内容（如 123），点击登录即可绕过验证 。
3. 获取 Flag：登录成功后页面直接显示 Flag，不同环境 Flag 值可能不同，常见形式如 `flag{60f94177-044e-40dd-8378-e49b803a8362}`。  
🔍 为什么能成功
+ 单引号闭合：后端 SQL 语句为 `SELECT * FROM users WHERE username='$username' AND password='$password'`，输入 `admin'` 闭合了 username 的单引号 。
+ 恒真条件：`or 1=1` 中 1=1 永远为真，整个条件恒成立，数据库返回所有记录 。
+ 注释掉密码检查：`` 是 MySQL 注释符，`` 后面的内容（包括 password 检查）被数据库忽略 。  
💡 其他可用 Payload
+ `a' or true `（密码随意）。
+ `1' or '1'='1`（需同时在用户名和密码框输入）。
+ URL 编码形式：`username=admin'%20or%201=1%23&password=123`（%23 是的编码，不能直接用否则浏览器会截断）。



# [ACTF2020 新生赛]Include
利用 php://filter 伪协议读取 flag.php 源码，解码后获取 Flag，这是 BUUCTF 平台上一道经典的 Web 文件包含入门题 。  
🎯 这道题考什么

+ 核心漏洞：PHP 文件包含漏洞（File Inclusion），后端代码使用 `include($_GET['file'])` 直接包含用户输入的文件 。
+ 关键限制：题目过滤了 `php://input`、`zip://`、`phar://`、`data://` 等伪协议，但 `php://filter` 可用 。
+ Flag 位置：flag 在 `flag.php` 文件的注释中，直接包含会执行代码导致看不到源码 。  
🛠️ 怎么解题
1. 访问题目：点击页面上的 tips 链接，发现 URL 中有 `?file=flag.php` 参数 。
2. 构造 Payload：使用 php://filter 伪协议对文件内容进行 Base64 编码输出，防止代码执行：

```plain
?file=php://filter/read=convert.base64-encode/resource=flag.php
```



或简写为：

```plain
?file=php://filter/convert.base64-encode/resource=flag.php
```





3. 解码获取 Flag：将返回的 Base64 字符串解码，即可在注释中找到 Flag，格式类似 `flag{xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx}` 。  
💡 为什么要 Base64 编码
+ 直接使用 `php://filter/resource=flag.php` 读取时，include 函数会执行 PHP 代码，页面只显示代码执行结果而非源码 。
+ 添加 `convert.base64-encode` 过滤器后，文件内容被编码为可打印字符，include 函数将其作为文本输出，从而绕过代码执行，实现任意文件读取 。
+ 不同环境下的 Flag 可能不同（如 BUUCTF 与 CTF2 平台），具体以实际题目为准 。



