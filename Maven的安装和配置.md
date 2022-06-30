# MAVEN

1. #### **下载：**

   - **官网：[https://maven.apache.org/](https://maven.apache.org/)**
   - **点击Download下载**
   - ![image-20220625173640440](https://user-images.githubusercontent.com/77709357/175769287-595f3cf2-e3c4-4ba1-bebd-d576a61c4b37.png)
   - ![image-20220625173745475](https://user-images.githubusercontent.com/77709357/175769357-0b6727c4-2c11-4a27-97fe-9ff29c479da6.png)

2. #### **安装**

   - **maven压缩包解压到一个没有中文，空格或其他特殊字符的文件夹内即可使用。**
   - ![image-20220625174341793](https://user-images.githubusercontent.com/77709357/175769418-01750bb4-c0a1-47ec-95b6-7184dbaa4a8b.png)
3. #### 配置MAVEN_HOME

   1. **maven的使用是在jdk的基础上，所以电脑必须有jdk**

   2. **新增环境变量：MAVEN_HOME**![image-20220625175015879](https://user-images.githubusercontent.com/77709357/175769442-f93e6a7f-123e-4460-9ff6-388223657c03.png)
   3. **在系统变量点击新建**![image-20220625175235990](https://user-images.githubusercontent.com/77709357/175769488-39f026aa-59b0-4277-989b-54846d954605.png)
       ![image-20220625175305040](https://user-images.githubusercontent.com/77709357/175769567-8d1d8b0b-bab9-4a5e-bd09-cff98b916450.png)


       ![image-20220625175410598](https://user-images.githubusercontent.com/77709357/175769580-1d4f97df-3ff8-4b11-9b85-5a10ca874d6b.png)

       ![image-20220625175448147](https://user-images.githubusercontent.com/77709357/175769596-5c24e6ac-0062-4d41-aae8-d11487ed19f8.png)
   4. **在path环境变量中添加：%MAVEN_HOME%\bin**
      **找到环境变量配置界面**

       ![image-20220625175726037](https://user-images.githubusercontent.com/77709357/175769614-12c7741c-397c-4be4-980f-3ea2f62a0b17.png)

       ![image-20220625175804334](https://user-images.githubusercontent.com/77709357/175769627-8be30da1-5e5d-4acd-b73a-3a0cfc06818f.png)

   5. **测试：按住win+R 输入cmd，进入黑窗口控制台。输入命令： mvn -v**
      **如果出现以下maven的版本信息，则说明maven的安装与环境变量的配置均正确；**

4. #### 配置仓库

   - **maven的仓库可以分为3种：**

     ![image-20220625180124043](https://user-images.githubusercontent.com/77709357/175769640-df6694a0-cae0-450f-91a2-49448088bdcb.png)

     1. **一：配置本地仓库**
        **一般情况下，我们需要自己重新设置本地仓库的地址，设置方法如下：**

         **第一步：在maven的安装目录下创建一个repository文件夹（一般习惯将仓库地址和maven安装目录放置在一起）**![image-20220625180404372](https://user-images.githubusercontent.com/77709357/175769648-6ca74ffd-1bb2-469d-abe3-906ad18b3076.png)

        **第二步：在核心配置文件setting.xml中，将仓库存放的位置设置成：D:\WorkSpace\apache-maven-3.6.1-bin\apache-maven-3.6.1\repository（以自己的安装路径为准）**

        **本地仓库的位置是通过maven的核心配置文件（settings.xml）来配置的。settings.xml文件位于maven安装目录：…\apache-maven-3.6.1\conf\settings.xml 。**

         ![image-20220625180735997](https://user-images.githubusercontent.com/77709357/175769661-1c59abd0-db5f-49b4-b7d8-3321c9bc8aa3.png)
     2. **二： 配置私服**

        **打开settins.xml文件，找到<mirrors>标签节点，在这个标签中添加一些配置信息中的任意一个：**

        【**阿里云私服**】

        ```xml
        <mirror>
             <id>nexus-aliyun</id>
             <mirrorOf>*</mirrorOf>
             <name>Nexus aliyun</name>
             <url>http://maven.aliyun.com/nexus/content/groups/public</url>
         </mirror>
        ```

         ![image-20220625181135633](https://user-images.githubusercontent.com/77709357/175769730-8f1877ca-cc54-4620-a9d3-db8df5950d72.png)

     

   ​                              










