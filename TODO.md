#### Toast 轻量提示组件
    - snackbar
    - loading
    - 

#### URL 地址操作
```
http://blog.csdn.net/fungleo/article/details/51673681
funcUrl()
    - 获取完整search值(不包含问号)
funcUrl(name)
    - 返回 url 中 name 的值(整合上一段别人的方法)
funcUrl(name,value)
    - 将search中name的值设置为value,并返回完整url。
    - 返回内容如 http://www.a.com/list/2.html?page=2&color=4&size=3#pic
funcUrl(name,value,type)
    - 作用和第三条一样,但这只返回更新好的search字符串. 这里的 type 可以是任意字符,比如1;
    - 返回内容举例 page=2&color=4&size=3; 一般用于从url获取参数,再对接到接口上
```