## 说明: 服务内部组件版号管理

集成 Checkstyle、PMD 或 SpotBugs 的Maven插件，在 verify 阶段强制执行代码检查.. 看看这个.
好的，用户现在关注的是在Maven构建的verify阶段集成Checkstyle、PMD或SpotBugs插件来强制执行代码检查。这是之前讨论中提到的构建时检查方案的具体落地。

用户可能正在完善他们的企业级项目构建流程，希望将代码质量检查自动化、标准化，确保所有子模块都遵循统一的质量标准。深层需求可能是：1）如何将这些工具无缝集成到现有的Maven项目中；2）如何配置这些工具以满足公司或项目的特定规范；3）如何让检查在构建过程中自动执行，无需人工干预；4）如何处理检查失败的情况，确保质量门禁有效。

回顾对话历史，用户已经建立了uiys-framework-bom作为版本中心，并创建了uiys-common模块。现在他们想在此基础上增加代码质量检查能力，这符合企业级项目管理的成熟度提升。

我需要详细解释如何在BOM中配置这些插件，以便所有子模块都能继承。要覆盖Checkstyle、PMD、SpotBugs这三个主要工具，说明它们各自的特点、配置方式、如何集成到verify阶段，以及如何统一管理规则文件。还要考虑如何灵活地允许子模块覆盖或禁用某些检查。

用户可能还关心实际效果，所以需要给出具体的配置代码示例、规则文件示例，以及如何运行和查看报告。最后要总结这些工具的组合使用策略，给出最佳实践建议。

在 Maven 的 verify 阶段集成 Checkstyle、PMD 和 SpotBugs，是构建高质量 Java
项目的标准实践。下面我将从整体策略、逐个工具详解、统一配置和子模块定制四个层面，为你提供一套完整的落地实施方案。

一、整体策略：在 BOM 中统一管理
最佳做法是在 uiys-framework-bom 的 <build><pluginManagement>
中声明这些插件的版本和默认配置，然后在各子模块中通过 <plugins> 按需引入（或强制继承）。

这样做的好处：

统一版本：所有子模块使用相同版本的检查工具

统一规则：公司级代码规范在 BOM 中集中定义

灵活开关：子模块可以覆盖配置或跳过某些检查

二、Checkstyle（代码风格规范）

1. 特点
   检查代码格式、命名、注释、布局等风格问题

基于 XML 规则文件，可自定义

2. 在 BOM 中配置
   xml
   <pluginManagement>
   <plugins>
   <!-- Checkstyle 插件 -->
   <plugin>
   <groupId>org.apache.maven.plugins</groupId>
   <artifactId>maven-checkstyle-plugin</artifactId>
   <version>3.6.0</version>
   <dependencies>
   <!-- 使用最新 Checkstyle 版本（支持 Java 21 特性） -->
   <dependency>
   <groupId>com.puppycrawl.tools</groupId>
   <artifactId>checkstyle</artifactId>
   <version>10.21.0</version>
   </dependency>
   </dependencies>
   <configuration>
   <!-- 规则文件：建议放在 BOM 或独立项目的 resources 中 -->
   <configLocation>${project.basedir}/../config/checkstyle/checkstyle.xml</configLocation>
   <!-- 或使用公司私服的统一规则文件 -->
   <!-- <configLocation>com/company/config/checkstyle/checkstyle.xml</configLocation> -->
   <encoding>UTF-8</encoding>
   <consoleOutput>true</consoleOutput>
   <failsOnError>true</failsOnError>
   <linkXRef>false</linkXRef>
   <!-- 排除自动生成的代码 -->
   <excludes>**/generated/**/*.java,**/target/**/*.java</excludes>
   </configuration>
   <executions>
   <execution>
   <id>validate</id>
   <phase>validate</phase>
   <goals>
   <goal>check</goal>
   </goals>
   </execution>
   </executions>
   </plugin>
   </plugins>
   </pluginManagement>
