Welcome to the pm2 wiki!

全局安装PM2
 npm install -g pm2

使用PM2命令启动NODE应用：

先切换到你的应用所在的目录

方法一：使用pm2的命令

执行以下命令  mock-server 为你的应用的名称， 可以是目录，或者是js文件
# pm2 start **mock-server** -- start

方法二： 使用使用 process.json 文件
{
    "name": "your-app",
    "script": "inde.js",
    "watch": true,
    "ignore_watch": ["logs", "assets", "views"],
    "env": {
        "NODE_ENV": "production",
        },
    "instances": 1,
    "log_date_format": "YYYY-MM-DD hh:mm:ss",
}
然后用 pm2 start process.json 来启动

几个常用命令：

* pm2 list：显示所有应用
* pm2 monit：显示应用监控面板
* pm2 logs：显示实时 log
* pm2 restart [id]：重启应用
* pm2 stop [id]：停止应用
* pm2 kill [id]：关闭应用
* pm2 delete name|id  从PM2中删除应用


更多信息请浏览 http://pm2.io/
