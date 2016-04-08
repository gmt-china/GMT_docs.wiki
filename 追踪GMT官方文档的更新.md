目前最新的正式版本是GMT 5.2.1。GMT 5.2.2以及GMT 5.3.0正在开发中。

现在要追踪GMT 5.2.2的文档更新，并对中文文档做相应的修改。具体操作如下：

PS：GMT官方使用svn管理代码，我因为不会用svn，所以使用了git的svn插件。

1. 获取GMT 5.2.1的原始代码
   ~~~
   $ git svn clone svn://gmtserver.soest.hawaii.edu/gmt5/tags/5.2.1 gmt-5.2.1
   ~~~

2. 获取GMT 5.2.2的原始代码
   ~~~
   $ git svn clone svn://gmtserver.soest.hawaii.edu/gmt5/branches/5.2.2 gmt-5.2.2
   ~~~

3. 使用文本比较工具比较两份文档之间的差异
   ~~~
   $ meld gmt-5.2.2/doc gmt-5.2.1/doc
   ~~~
   
4. 修改中文文档，并提交到分支5.2.2中

5. 在gmt-5.2.2目录下使用 `git svn rebase` 以获取gmt-5.2.2的更新，然后通过提交历史查看做了哪些改动，然后重复步骤4