3. 子模块使用（继承 BOM 配置）
   子模块只需在 <build><plugins> 中添加插件声明（无需写版本和详细配置）：

xml
<plugin>
<groupId>org.apache.maven.plugins</groupId>
<artifactId>maven-checkstyle-plugin</artifactId>
</plugin>

4. 检查规则文件示例（checkstyle.xml）
   需要准备一个符合公司规范的规则文件。以下是一个基础模板（适用于 Java 21 + Spring Boot 项目）：

xml
<?xml version="1.0"?>
<!DOCTYPE module PUBLIC
        "-//Checkstyle//DTD Checkstyle Configuration 1.3//EN"
        "https://checkstyle.org/dtds/configuration_1_3.dtd">
<module name="Checker">
    <property name="charset" value="UTF-8"/>
    <property name="severity" value="warning"/>
    <property name="fileExtensions" value="java, properties, xml"/>

    <!-- 文件长度限制 -->
    <module name="FileLength">
        <property name="max" value="3000"/>
    </module>

    <module name="TreeWalker">
        <!-- 包名规范：全小写，点分隔 -->
        <module name="PackageName">
            <property name="format" value="^[a-z]+(\.[a-z][a-z0-9]*)*$"/>
        </module>

        <!-- 类名规范：UpperCamelCase -->
        <module name="TypeName"/>

        <!-- 方法名规范：lowerCamelCase -->
        <module name="MethodName"/>

        <!-- 变量名规范：lowerCamelCase -->
        <module name="MemberName"/>

        <!-- 常量名规范：全大写，下划线分隔 -->
        <module name="ConstantName"/>

        <!-- 禁止使用 System.out.println -->
        <module name="RegexpSinglelineJava">
            <property name="format" value="System\.out\.println"/>
            <property name="message" value="请使用 SLF4J 日志，不要使用 System.out.println"/>
        </module>

        <!-- 禁止使用 e.printStackTrace() -->
        <module name="RegexpSinglelineJava">
            <property name="format" value="printStackTrace"/>
            <property name="message" value="请使用 SLF4J 日志打印异常，不要使用 printStackTrace"/>
        </module>

        <!-- 每个类必须有 Javadoc -->
        <module name="JavadocType"/>

        <!-- 方法必须有 Javadoc（非 getter/setter） -->
        <module name="JavadocMethod">
            <property name="accessModifiers" value="public, protected"/>
            <property name="allowMissingPropertyJavadoc" value="true"/>
        </module>

        <!-- 魔法数字检查（排除 0, 1, -1） -->
        <module name="MagicNumber">
            <property name="ignoreNumbers" value="-1, 0, 1, 2"/>
        </module>

        <!-- 嵌套 if-else 深度限制 -->
        <module name="NestedIfDepth">
            <property name="max" value="3"/>
        </module>

        <!-- 每个方法最大行数 -->
        <module name="MethodLength">
            <property name="max" value="80"/>
        </module>

        <!-- 参数数量限制 -->
        <module name="ParameterNumber">
            <property name="max" value="7"/>
        </module>

        <!-- 导入顺序（Java 标准库优先） -->
        <module name="CustomImportOrder">
            <property name="standardPackageRegExp" value="^(java|javax)\."/>
            <property name="thirdPartyPackageRegExp" value="^org|com"/>
            <property name="customImportOrderRules" value="STANDARD_JAVA_PACKAGE###THIRD_PARTY_PACKAGE###STATIC"/>
        </module>

        <!-- 未使用的 import -->
        <module name="UnusedImports"/>
    </module>

</module>
三、PMD（静态缺陷检测）
1. 特点
检测潜在的编程缺陷：空 catch 块、未使用的变量、性能问题等

规则集丰富，可自定义

