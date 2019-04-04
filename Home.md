# 1.简介
    该项目主要基于spring-boot,mybait,generator技术，快速搭建后台项目工程。只要在数据库创建表，
    就可以快速生成entity,dao,mapper等代码，不需要手动敲打。

# 2.使用
    1）在pom.xml文件配置mybatis-generator-config.xml文件位置（全路径）
     <configurationFile>
        <!--配置文件的位置-->
        D:\word\project\seed/src/main/resources/mybatis-generator-config.xml
    </configurationFile>

    2）在mybatis-generator-config.xml设置实体类、*Mapper.xml、Mapper 接口生成的位置（全路径）
       <!-- 实体类生成的位置 -->
        <javaModelGenerator targetPackage="seed.entity" targetProject="D:\word\project\seed\src\main\java\">
            <property name="enableSubPackages" value="false"/>
            <property name="trimStrings" value="true"/>
        </javaModelGenerator>
        <!-- *Mapper.xml 文件的位置 -->
        <sqlMapGenerator targetPackage="mapper" targetProject="D:\word\project\seed\src\main\resources\">
            <property name="enableSubPackages" value="false"/>
        </sqlMapGenerator>
        <!-- Mapper 接口文件的位置 -->
        <javaClientGenerator targetPackage="seed.mapper" targetProject="D:\word\project\seed\src\main\java\" 
         type="XMLMAPPER">
            <property name="enableSubPackages" value="false"/>
        </javaClientGenerator>

     3）在mybatis-generator-config.xml设置本地数据库驱动程序jar包的全路径
        <classPathEntry location="C:\Users\zhouy\.m2\repository\mysql\mysql-connector-java\5.1.46\mysql-connector-java- 
        5.1.46.jar"/>
     
      4）在mybatis-generator-config.xml设置数据库的相关配置
        <jdbcConnection driverClass="com.mysql.jdbc.Driver" connectionURL="jdbc:mysql://localhost:3306/db?useSSL=true" 
         userId="root" password="`23456"/>
      
       5）输入maven命令mybatis-generator:generate运行生成相关代码


# 3.实体类生成中文注释
    如果实体类想要生成中文注释，则将maven仓库的mybatis-generator-core-1.3.6.jar，替换成本项目的mybatis-generator-core-1.3.6.jar	

