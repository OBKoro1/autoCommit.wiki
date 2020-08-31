## Git相关

#### 创建项目

使用插件前最好先创建一个项目,推荐创建一个私有项目，反正现在github创建私有项目也是免费的。

**私有项目的优势**: 

1. 隐藏项目，别人看不到。  

    PS： 公开的项目，如果后面要删除的话，会将commit也清除掉。
2. 相对应的你的提交记录别人也看不到，只能看到类似下面这句话。
    
    `3 contributions in private repositories`: 提交了三个commit到私有仓库。
3. **要打开私有仓库贡献可见 ，别人才能看到私有仓库的commit** ,否则只能自己看到:

![](https://github.com/OBKoro1/autoCommit/blob/master/images/privateSetting.png?raw=true)

#### clone项目 

下载项目到本地。

#### 确保能够正常提交

先进行一次提交确保能够正常提交，防止因为merge/release等问题导致提交失败。

#### **需要提交到`master`分支上**

如果提交到其他分支，提交记录不会显示在绿色的格子里面，合并分支之后 才会显示在绿色格子里面。

#### 提交以前和未来的commit

在19年12月我创建了一个测试账号：[koroTest](https://github.com/koroTest)，经过测试：

1.成功提交17年的10月份的commit。
2. 现在2020年1月份，成功提交了2020年2月份的commit。

时间期限不知道

#### commit次数与颜色

我用这个工具测试一下了一个不同日期commit1~30次的颜色变化：

一天1-7次commit颜色为`#c6e48b`
一天8-14次commit颜色为`#7bc96f`
一天15-20次commit颜色为`#239a3b`
一天21-63次commit颜色为`#196127`

后面的没有再测试了，应该最深的颜色就是`#196127`。

![commit颜色](https://github.com/OBKoro1/autoCommit/blob/master/images/commit-color.png?raw=true)

