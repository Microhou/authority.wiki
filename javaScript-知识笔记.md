# ajax 
  ajax 通过原生的XMLHttpRequest 对象发出HTTP请求，得到服务器返回的数据后，在进行处理。
  通过 监听 readyState属性 的值来判断XMLHttpRequest  所处的状态，**readyState是一个只读属性**
## 2 XMLHttpRequest实例的属性
 ### 2.1  readyState
  readyState是一个只读属性，用一个整数和对应的常量，表示XMLHttpRequest请求当前所处的状态
  0，对应常量UNSENT，表示XMLHttpRequest实例已经生成，但是open()方法还没有被调用。
  1，对应常量OPENED，表示send()方法还没有被调用，仍然可以使用setRequestHeader()，设定HTTP请求的头信息。
  2，对应常量HEADERS_RECEIVED，表示send()方法已经执行，并且头信息和状态码已经收到。
  3，对应常量LOADING，表示正在接收服务器传来的body部分的数据，如果responseType属性是text或者空字符串，responseText就会包含已经收到的
  部分信息。
  4，对应常量DONE，表示服务器数据已经完全接收，或者本次接收已经失败了。
 ### 2.2 onreadystatechange
  onreadystatechange属性指向一个回调函数，当readystatechange事件发生的时候，这个回调函数就会调用，并且XMLHttpRequest实例的
  readyState属性也会发生变化。
###  2.3 response
  response属性为只读，返回接收到的数据体（即body部分）。它的类型可以是ArrayBuffer、Blob、Document、JSON对象、或者一个字符串，这由XMLHttpRequest.responseType属性的值决定。
 ### 2.4 responseType
  responseType属性用来指定服务器返回数据（xhr.response）的类型
###  2.5 responseText
  responseText属性返回从服务器接收到的字符串，该属性为只读。如果本次请求没有成功或者数据不完整，该属性就会等于null。
### 2.6 responseXML
  responseXML属性返回从服务器接收到的Document对象，该属性为只读。如果本次请求没有成功，或者数据不完整，或者不能被解析为XML或HTML，该属性等于null。
### 2.7 status
  status属性为只读属性，表示本次请求所得到的HTTP状态码，它是一个整数。一般来说，如果通信成功的话，这个状态码是200。
  * 200, OK，访问正常
*   301, Moved Permanently，永久移动
*   302, Move temporarily，暂时移动
*   304, Not Modified，未修改 3XX 一般表示重定向的状态码
*   307, Temporary Redirect，暂时重定向
*   401, Unauthorized，未授权
*   403, Forbidden，禁止访问
*   404, Not Found，未发现指定网址
*   500, Internal Server Error，服务器发生错误
### 2.8 statusText
   statusText属性为只读属性，返回一个字符串，表示服务器发送的状态提示。不同于status属性，该属性包含整个状态信息，比如”200 OK“。

# 3 XMLHttpRequest实例的方法
 3.1 abort()
 abort方法用来终止已经发出的HTTP请求。
3.2
 open() XMLHttpRequest对象的open方法用于指定发送HTTP请求的参数，它的使用格式如下，一共可以接受五个参数。

# Cookie
 Cookie 是服务器保存在浏览器的一小段文本信息，每个 Cookie 的大小一般不能超过4KB。浏览器每次向服务器发出请求，就会自动附上这段信息。
 window.navigator.cookieEnabled属性返回一个布尔值，表示浏览器是否打开 Cookie 功能。
 document.cookie属性返回当前网页的 Cookie。
### 2. Cookie 与 HTTP 协议
  Cookie 由 HTTP 协议生成，也主要是供 HTTP 协议使用。


# Promise and deferred 
  deferred 对象是用来处理异步请求的回调函数，它是jQuery对Promises接口的实现。Promises主要目的就是取代回调函数，成为非同步操作的解决方案。它的核心思想就是让非同步操作返回一个对象，其他操作都针对这个对象来完成。比如，假定ajax操作返回一个Promise对象。Promises是异步操作的通用接口。

简单说，promise对象就是不能改变状态的deferred对象，也就是deferred的只读版。或者更通俗地理解成，promise是一个对将要完成的任务的承诺，排除了其他人破坏这个承诺的可能性，只能等待承诺方给出结果。