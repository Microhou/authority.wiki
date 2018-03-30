### 模块加载 require
Node.js采用模块化结构，按照CommonJS规范定义和使用模块。模块与文件是一一对应关系，即加载一个模块，实际上就是加载对应的一个模块文件。

###Buffer 对象
Buffer对象是Node处理二进制数据的一个接口
###Child Process模块
child_process模块用于新建子进程。子进程的运行结果储存在系统缓存之中（最大200KB），等到子进程运行结束以后，主进程再用回调函数读取子进程的运行结果。
http://javascript.ruanyifeng.com/nodejs/child-process.html