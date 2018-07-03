# code-tools-project_generator
基础代码生成器。可以根据模板项目和配置数据生成项目。

## Maven依赖

```xml
<dependency>

    <groupId>top.iteratefast</groupId>

     <artifactId>code-tools-project_generator</artifactId>

     <version>1.0.0</version>

</dependency>

```



## 如何生成项目

ProjectRender中的render方法，帮我们完成全部的代码生成工作。以下为这个方法的定义:

```java
public static void render(
    Map<String,Object> data, 
    File templateFolder,
    File outPutFolder,boolean overwrite) throws IOException
```



* data参数 - 项目配置数据
* templateFolder - 模板项目根目录
* outPutFolder - 代码输出根目录
* overwrite - 是否允许覆盖。如果不允许覆盖，代码生成器会体检检测是否会产生覆盖，如果会，会导致一个失败，但不会对输出目录造成任何改动。



## 模板项目

基础代码生成器基于[ibeetl](http://ibeetl.com/)模板引擎，并配置**变量占位符为#{}**。

以下为一个示例模板项目：

![1530529173964](assets/1530529173964.png)

最简单的情形，代码生成器实际上仅仅做了目录的拷贝和文件的渲染。

但很显然，这是不够的。

代码生成器还支持几个高级点的用法：



## (1) 路径缩写 

你无需真的建立一层层的目录，因为渲染器会把目录中的"."字符看做是一级目录处理。因此src.main会被渲染为：src/main 。 **PS：**但这也会带来一个问题，无法在渲染带有"."的目录时，会产生错误。这个问题在当前版本尚未解决。



## (2) 路径变量渲染 

在有的情形下，我们希望路径不是写死的，而是来自于配置数据(比如根包名)。这种情形下，可以直接在路径中使用模板变量。如：

 java.#{basePkg}

当我们给定basePkg为“com.test”时，路径会被渲染为：

java/com/test



## (3) 文件列表渲染

当我们需要渲染一组使用相同模板的文件时，文件列表渲染功能可以帮助我们。

在我们的示例模板项目中，![1530530749119](assets/1530530749119.png)是一个文件列表。这类文件列表的模板文件名必须符合以下格式:

```
#[列表变量名][列表Item中的变量名]*
```

因此，我们给出如下数据:

```
List<DaoData> daos = new ArrayList<DaoData>();
        daos.add(new DaoData().setClassName("User"));
        daos.add(new DaoData().setClassName("Product"));
        daos.add(new DaoData().setClassName("Login"));
        daos.add(new DaoData().setClassName("Order"));

Map<String,Object> data = new HashMap<String,Object>();
data.put("daos",daos);
```

经渲染后，会生成如下文件列表:

![1530581128008](assets/1530581128008.png)



**文件列表中的渲染上下文**

在渲染列表文件时，代码生成器会自动注入以下上下文变量：

**_fileContext ：** 当前列表文件对应的数据列表项。比方说在渲染Order.java的时候，该变量引用的是daos列表的最后一个元素；因此，在![1530530749119](assets/1530530749119.png)模板文件中，可以通过以下方式获取列表元素中的变量：

```
#{_fileContext.classNmae}
```

**_className** ： 仅当列表模板文件以.java结尾的情况下，可以使用**_className**获取当前渲染类的类名。



## PathUtils

虽然这个类是为代码生成器内部设计，但**在代码生成场景下**，这个类中的几个方法，应该能给有需要的同学带来一点方便：

**initTmpDir** - 用户目录下创建一个临时工作目录，具体路径为： ~/.iteratorfast/tmp/${UUID}

**deleteDir** - 删除目录及目录下所有的文件

**getRelativePaths** - 给定一个目录类型的File，返回一个该目录下所有内容的相对路径列表，该列表是有序的

**getProjectDir** - 给定一个工程中的Class对象，返回该项目的根目录，这个方法在Windows系统中的IDEA环境下测试有效，其他环境尚未测试



## 完整示例

渲染代码 : 

https://github.com/iteratefast/code-tools/blob/master/code-tools-project_generator/src/test/java/test/ProjectRenderTest.java



对应的项目模板：

https://github.com/iteratefast/code-tools/tree/master/code-tools-project_generator/src/test/resources/spring-boot-mvc-tpl