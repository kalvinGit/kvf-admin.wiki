# kvf-admin功能代码生成器
[代码生成器](http://kvfadmin.kalvinbg.cn)可根据数据库表一键快速生成前端代码及后端代码，如下：
### 前端代码
* 功能列表页，增删改查事件按钮，自定义查询字段、配置增加按钮事件、table列表展示字段、排序字段、格式化字段（格式化是指：数据库使用简单标识值表示真实的数据值，而前端需要格式化成真实的数据值展示给用户，如：性别字段：数据库分别使用**0、1、2**表示：**未知、男、女**）
* 功能编辑页，默认列出所有字段可编辑，自动根据数据库字段是否必填设置编辑必填验证。
* 功能页基础的js代码，基本不需要修改即可完成，增删改查基本操作。
### 后端代码
* 实体类
* mapper接口、mybatis xml文件
* service服务层基础代码
* 控制层，已实现页面映射、相关页面数据接口、增删改查接口等；已为必要的接口自动配置加入shiro权限控制
## 使用说明
### 前提条件
#### 数据库表注释要符合如下规则
* 注释分为**字段核心说明（必要）** 和 **其它说明（可选）**；如：有个**price**字段注释如下：**价格。单位分**；中间要用中文句号分隔开来，其中前面部分“价格”为核心说明，后面部分“单位分”为其它说明，如果没有其它说明，直接注释为：**价格** 即可。
* 如果该字段为**标识字段**，建议表字段类型使用**tinyint**类型，这样生成器会自动识别这些字段需要格式化，如果你不使用**tinyint**类型也可以，你需要格式化可使用**自定义生成**自定义选择你需要格式化的字段。注释规则：如性别（sex）字段：**性别。0：未知；1：男；2：女；** <font color=red>注意：分隔的符号都是中文的。</font>  

![配置格式化](http://cloud.kalvinbg.cn/image/kvf-gen.png)
#### 代码配置
搜索**ConfigConstant.java**，根据需要更改相关配置。一般不需要配置即可。
```java
package com.kalvin.kvf.modules.generator.constant;

import lombok.Getter;

/**
 * Create by Kalvin on 2019/6/15
 */
public class ConfigConstant {

    public final static String CODE_GEN_PATH = "D://genCode";  //  代码生成的路径目录，可根据实际情况修改，不要直接放根目录
    public final static String CODE_FOLDER_NAME = "code";
    public final static String CODE_ZIP_FILENAME = "code.zip";
    public final static String PRE_TEMP_PATH = "templates/generator/vm/";   // 模板文件路径
    public final static String BUTTON_JSON_REL_PATH = "templates/generator/defaultButtonConfig.json"; // 生成按钮配置文件相对路径
    public final static String AUTHOR = ""; // 作者（用于代码注释。可不填）

    public final static String HEAD_BUTTON_KEY = "headButtons";
    public final static String ROW_BUTTON_KEY = "rowButtons";

    /**
     * 包信息配置
     */
    @Getter
    public static class PackageConfig {
        public final String BASE_PACKAGE = "com.kalvin.kvf";   // 项目基包路径，可根据实际情况修改
        public final String ENTITY_PACKAGE = "entity";   // 实体类包，可根据实际情况修改
        public final String MAPPER_PACKAGE = "mapper";   // mapper/dao类包，可根据实际情况修改
        public final String SERVICE_PACKAGE = "service";   // 服务类接口包，可根据实际情况修改
        public final String SERVICE_IMPL_PACKAGE = "service";   // 服务接口实现类包，可根据实际情况修改
        public final String CONTROLLER_PACKAGE = "controller";   // 控制层类包，可根据实际情况修改
        public final String XML_PACKAGE = "xml";   // xml路径，可根据实际情况修改
    }

}

```
### 开始使用
#### 快速生成
选择生成的表格类型（可选：普通表格、树形表格）即可生成代码，生成的代码全部使用默认配置
#### 自定义生成
可灵活配置查询字段、列表展示列、功能按钮事件、排序字段和格式化字段；自定义配置完成后，点击生成代码并预览即可生成全部代码，**并且生成后可以预览页面效果，很赞哦！**