2. 在 BOM 中配置
   xml
   <pluginManagement>
   <plugins>
   <!-- PMD 插件 -->
   <plugin>
   <groupId>org.apache.maven.plugins</groupId>
   <artifactId>maven-pmd-plugin</artifactId>
   <version>3.26.0</version>
   <configuration>
   <!-- 规则集：使用 PMD 自带的规则集，或自定义 -->
   <rulesets>
   <ruleset>rulesets/java/quickstart.xml</ruleset>
   <!-- 可追加公司自定义规则 -->
   <!-- <ruleset>${project.basedir}/../config/pmd/company-rules.xml</ruleset> -->
   </rulesets>
   <minimumTokens>100</minimumTokens>
   <targetJdk>21</targetJdk>
   <failOnViolation>true</failOnViolation>
   <excludes>
   <exclude>**/generated/**/*.java</exclude>
   </excludes>
   </configuration>
   <executions>
   <execution>
   <phase>verify</phase>
   <goals>
   <goal>check</goal>
   </goals>
   </execution>
   </executions>
   </plugin>
   </plugins>
   </pluginManagement>
3. 子模块使用
   xml
   <plugin>
   <groupId>org.apache.maven.plugins</groupId>
   <artifactId>maven-pmd-plugin</artifactId>
   </plugin>
4. 常用 PMD 规则说明
   规则 说明
   UnusedPrivateField 未使用的私有字段
   UnusedLocalVariable 未使用的局部变量
   EmptyCatchBlock 空 catch 块（吞掉异常）
   EmptyIfStmt 空 if 语句
   EmptyFinallyBlock 空 finally 块
   EmptySynchronizedBlock 空 synchronized 块
   DuplicateImports 重复的 import
   UnnecessaryConstructor 不必要的构造方法
   UnnecessaryModifier 不必要的修饰符
   AtLeastOneConstructor 类至少有一个构造方法（用于工具类）
   CompareObjectsWithEquals 使用 == 比较对象（应使用 equals）
   OverrideBothEqualsAndHashcode 重写 equals 时必须重写 hashCode
   CyclomaticComplexity 圈复杂度检查（方法逻辑复杂度过高）
   NPathComplexity NPath 复杂度检查
   四、SpotBugs（字节码缺陷分析）
1. 特点
   直接分析字节码，检测更底层的 Bug

包含 400+ 种错误模式：空指针、资源泄露、线程安全问题等

以前叫 FindBugs，是其继任者

2. 在 BOM 中配置
   xml
   <pluginManagement>
   <plugins>
   <!-- SpotBugs 插件 -->
   <plugin>
   <groupId>com.github.spotbugs</groupId>
   <artifactId>spotbugs-maven-plugin</artifactId>
   <version>4.8.6.0</version>
   <dependencies>
   <dependency>
   <groupId>com.github.spotbugs</groupId>
   <artifactId>spotbugs</artifactId>
   <version>4.8.6</version>
   </dependency>
   </dependencies>
   <configuration>
   <!-- 排除自动生成的代码 -->
   <excludeFilterFile>${project.basedir}/../config/spotbugs/spotbugs-exclude.xml</excludeFilterFile>
   <!-- 检查等级：low, medium, high -->
   <effort>Max</effort>
   <threshold>Low</threshold>
   <failOnError>true</failOnError>
   </configuration>
   <executions>
   <execution>
   <phase>verify</phase>
   <goals>
   <goal>check</goal>
   </goals>
   </execution>
   </executions>
   </plugin>
   </plugins>
   </pluginManagement>
3. 子模块使用
   xml
   <plugin>
   <groupId>com.github.spotbugs</groupId>
   <artifactId>spotbugs-maven-plugin</artifactId>
   </plugin>
