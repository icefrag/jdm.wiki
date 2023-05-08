# 介绍
jdm是基于jacob调用大漠插件的一个工具sdk. java调用dm,必须使用32位的jdk,且同时idea测试时必须有管理员权限.

# 使用方法
1. clone代码到本地
2. 本地执行 maven的 install命令安装jar包到本地
3. 项目中引入此jar
```
        <dependency>
            <groupId>org.example</groupId>
            <artifactId>jdm</artifactId>
            <version>1.0-SNAPSHOT</version>
        </dependency>
```


4. 在需要开发的脚本项目,目录下创建一个 fuzhu 文件夹,文件夹中放入需要使用的dm.dll
5. 测试
```
public class Main {
    private static DmSoft dm;

    public static void main(String[] args) throws InterruptedException {
        // 3.1233的配置都可以走默认
        dm = new DmSoft();
        Runtime.getRuntime().addShutdownHook(new Thread() {
            @Override
            public void run() {
                dm.unReg();
            }
        });
        // ...下面可以使用dm对象执行dm的命令了
        System.out.println(dm.ver());
    }
}
```


6. 有bug和疑问联系QQ : 365788399. 请注明来意
