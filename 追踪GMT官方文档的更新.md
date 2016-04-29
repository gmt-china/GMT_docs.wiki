目前GMT最新的发布版是GMT 5.2.1，下一个即将发布的版本是5.2.2。现需要追踪GMT 5.2.2的文档更新，并对中文文档做相应的修改。

具体操作如下（GMT官方使用svn管理代码，我因为不会用svn，所以使用了git的svn插件）：

### 第一次比较更新

**此步骤由seisman独立完成，其余维护者不需要执行此步骤。当然，如果你愿意，也可以把这个工作接过去。**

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
   
4. 修改中文文档，并提交到分支5.2.2中，其中提交信息的格式类似 `Update to r16210 (2016-04-13)`

### 追踪更新

此步骤可以由所有维护者完成。

1. 获取GMT 5.2.2的原始代码
   ~~~
   $ git svn clone svn://gmtserver.soest.hawaii.edu/gmt5/branches/5.2.2 gmt-5.2.2
   ~~~

2. 在 `gmt-5.2.2` 目录下执行 
   ~~~
   $ git svn rebase 
   ~~~
   以更新至GMT 5.2.2的最新版本。

3. GMT每次提交的信息中包含版本号信息，类似
   ~~~
   git-svn-id: svn://gmtserver.soest.hawaii.edu/gmt5/branches/5.2.2@16210
   ~~~

   其中 `16210` 相当于commit的ID。

4. 将项目的5.2.2的分支的ID到最新GMT 5.2.2中ID之间的更新应用到中文文档中。
5. 若干天后重复步骤2和3，以不断追踪更新