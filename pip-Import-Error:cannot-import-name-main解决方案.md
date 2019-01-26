原网页为 https://blog.csdn.net/tintinetmilou/article/details/80091630
***
在使用pip来进行安装操作时碰到这样的问题：
![](https://img-blog.csdn.net/20180426112703696?watermark/2/text/aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3RpbnRpbmV0bWlsb3U=/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70)

后来发现是因为将pip更新为10.0.0后库里面的函数有所变动造成这个问题。
解决方案：
```
sudo gedit /usr/bin/pip
```
将原来的：
```
from pip import main
if __name__ == '__main__':
    sys.exit(main())
```
改成：
```
from pip import __main__
if __name__ == '__main__':
    sys.exit(__main__._main())
```
就OK了
--------------------- 
作者：Bran-Yang   
来源：CSDN   
原文：https://blog.csdn.net/tintinetmilou/article/details/80091630   
版权声明：本文为博主原创文章，转载请附上博文链接！  