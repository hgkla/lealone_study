# Lealone 数据库技术总结

## 1. 仓库概览

Lealone 是一个兼具 RDBMS 和 NoSQL 优点的面向微服务和 OLTP/OLAP 场景的单机与分布式关系数据库。

- **高性能分布式事务**：支持强一致性复制和全局快照隔离
- **全链路异步化**：使用少量线程处理大量并发，内置异步化 B-Tree
- **插件化架构**：存储引擎和事务引擎均可插拔
- **混合运行模式**：支持嵌入式、Client/Server、复制和分片模式
- **微服务友好**：支持通过 SQL 创建可托管的后端服务
- **轻量高效**：安装包仅 2M 左右，JDBC 连接创建快速

## 2. 目录结构

Lealone 采用模块化架构设计，各组件职责明确，层次清晰。核心模块包括存储引擎、事务引擎、SQL 引擎和网络层等。

```text
├── lealone-aose/        # 内置的 AOSE 存储引擎
├── lealone-aote/        # 内置的 AOTE 事务引擎
├── lealone-client/      # 客户端库
├── lealone-common/      # 公共工具类和接口
├── lealone-db/          # 核心数据库实现
├── lealone-dist/        # 发布包
├── lealone-main/        # 主程序入口
├── lealone-net/         # 网络层实现
├── lealone-olap/        # OLAP 相关功能
├── lealone-orm/         # ORM 框架
├── lealone-p2p/         # P2P 集群相关功能
├── lealone-server/      # 服务器实现
├── lealone-sql/         # SQL 引擎
└── lealone-test/        # 测试代码
```