4. 常见 SpotBugs 问题示例
   Bug 模式 说明
   NP_NULL_PARAM_DEREF 方法参数为 null 时被解引用
   NP_NULL_ON_SOME_PATH 某个路径上可能为 null
   RCN_REDUNDANT_NULLCHECK_WOULD_HAVE_BEEN_A_NPE 冗余的空检查
   OBL_UNSATISFIED_OBLIGATION 资源未关闭（流、连接）
   DM_DEFAULT_ENCODING 使用了平台默认编码（建议显式指定）
   ST_WRITE_TO_STATIC_FROM_INSTANCE 实例方法写入静态字段
   DP_DO_INSIDE_DO_PRIVILEGED 不应在 doPrivileged 中执行
   MS_SHOULD_BE_FINAL 静态字段不是 final
   MS_PKGPROTECT 静态字段应设为 private
   SE_BAD_FIELD Serializable 类包含非 transient 非序列化字段
5. 排除文件示例（spotbugs-exclude.xml）
   xml

<?xml version="1.0" encoding="UTF-8"?>
<FindBugsFilter>
    <!-- 排除自动生成的代码 -->
    <Match>
        <Source name="~.*\.Generated\..*"/>
    </Match>
    <!-- 排除测试代码 -->
    <Match>
        <Source name="~.*\.test\..*"/>
    </Match>
    <!-- 排除 Lombok 生成的代码 -->
    <Match>
        <Bug pattern="UWF_FIELD_NOT_INITIALIZED_IN_CONSTRUCTOR"/>
        <Class name="~.*\$\$BeanInfo$"/>
    </Match>
</FindBugsFilter>
五、统一配置规则文件的存放位置
为了所有子模块都能共享规则文件，建议在项目根目录创建 config 文件夹（与 BOM、Common 平级）：

text
workspace/
├── uiys-framework-bom/
├── uiys-common/
├── uiys-database-starter/
├── config/
│ ├── checkstyle/
│ │ └── checkstyle.xml
│ ├── pmd/
│ │ └── pmd-rules.xml
│ └── spotbugs/
│ └── spotbugs-exclude.xml
├── eshop-user/
└── eshop-order/
在 BOM 的插件配置中使用相对路径引用：

xml
<configLocation>${maven.multiModuleProjectDirectory}/config/checkstyle/checkstyle.xml</configLocation>
注意：${maven.multiModuleProjectDirectory} 是 Maven 3.3+
支持的内置属性，指向聚合工程的根目录。如果你的项目不是聚合工程（如你之前决定的不使用 <modules> 聚合），可以改用绝对路径或通过公司私服分发规则文件。

六、如何让检查在 verify 阶段强制执行
在 BOM 的 <pluginManagement> 中配置 <executions><execution><phase>verify</phase></execution></executions>
，然后在子模块中只需引入插件，即可自动在 verify 阶段执行。

如果希望所有子模块强制检查，而无需子模块自己声明插件，可以在 BOM 的 <build><plugins>（注意不是 <pluginManagement>
）中直接配置这些插件。但这样所有子模块都会被强制绑定，失去灵活性。

更灵活的做法是：在 BOM 的 pluginManagement 中定义好配置，子模块按需引入：

xml
<!-- 子模块中如果需要强制执行，只需添加 -->
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-checkstyle-plugin</artifactId>
        </plugin>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-pmd-plugin</artifactId>
        </plugin>
        <plugin>
            <groupId>com.github.spotbugs</groupId>
            <artifactId>spotbugs-maven-plugin</artifactId>
        </plugin>
    </plugins>
</build>
七、运行与查看报告
1. 执行检查
bash
# 执行 verify 阶段，自动触发所有检查
mvn clean verify

# 或者单独执行某个检查

mvn checkstyle:check
mvn pmd:check
mvn spotbugs:check

2. 查看报告
   检查报告默认生成在 target/site/ 目录下：

Checkstyle: target/checkstyle-result.xml

PMD: target/pmd.xml

SpotBugs: target/spotbugsXml.xml

在 IDEA 中可以通过插件（如 QAPlug）集成查看。

