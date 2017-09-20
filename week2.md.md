## 第二周内容
* require('electron')指的是引用electron套件在之前的大括号中则是引用了套件中的app和BrowserWindow
  因此这段可以指代为 const electron = require('electron')
                   const app = electron.app
                   const BrowserWindow = electron.BrowsreWindow
大括号中放置的是物件，通过左边的指令会在electron中全部搜寻后将两个指定的物件取出，详情可看阮一峰的es6的解构赋值
* __dirname是指当前文件夹下的目录，范例中的文件夹是a