### pod:
<pre>
创建工程：
pod lib create HDDemo

单独创建spec:
pod spec create HDDemo

注册:
pod trunk register xx@xx.com 'xxpasword' --verbose 

查看是否注册成功:
pod trunk me

发布私有库
pod lib lint 或 pod spec lint :首先要检测Podspec的正确性
pod lib lint不会连接网络,而是检查文件格式
pod spec lint 会读取线上的repo并检查相应的tag
pod repo add [Private Repo Name] [GitHub HTTPS clone URL]
pod trunk push SPEC_REPO.podspec 发布新的rpo
pod repo push SPEC_REPO *.podspec --verbose 

pod使用中的坑:
http://www.jianshu.com/p/1e5927eeb341

</pre>

### git:

<pre>
本地分枝:
git tag -a 1.0.0 -m "1.0.0"

分枝上传:
git push origin 1.0.0
git push origin --tag

本地删除分枝：
git tag -d 1.0.0

远程删除分枝:
git push origin :1.0.0

放弃本地修改，直接覆盖之：
git reset --hard
git pull

切换分枝：
git checkout master


</pre>