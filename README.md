# 🎓 学生成绩管理系统 — 个人技术博客

> **作者**：贺俊泽 | **课程**：Java 课程设计 | **项目**：Student Score Management System
> 本文档为个人负责模块的技术实现博客，涵盖需求分析、课程与班级管理、数据持久层设计、前端页面开发、系统联调测试等模块的详细实现过程。

> 🔗 **团队博客地址**：[qlu_java_project](https://github.com/zm2qs5nhks-collab/qlu_java_project)

---

## 📌 一、项目概述

本项目是一个基于 **Spring Boot** 的全栈 Web 应用——学生成绩管理系统，面向高校教务场景，提供学生信息管理、课程管理、成绩录入与查询、学习情况报表生成、成绩分布可视化等核心功能。

本人在项目中承担以下模块：

| 负责模块 | 说明 |
|:---------|:-----|
| 需求分析 | 功能需求梳理、用例分析、功能点整理 |
| 功能模块开发 | 课程管理、班级管理、用户认证模块 |
| 数据库设计与优化 | 5 个 Repository 接口、JPQL 自定义查询 |
| 前端页面开发 | 14 个 Thymeleaf 模板页面的设计与实现 |
| 系统联调与测试 | 前后端联调、Spring Boot Test 集成测试 |

---

## 📋 二、需求分析

### 2.1 功能需求梳理

在项目启动阶段，本人负责对系统的功能需求进行全面梳理，将系统划分为六大功能模块：

| 模块 | 核心功能点 | 优先级 |
|:-----|:----------|:-------|
| 用户认证 | 登录、退出、Session 拦截 | P0（必须） |
| 学生管理 | 增删改查、学号自动生成、模糊搜索 | P0（必须） |
| 成绩管理 | 批量录入、按学号/姓名查询、单条编辑删除 | P0（必须） |
| 课程管理 | 课程的增删改查、预置课程初始化 | P1 |
| 班级管理 | 班级的增删改查、学生班级归属 | P1 |
| 统计报表 | 学习情况报表、成绩分布可视化、Excel 导出 | P2（加分） |

### 2.2 关键业务规则

通过需求分析，明确了以下核心业务规则：

- **学号规则**：格式 `20260001` 起始，自动递增生成，前端不可修改，后端防止篡改
- **成绩录入规则**：同一学生对同一课程只有一条成绩记录（INSERT OR UPDATE 语义）
- **删除规则**：删除学生时必须先级联删除其所有成绩，保证数据引用完整性
- **登录规则**：所有业务页面必须登录后才能访问，未登录统一重定向到登录页

---

## 🗄 三、数据库设计与优化

### 3.1 数据表设计

本人参与设计了 5 张核心数据表的字段结构：

**Cls（班级表）**：

```java
@Entity
@Table(name = "class")  // "class" 是 SQL 保留字，但 JPA 会自动加反引号处理
public class Cls {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    // IDENTITY 自增策略：由 MySQL AUTO_INCREMENT 管理主键值
    // 插入新记录时无需手动指定 id，数据库自动分配
    private Integer id;

    private String name;  // 班级名称，如"计科（拔尖）25-1"
}
```

**Course（课程表）**：

```java
@Entity
@Table(name = "course")
public class Course {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)  // 主键自增
    private Integer id;

    @Column(nullable = false)  // 课程名不允许为空
    private String name;       // 课程名称，如"数学"、"Java"、"体育"

    private Integer credit;    // 学分，如 4 学分
}
```

**UserAccount（用户表）**：

```java
@Entity
@Table(name = "user_account")
public class UserAccount {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Integer id;

    @Column(unique = true, nullable = false)  // 用户名唯一 + 非空
    private String username;

    @Column(nullable = false)  // 密码非空
    private String password;

    private String role;  // 角色字段，预留权限扩展（如 admin / teacher）
}
```

### 3.2 数据持久层（Repository）设计与优化

本人负责全部 **5 个 Repository 接口**的设计与编写。Spring Data JPA 的核心理念是：**只需声明接口和方法签名，框架自动生成 SQL**。

**基础 CRUD Repository（ClsRepository / CourseRepository）**：

```java
public interface ClsRepository extends JpaRepository<Cls, Integer> {
    // ★ 继承 JpaRepository 后自动拥有以下方法（无需手写一行 SQL）:
    //   findAll()        → SELECT * FROM class
    //   findById(id)     → SELECT * FROM class WHERE id = ?
    //   save(entity)     → INSERT 或 UPDATE（取决于 id 是否为 null）
    //   deleteById(id)   → DELETE FROM class WHERE id = ?
    //   count()          → SELECT COUNT(*) FROM class
    //   existsById(id)   → SELECT COUNT(*) > 0 FROM class WHERE id = ?
    //
    // JpaRepository<Cls, Integer>:
    //   第一个泛型参数是实体类型 Cls
    //   第二个泛型参数是主键类型 Integer
}
```

**自定义查询 Repository（StudentRepository）**：

```java
public interface StudentRepository extends JpaRepository<Student, Integer> {
    // === Spring Data 方法命名规则自动生成查询 ===

    List<Student> findByNameContaining(String name);
    // 方法名拆解: find + By + Name + Containing
    //   findBy → 查询
    //   Name   → 按 name 字段查询
    //   Containing → 模糊匹配 LIKE %value%
    // 生成 SQL: SELECT * FROM student WHERE name LIKE '%?%'

    Student findByStudentNo(String studentNo);
    // 方法名拆解: find + By + StudentNo
    // 生成 SQL: SELECT * FROM student WHERE student_no = ?
    // 注意: 返回单个实体，若查不到则返回 null

    // === JPQL 自定义查询（用于复杂场景）===

    @Query("SELECT MAX(s.studentNo) FROM Student s")
    String findMaxStudentNo();
    // @Query: 当方法命名规则无法表达时，手写 JPQL 查询
    // JPQL vs SQL:
    //   JPQL 操作的是实体对象和属性，不是表和列
    //   "Student"    是 Java 实体类名（非表名）
    //   "s.studentNo" 是实体属性名（非列名 student_no）
    //   生成 SQL: SELECT MAX(student_no) FROM student
    // 用途: 获取最大学号，用于自动生成新学号
}
```

**复杂 JPQL 查询（ScoreRepository）**：

```java
public interface ScoreRepository extends JpaRepository<Score, Integer> {

    // === 方法命名规则查询（简单场景）===
    List<Score> findByStudentId(Integer studentId);
    // 生成: SELECT * FROM score WHERE student_id = ?

    List<Score> findByCourseId(Integer courseId);
    // 生成: SELECT * FROM score WHERE course_id = ?

    Optional<Score> findByStudentIdAndCourseId(Integer studentId, Integer courseId);
    // 方法名: find + By + StudentId + And + CourseId
    // And 连接多个条件，同时满足
    // 返回 Optional: 明确表达"可能查不到"的语义，避免 NPE

    // === @Query 手写 JPQL（复杂关联查询）===

    @Query("SELECT s FROM Score s WHERE s.student.studentNo = :studentNo")
    List<Score> findByStudentNo(@Param("studentNo") String studentNo);
    // JPQL 关联查询: s.student.studentNo
    // Hibernate 自动生成 JOIN:
    //   SELECT s.* FROM score s
    //   JOIN student st ON s.student_id = st.id
    //   WHERE st.student_no = ?
    // 无需手写 JOIN，JPA 根据实体关联自动推导

    @Query("SELECT s FROM Score s WHERE s.student.name LIKE %:name%")
    List<Score> findByStudentNameLike(@Param("name") String name);
    // LIKE %:name%: JPQL 模糊查询
    // s.student.name → 自动跨表 JOIN student 表获取姓名

    // === @Modifying: 非 SELECT 语句必须加此注解 ===

    @Modifying  // 声明这是修改数据的操作（DELETE/UPDATE），非查询
    @Transactional  // 声明事务，确保操作的原子性
    @Query("DELETE FROM Score s WHERE s.student.id = :studentId")
    void deleteByStudentId(@Param("studentId") Integer studentId);
    // 用途: 删除学生时，先批量删除其所有成绩
    // JPQL 批量删除比逐条 delete 效率高得多（1 条 SQL vs N 条 SQL）
    // @Modifying 是必须的——Spring Data JPA 默认认为 @Query 是 SELECT
}
```

**UserAccountRepository**：

```java
public interface UserAccountRepository extends JpaRepository<UserAccount, Integer> {
    Optional<UserAccount> findByUsername(String username);
    // 根据用户名查询账号，用于登录验证
    // 返回 Optional: 用户名可能不存在，强制调用方处理空值情况
    // 生成 SQL: SELECT * FROM user_account WHERE username = ?
}
```

---

## ⚙ 四、功能模块开发

### 4.1 课程管理模块（CourseController + CourseService）

**CourseService**：

```java
@Service  // @Service: 声明为 Spring 管理的业务 Bean，被 Controller 通过 @Autowired 注入
public class CourseService {
    @Autowired  // 自动注入 CourseRepository 实例（Spring IOC 容器管理）
    private CourseRepository courseRepo;

    public List<Course> getAll() {
        return courseRepo.findAll();
        // findAll(): JpaRepository 内置方法，查询全部记录
    }

    public Optional<Course> getById(Integer id) {
        return courseRepo.findById(id);
        // findById 返回 Optional<Course>，而非可能为 null 的 Course
        // Optional 的好处: 强制调用方处理"查不到"的情况，减少 NPE
    }

    public Course save(Course course) {
        return courseRepo.save(course);
        // save() 的双重语义:
        //   course.id == null → INSERT INTO course(name, credit) VALUES (?, ?)
        //   course.id != null → UPDATE course SET name=?, credit=? WHERE id=?
        // JPA 通过 id 判断是新增还是修改，无需手动区分
    }

    public void delete(Integer id) {
        courseRepo.deleteById(id);
        // 删除对应 SQL: DELETE FROM course WHERE id = ?
        // 注意: 如果课程被成绩表引用，删除会失败（外键约束保护）
    }
}
```

**CourseController**：

```java
@Controller  // @Controller: 声明为 Spring MVC 控制器，处理 HTTP 请求
public class CourseController {
    @Autowired
    private CourseService courseService;  // 依赖注入 Service

    @GetMapping("/course/list")  // @GetMapping: 只响应 GET 请求
    public String courseList(Model model) {
        // Model: Spring MVC 的数据容器，用于向视图传递数据
        List<Course> courseList = courseService.getAll();
        model.addAttribute("courseList", courseList);
        // addAttribute: 将数据放入 Model，键为 "courseList"
        // 前端 Thymeleaf 通过 ${courseList} 获取此数据
        return "courseList";
        // return "courseList": 返回视图名
        // Spring 自动拼接为: templates/courseList.html
    }

    @GetMapping("/course/toAdd")
    public String toAdd(Model model) {
        model.addAttribute("course", new Course());
        // ★ 传入空 Course 对象的关键原因:
        //   新增页面使用 th:object="${course}" 绑定表单
        //   如果 Model 中没有 course 属性，Thymeleaf 解析模板会报错
        //   new Course() 提供一个空壳对象，确保模板正常渲染
        return "addCourse";  // 复用同一模板，新增/编辑通用
    }

    @PostMapping("/course/save")  // @PostMapping: 只响应 POST 请求
    public String save(Course course) {
        // Spring MVC 自动将表单参数绑定到 Course 对象:
        //   <input name="name">    → course.setName(...)
        //   <input name="credit">  → course.setCredit(...)
        courseService.save(course);
        return "redirect:/course/list";
        // "redirect:": 重定向到课程列表页
        // 使用 redirect 而非直接返回视图，避免刷新页面时重复提交表单
    }

    @GetMapping("/course/delete/{id}")
    public String delete(@PathVariable Integer id) {
        // @PathVariable: 从 URL 路径中提取 {id} 参数
        // 例如 /course/delete/3 → id = 3
        courseService.delete(id);
        return "redirect:/course/list";
    }

    @GetMapping("/course/toEdit/{id}")
    public String toEdit(@PathVariable Integer id, Model model) {
        Optional<Course> course = courseService.getById(id);
        course.ifPresent(c -> model.addAttribute("course", c));
        // ifPresent: Optional 的安全取值方式
        // 如果 id 对应的课程存在，将课程对象放入 Model
        // 不存在则不做任何操作（防止 NPE）
        return "addCourse";  // 与新增共用同一模板
    }
}
```

### 4.2 班级管理模块（ClsController + ClsService）

班级管理模块与课程管理模块的架构完全一致，遵循相同的 **Controller → Service → Repository** 模式，这里不再重复列出。两者的对比：

| 对比维度 | 课程管理 | 班级管理 |
|:---------|:---------|:---------|
| 实体 | `Course`（name, credit） | `Cls`（name） |
| 路由前缀 | `/course/` | `/class/` |
| 视图模板 | `courseList.html` / `addCourse.html` | `classList.html` / `addClass.html` |
| 业务关联 | 成绩录入时选择课程 | 学生新增时选择班级 |

### 4.3 用户认证模块（UserAccountService）

```java
@Service
public class UserAccountService {
    @Autowired
    private UserAccountRepository userRepo;

    public Optional<UserAccount> findUserByUsername(String username) {
        return userRepo.findByUsername(username);
        // 根据用户名查询账号信息
        // 返回 Optional: 用户名可能不存在（输错用户名的情况）
        // Controller 层通过 isPresent() 判断 + 密码比对完成登录验证
    }
}
```

**登录验证逻辑（LoginController）**：

```java
@PostMapping("/login")
public String login(@RequestParam String username,
                    @RequestParam String password,
                    Model model, HttpSession session) {

    // Step 1: 查数据库验证用户是否存在
    Optional<UserAccount> user = userService.findUserByUsername(username);

    // Step 2: 双重验证——用户存在 + 密码匹配
    if (user.isPresent() && user.get().getPassword().equals(password)) {
        // Step 3: 登录成功，将用户信息写入 Session
        session.setAttribute("user", user.get());
        // Session 机制:
        //   服务器在内存中创建一个 Session 对象
        //   通过 Cookie(JSESSIONID) 发送给浏览器
        //   后续请求浏览器自动携带 JSESSIONID，服务器据此找回 Session

        return "redirect:/index";
        // 重定向到首页，地址栏变化，避免刷新重新提交
    }

    // Step 4: 登录失败，回显错误信息
    model.addAttribute("msg", "账号或密码错误");
    return "login";  // 返回登录页，显示红色错误提示
}
```

---

## 🖥 五、前端页面开发

本人负责全部 **14 个 Thymeleaf 模板页面**的开发，涵盖从登录到数据管理的所有前端界面。

### 5.1 页面清单

| 分类 | 模板文件 | 页面功能 | 核心 Thymeleaf 语法 |
|:-----|:---------|:---------|:-------------------|
| 认证 | `login.html` | 登录表单 + 错误提示 | `th:if` 条件显示 |
| 导航 | `index.html` | 功能模块导航主页 | 静态 HTML + CSS |
| 学生 | `studentList.html` | 学生列表 + 模糊搜索 | `th:each` 遍历 + 搜索表单 |
| 学生 | `addStudent.html` | 新增/编辑学生表单 | `th:object` 表单绑定 |
| 成绩 | `scoreList.html` | 成绩列表 + 学号/姓名搜索 | `th:each` + `th:if` |
| 成绩 | `addScore.html` | 单条成绩录入 | `th:field` 下拉框绑定 |
| 成绩 | `addScoreBatch.html` | 全学生批量录入 | `th:each` 渲染学生行 |
| 课程 | `courseList.html` | 课程列表 | `th:each` 遍历 |
| 课程 | `addCourse.html` | 新增/编辑课程 | `th:object` + `th:action` |
| 班级 | `classList.html` | 班级列表 | `th:each` 遍历 |
| 班级 | `addClass.html` | 新增/编辑班级 | `th:object` + `th:action` |
| 报表 | `scoreReport.html` | 学习情况报表表格 | `th:each` 多层遍历 |
| 可视化 | `scoreDistribution.html` | 成绩分布柱状图 | `th:each` + CSS 计算 |
| 工具 | `dataGenerator.html` | 测试数据参数配置 | 表单 + 结果回显 |

### 5.2 Thymeleaf 核心技术实现

**列表渲染（studentList.html）**：

```html
<!-- th:each: 遍历学生列表，每次迭代生成一行 <tr> -->
<tr th:each="stu : ${studentList}">
    <!-- stu: 当前迭代变量 -->
    <!-- ${studentList}: 从 Model 中取出的学生列表 -->
    <td th:text="${stu.studentNo}">20260001</td>
    <td th:text="${stu.name}">张三</td>
    <td th:text="${stu.gender}">男</td>
    <td th:text="${stu.birthday}">2005-01-01</td>
    <td th:text="${stu.cls?.name}">计科25-1</td>
    <td>
        <a th:href="@{/student/toEdit/} + ${stu.id}">编辑</a>
        <a th:href="@{/student/delete/} + ${stu.id}"
           onclick="return confirm('确定删除？')">删除</a>
    </td>
</tr>
```

**条件显示（login.html）**：

```html
<div th:if="${msg != null}" class="error-msg">
    <span th:text="${msg}">账号或密码错误</span>
</div>
```

**表单绑定（addStudent.html）**：

```html
<form th:action="@{/student/save}" th:object="${student}" method="post">
    <input type="text" th:field="*{studentNo}"
           th:disabled="${student.id != null}" />
    <input type="text" th:field="*{name}" />
    <select th:field="*{cls.id}">
        <option th:each="c : ${clsList}"
                th:value="${c.id}"
                th:text="${c.name}">班级名</option>
    </select>
    <input type="hidden" th:field="*{id}" />
</form>
```

**批量录入成绩（addScoreBatch.html）**：

```html
<form th:action="@{/score/saveBatch}" method="post">
    <input type="hidden" name="courseId" th:value="${selectedCourseId}" />
    <table>
        <tr th:each="stu, iterStat : ${studentList}">
            <td th:text="${iterStat.count}">1</td>
            <td th:text="${stu.studentNo}">20260001</td>
            <td th:text="${stu.name}">张三</td>
            <td>
                <input type="hidden" name="studentIds" th:value="${stu.id}" />
                <input type="number" name="scores" step="0.1" min="0" max="100"
                       th:value="${existingScoreMap.get(stu.id)}" />
            </td>
        </tr>
    </table>
</form>
```

### 5.3 前端设计原则

- **新增/编辑共用模板**：`addStudent.html` 同时服务新增和编辑，通过 `student.id` 是否为 null 判断模式，减少代码重复
- **空对象防御**：每个表单页面在 Controller 中预先放入空实体对象，防止 Thymeleaf 解析 `th:object` 时 NPE
- **PRG 模式**（Post-Redirect-Get）：表单提交成功后 `redirect:` 重定向，避免用户刷新页面重复提交
- **用户友好**：删除操作添加 JavaScript `confirm()` 确认弹窗，避免误操作

---

## 🧪 六、系统联调与测试

### 6.1 前后端联调

在系统开发后期，本人负责前后端联调工作，主要解决了以下问题：

| 问题 | 原因 | 解决方案 |
|:-----|:-----|:---------|
| 新增页面报 NPE | Model 中没有空实体对象 | Controller 中预先 `model.addAttribute("entity", new Entity())` |
| 编辑时学号被修改 | 前端 disabled 可被绕过 | 后端 `save()` 强制从数据库还原学号 |
| 中文文件名下载乱码 | HTTP 头不支持中文 | `URLEncoder.encode(filename, "UTF-8")` |
| 删除学生后成绩残留 | 未做级联删除 | `@Transactional` + 先删成绩再删学生 |
| 批量录入空值报错 | 未填分的输入框传了空串 | 前端 `step="0.1"` + 后端 `if (scoreValue == null) continue` |

### 6.2 集成测试

编写了 Spring Boot 集成测试，验证应用上下文正常加载：

```java
@SpringBootTest  // 启动完整的 Spring 应用上下文
class StudentScoreApplicationTests {

    @Test
    void contextLoads() {
        // 这是一个"冒烟测试"（Smoke Test）
        // 验证点:
        //   1. Spring 容器能否成功启动
        //   2. 所有 Bean 能否正确创建和注入
        //   3. 数据库连接是否正常（如果配置了数据源）
        //   4. 配置文件是否有语法错误
        // 如果此测试通过，说明项目基础设施没问题
        // 如果此测试失败，说明存在配置错误或依赖缺失
    }
}
```

---

## 🎯 七、总结与收获

通过本次课程设计，我们深入实践了以下技能：

### 1. 需求分析能力
从零梳理一个 Web 信息管理系统的全部功能需求，将模糊的"做个系统"转化为可执行的功能清单，明确了优先级和业务规则。

### 2. Spring Data JPA 持久层设计
掌握了 JpaRepository 的方法命名规则查询（`findByNameContaining`、`findByStudentIdAndCourseId`），以及 `@Query` 手写 JPQL 自定义查询。理解了 `@Modifying`、`@Transactional`、`@Param` 等注解的配合使用。

### 3. Thymeleaf 模板引擎
从零学习 Thymeleaf，掌握了 `th:each` 遍历、`th:if` 条件、`th:object` 表单绑定、`th:field` 数据绑定、`th:href` URL 构建等核心语法。理解了新增/编辑共用模板、空对象防御等前端设计模式。

### 4. 前后端联调经验
在实际联调中遇到并解决了 NPE 防御、学号安全、中文编码、级联删除、空值处理等一系列工程问题，积累了宝贵的调试经验。

### 5. 数据库设计
参与设计了 5 张表的字段结构和实体关系，理解了外键约束、唯一约束、级联操作等数据库设计要点。

### 6. 团队协作
与队友分工明确、接口约定清晰（Controller 路由、Service 方法签名、Model 属性名），保证了各模块的顺利集成。

---

> 📅 **最后更新**：2026年6月26日
> ✍️ **作者**：贺俊泽
> 🏫 **齐鲁工业大学（QLU）** | 计科（拔尖）25-1
