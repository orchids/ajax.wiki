ajax

## 创建 XMLHttpRequest 对象
`var xmlhttp;`
`if (window.XMLHttpRequest)`
  `{// code for IE7+, Firefox, Chrome, Opera, Safari`
  `xmlhttp=new XMLHttpRequest();`
  `}`
`else`
  `{// code for IE6, IE5`
  `xmlhttp=new ActiveXObject("Microsoft.XMLHTTP");`
  `}`

## 向服务器发送请求
如需将请求发送到服务器，我们使用 XMLHttpRequest 对象的 open() 和 send() 方法：
`xmlhttp.open("GET","ajax_info.txt",true);`
`xmlhttp.send();`


open(method,url,async):
    method：请求的类型；GET 或 POST
    url：文件在服务器上的位置
    async：true（异步）或 false（同步）

send(string) 	
    将请求发送到服务器。
    string：仅用于 POST 请求