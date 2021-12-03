# 基础操作手册

wiki是单独的一个仓库，可以允许存在其他分支，但是只有master分支的内容会被显示出来，方便起见，大家直接将内容push到master分支即可。

参考操作：

```
git clone https://github.com/RGBTeam/ctf-wiki.wiki.git
[git branch -b dev]
git add .
git commit -m "message"
#直接推到远程master吧
git push origin dev:master
git pull origin master:master
#dev分支上变基
git rebase master
```



# Wiki组织形式
* 每个主题以.md文件格式上传至该仓库wiki下，并在本页添加目录链接。
* github无法识别latex公式，推荐安装MathJax Plugin for Github谷歌插件，可在浏览器解析latex公式。

# 目录
## Crypto
* [知识点总结](https://github.com/RGBTeam/ctf-wiki/wiki/CRYPTO)
* [常用库、工具整理](https://github.com/RGBTeam/ctf-wiki/wiki/CRYPTO%E5%B8%B8%E7%94%A8python%E5%BA%93)
## Web
* [PHP利用](https://github.com/RGBTeam/ctf-RGB-wiki/wiki/PHP%E5%88%A9%E7%94%A8)
* [Python利用](https://github.com/RGBTeam/ctf-RGB-wiki/wiki/python%E5%88%A9%E7%94%A8)
* [SQL注入payload](https://github.com/RGBTeam/ctf-RGB-wiki/wiki/sql%E6%B3%A8%E5%85%A5)
* [WEB源码泄漏利用](https://github.com/RGBTeam/ctf-RGB-wiki/wiki/web%E6%BA%90%E7%A0%81%E6%B3%84%E6%BC%8F)
* [文件上传姿势](https://github.com/RGBTeam/ctf-RGB-wiki/wiki/%E6%96%87%E4%BB%B6%E4%B8%8A%E4%BC%A0%E5%A7%BF%E5%8A%BF)
* [命令执行绕过姿势](https://github.com/RGBTeam/ctf-RGB-wiki/wiki/%E5%91%BD%E4%BB%A4%E6%89%A7%E8%A1%8C%E7%BB%95%E8%BF%87)
## Misc
* [zip加密](https://github.com/RGBTeam/ctf-RGB-wiki/wiki/%E9%9A%90%E5%86%99%E4%B9%8Bzip%E5%8A%A0%E5%AF%86)

![测试](https://github.com/RGBTeam/ctf-RGB-wiki/blob/main/Reverse/%E9%80%86%E5%90%91%E5%8A%A0%E5%AF%86%E7%AE%97%E6%B3%95.md)