3. 跳过检查（不推荐）
   bash
   mvn clean verify -Dcheckstyle.skip=true -Dpmd.skip=true -Dspotbugs.skip=true
   八、工具对比与选型建议
   维度 Checkstyle PMD SpotBugs
   检查层级 源代码（AST） 源代码（AST） 字节码
   主要关注 代码风格、格式、命名 编程缺陷、性能、可维护性 运行时 Bug、空指针、资源泄露
   配置复杂度 中等 较低 中等
   误报率 低 中等 中等偏高（需要排除规则）
   与 Spring Boot 4 适配 ✅ 支持 Java 21 语法 ✅ 支持 Java 21 ✅ 支持 Java 21 字节码
   推荐定位 强制统一风格 发现通用缺陷 发现深层 Bug
   组合建议：

所有项目必须：集成 Checkstyle（统一代码风格）

推荐启用：PMD（发现常见的低质量问题）

核心业务模块：启用 SpotBugs（检测更深层 Bug）

自动化门禁：在 CI 流程中，如果任何检查失败，构建失败，阻断合入

九、完整的 BOM 配置片段
将以下内容整合到你的 uiys-framework-bom/pom.xml 的 <build><pluginManagement><plugins> 中：

xml
<!-- ====== 代码质量检查工具（子模块按需引入） ====== -->

<!-- 1. Checkstyle -->
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-checkstyle-plugin</artifactId>
    <version>3.6.0</version>
    <dependencies>
        <dependency>
            <groupId>com.puppycrawl.tools</groupId>
            <artifactId>checkstyle</artifactId>
            <version>10.21.0</version>
        </dependency>
    </dependencies>
    <configuration>
        <configLocation>${maven.multiModuleProjectDirectory}/config/checkstyle/checkstyle.xml</configLocation>
        <encoding>UTF-8</encoding>
        <consoleOutput>true</consoleOutput>
        <failsOnError>true</failsOnError>
        <excludes>**/generated/**/*.java,**/target/**/*.java</excludes>
    </configuration>
    <executions>
        <execution>
            <id>checkstyle-check</id>
            <phase>verify</phase>
            <goals><goal>check</goal></goals>
        </execution>
    </executions>
</plugin>

<!-- 2. PMD -->
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-pmd-plugin</artifactId>
    <version>3.26.0</version>
    <configuration>
        <rulesets>
            <ruleset>rulesets/java/quickstart.xml</ruleset>
        </rulesets>
        <targetJdk>21</targetJdk>
        <failOnViolation>true</failOnViolation>
        <excludes>
            <exclude>**/generated/**/*.java</exclude>
        </excludes>
    </configuration>
    <executions>
        <execution>
            <id>pmd-check</id>
            <phase>verify</phase>
            <goals><goal>check</goal></goals>
        </execution>
    </executions>
</plugin>

<!-- 3. SpotBugs -->
<plugin>
    <groupId>com.github.spotbugs</groupId>
    <artifactId>spotbugs-maven-plugin</artifactId>
    <version>4.8.6.0</version>
    <dependencies>
        <dependency>
            <groupId>com.github.spotbugs</groupId>
            <artifactId>spotbugs</artifactId>
            <version>4.8.6</version>
        </dependency>
    </dependencies>
    <configuration>
        <effort>Max</effort>
        <threshold>Medium</threshold>
        <failOnError>true</failOnError>
        <excludeFilterFile>${maven.multiModuleProjectDirectory}/config/spotbugs/spotbugs-exclude.xml</excludeFilterFile>
    </configuration>
    <executions>
        <execution>
            <id>spotbugs-check</id>
            <phase>verify</phase>
            <goals><goal>check</goal></goals>
        </execution>
    </executions>
</plugin>
十、落地建议
第一步（快速见效）：先在 uiys-common 模块中试点集成，验证规则文件是否合理。

第二步（逐步推广）：在 uiys-database-starter 和 eshop-user 等新模块中启用。

第三步（形成标准）：当规则稳定后，将规则文件发布到公司 Maven 私服，供所有项目使用。

第四步（CI 门禁）：在 Jenkins/GitLab CI 中配置，verify 阶段如果失败则构建失败。