* **lealone-aose/**：实现了 AOSE (Asynchronous Optimistic Storage Engine) 存储引擎，支持异步操作和优化的存储结构
* **lealone-aote/**：实现了 AOTE (Asynchronous Optimistic Transaction Engine) 事务引擎，支持异步事务处理
* **lealone-db/**：核心数据库实现，包含表、索引、用户、权限等基础功能
* **lealone-sql/**：SQL 解析和执行引擎，支持标准 SQL 语法
* **lealone-net/**：网络通信层，支持多种网络框架
* **lealone-orm/**：内置的类型安全 ORM 框架，无需配置文件和注解

## 3. 系统架构与主流程

Lealone 采用多层架构设计，各组件之间通过明确的接口进行交互，具有高度的模块化和可扩展性。

### 核心架构组件

1. **存储引擎层**：负责数据的持久化存储，支持多种存储引擎，内置 AOSE 引擎
2. **事务引擎层**：负责事务的管理和处理，支持多种事务引擎，内置 AOTE 引擎
3. **SQL 引擎层**：负责 SQL 的解析、优化和执行
4. **网络层**：负责客户端与服务器之间的通信
5. **微服务框架**：基于数据库技术实现的微服务支持

### 主流程

1. **连接建立**：客户端通过 JDBC 或其他协议连接到 Lealone 服务器
2. **SQL 解析**：SQL 引擎解析客户端发送的 SQL 语句
3. **执行计划生成**：优化器生成执行计划
4. **事务处理**：事务引擎管理事务的开始、提交和回滚
5. **存储操作**：存储引擎执行实际的数据读写操作
6. **结果返回**：将执行结果返回给客户端

### 运行模式

Lealone 支持四种运行模式，可根据需求灵活切换：

1. **嵌入式模式**：数据库作为应用的一部分运行
2. **Client/Server 模式**：传统的客户端-服务器架构
3. **复制模式**：数据在多个节点之间复制，提供高可用性
4. **分片模式**：数据分散存储在多个节点，提供水平扩展能力

## 4. 核心功能模块

### 4.1 存储引擎 (AOSE)

AOSE (Asynchronous Optimistic Storage Engine) 是 Lealone 内置的存储引擎，具有以下特点：

- **异步化设计**：全链路异步操作，提高并发处理能力
- **B-Tree 索引**：实现了新颖的异步化 B-Tree，支持高效的数据检索
- **列式存储**：支持 Page 级别的行列混合存储，减少内存使用
- **数据压缩**：支持数据压缩，减少存储空间
- **自动化分片**：支持数据自动分片，无需用户关心分片规则

核心类包括：
- `AOStorage`：存储引擎的主要实现
- `BTreeMap`：基于 B-Tree 的数据结构
- `BTreeStorage`：B-Tree 存储的实现

### 4.2 事务引擎 (AOTE)

AOTE (Asynchronous Optimistic Transaction Engine) 是 Lealone 内置的事务引擎，具有以下特点：

- **异步事务处理**：支持异步的事务操作，提高并发性能
- **分布式事务**：支持高性能分布式事务，保证数据一致性
- **强一致性复制**：确保数据在多个节点之间的一致性
- **全局快照隔离**：提供全局快照隔离级别，避免幻读

核心类包括：
- `AOTransactionEngine`：事务引擎的主要实现
- `AOTransaction`：事务的具体实现
- `RedoLog`：事务日志的实现

### 4.3 SQL 引擎

Lealone 的 SQL 引擎具有以下特点：

- **标准 SQL 支持**：支持标准 SQL 语法，兼容主流数据库
- **可暂停的、渐进式执行**：SQL 执行过程可以暂停和恢复
- **基于优先级的抢占式调度**：慢查询不会长期霸占 CPU
- **表达式编译**：支持 SQL 表达式的编译，提高执行效率
- **向量化**：支持向量化操作，提高数据处理效率

核心类包括：
- `LealoneSQLEngine`：SQL 引擎的主要实现
- `LealoneSQLParser`：SQL 解析器
- `Query`：查询的执行实现

### 4.4 微服务框架

Lealone 提供了基于数据库技术实现的微服务框架，具有以下特点：

- **简单易用**：开发分布式微服务应用跟开发单体应用一样简单
- **内置服务托管**：通过 CREATE SERVICE 语句创建可托管的后端服务
- **多语言支持**：支持 JavaScript 和 Python 等语言开发微服务
- **集成数据库能力**：微服务可以直接访问数据库，无需额外配置

### 4.5 ORM 框架

Lealone 内置了类型安全的 ORM 框架，具有以下特点：

- **类型安全**：提供编译时类型检查，避免运行时错误
- **无需配置**：不需要配置文件和注解，使用简单
- **链式 API**：提供流畅的链式 API，代码可读性高
- **支持 JSON**：内置 JSON 支持，方便处理半结构化数据

## 5. 核心 API/类/函数

### 5.1 Database 类

`Database` 是 Lealone 数据库的核心类，代表一个打开的数据库实例。

**主要功能**：
- 管理数据库对象（表、索引、用户等）
- 处理会话和事务
- 管理存储引擎和事务引擎
- 提供数据库操作的核心方法

**关键方法**：
- `init()`：初始化数据库
- `openDatabase()`：打开数据库
- `createSession(User user)`：创建新会话
- `addDatabaseObject(ServerSession session, DbObject obj, DbObjectLock lock)`：添加数据库对象
- `removeDatabaseObject(ServerSession session, DbObject obj, DbObjectLock lock)`：移除数据库对象

### 5.2 AOStorage 类

`AOStorage` 是 AOSE 存储引擎的核心实现，负责数据的实际存储和检索。

**主要功能**：
- 管理存储映射（StorageMap）
- 处理数据的读写操作
- 管理 B-Tree 索引
- 处理数据压缩和分片

### 5.3 AOTransaction 类

`AOTransaction` 是 AOTE 事务引擎的核心实现，负责事务的管理和处理。

**主要功能**：
- 管理事务的生命周期
- 处理事务的提交和回滚
- 管理事务日志
- 处理分布式事务

### 5.4 LealoneSQLEngine 类

`LealoneSQLEngine` 是 Lealone SQL 引擎的核心实现，负责 SQL 的解析和执行。

**主要功能**：
- 解析 SQL 语句
- 生成执行计划
- 执行 SQL 查询
- 处理结果集

### 5.5 ServerSession 类

`ServerSession` 代表一个客户端会话，负责处理客户端请求。

**主要功能**：
- 管理用户会话
- 执行 SQL 语句
- 管理事务
- 处理结果返回

## 6. 技术栈与依赖

Lealone 采用纯 Java 实现，核心技术栈和依赖如下：

| 技术/依赖 | 用途 | 来源 |
|---------|------|------|
| Java | 主要开发语言 | 核心 |
| B-Tree | 索引结构 | 内置实现 |
| NIO | 网络通信 | JDK 内置 |
| JDBC | 数据库连接 | JDK 内置 |
| Log4j2 | 日志系统 | 外部依赖 |
| Jackson | JSON 处理 | 外部依赖 |
| WiredTiger/MVStore/RocksDB | 可选存储引擎 | 插件 |
| Apache MINA/Netty/Vert.x | 可选网络框架 | 插件 |

## 7. 关键模块与典型用例

### 7.1 基本数据库操作

**功能说明**：执行基本的 SQL 操作，如创建表、插入数据、查询数据等。

**配置与依赖**：
- 依赖：lealone-client
- 配置：通过 JDBC URL 配置连接参数

**使用示例**：

```java
// 连接数据库
Connection conn = DriverManager.getConnection("jdbc:lealone:tcp://localhost/test");

// 创建表
Statement stmt = conn.createStatement();
stmt.executeUpdate("CREATE TABLE IF NOT EXISTS users (id INT PRIMARY KEY, name VARCHAR)");

// 插入数据
stmt.executeUpdate("INSERT INTO users VALUES (1, 'Lealone')");

// 查询数据
ResultSet rs = stmt.executeQuery("SELECT * FROM users");
while (rs.next()) {
    System.out.println(rs.getInt("id") + ", " + rs.getString("name"));
}

// 关闭连接
conn.close();
```

### 7.2 微服务开发

**功能说明**：使用 Lealone 的微服务框架创建和部署微服务。

**配置与依赖**：
- 依赖：lealone-server
- 配置：在 lealone.yaml 中配置服务参数

**使用示例**：

```sql
-- 创建服务
CREATE SERVICE IF NOT EXISTS hello_service (
    IMPLEMENTATION 'org.lealone.examples.service.HelloService',
    INIT_PARAMS '{}'
);

-- 调用服务
CALL hello_service.say_hello('World');
```

### 7.3 ORM 框架使用

**功能说明**：使用 Lealone 内置的 ORM 框架进行对象关系映射。

**配置与依赖**：
- 依赖：lealone-orm
- 配置：无需额外配置

**使用示例**：

```java
// 定义模型
public class User extends Model<User> {
    public static final User dao = new User(null);
    
    public final PInteger id = new PInteger(this, "id");
    public final PString name = new PString(this, "name");
    
    public User() {
        super("users");
    }
    
    public User(String tableName) {
        super(tableName);
    }
}

// 使用模型
// 插入数据
new User().id.set(1).name.set("Lealone").insert();

// 查询数据
User user = User.dao.where().id.eq(1).findOne();
System.out.println(user.name.get());

// 更新数据
user.name.set("Updated").update();

// 删除数据
user.delete();
```

## 8. 配置、部署与开发

### 8.1 配置

Lealone 的主要配置文件是 `lealone.yaml`，位于 `lealone-dist/conf/` 目录。主要配置项包括：

- **网络配置**：端口、主机等
- **存储配置**：存储引擎、缓存大小等
- **事务配置**：事务隔离级别、日志同步方式等
- **安全配置**：用户认证、权限等

### 8.2 部署

Lealone 支持多种部署方式：

1. **嵌入式部署**：将 Lealone 作为库嵌入到应用中
2. **独立服务器**：通过 `lealone.bat` 或 `lealone.sh` 启动独立服务器
3. **集群部署**：配置多个节点组成集群

### 8.3 开发流程

1. **添加依赖**：在项目中添加 Lealone 相关依赖
2. **连接数据库**：使用 JDBC 或 ORM 框架连接数据库
3. **开发应用**：编写 SQL 语句或使用 ORM API 操作数据
4. **部署应用**：将应用部署到生产环境

## 9. 监控与维护

Lealone 提供了多种监控和维护工具：

- **Ops Center**：Web 客户端，用于监控和管理数据库
- **SQL Shell**：命令行工具，用于执行 SQL 语句
- **日志系统**：基于 Log4j2 的日志系统，记录数据库运行状态
- **备份与恢复**：支持数据库备份和恢复操作

## 10. 总结与亮点回顾

Lealone 是一个具有创新性的数据库系统，融合了 RDBMS 和 NoSQL 的优点，特别适合微服务和 OLTP/OLAP 场景。

### 核心亮点

1. **全链路异步化**：从存储到事务再到网络，全链路异步设计，提高并发处理能力
2. **插件化架构**：存储引擎和事务引擎均可插拔，支持多种存储和事务模式
3. **混合运行模式**：支持从单机到分布式的多种运行模式，灵活适应不同场景
4. **微服务友好**：内置微服务框架，使分布式应用开发变得简单
5. **高效存储**：支持列式存储和数据压缩，减少存储空间和内存使用
6. **智能调度**：基于 SQL 优先级的抢占式调度，避免慢查询影响整体性能
7. **轻量设计**：安装包仅 2M 左右，启动快速，资源占用少
8. **类型安全 ORM**：内置类型安全的 ORM 框架，提高开发效率和代码质量

Lealone 的设计理念和技术实现为现代应用提供了一个高效、灵活、可靠的数据库解决方案，特别适合云原生和微服务架构。其创新性的异步化设计和插件化架构为数据库技术的发展提供了新的思路。

作为一个开源项目，Lealone 展示了如何构建一个现代化的数据库系统，既保持了传统关系型数据库的可靠性和一致性，又融合了 NoSQL 数据库的灵活性和高性能。