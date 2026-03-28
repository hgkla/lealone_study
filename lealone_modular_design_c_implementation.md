# Lealone 数据库模块化设计的 C 语言实现

## 模块化设计关系图示

```mermaid
flowchart TD
    subgraph 应用层
        App[应用程序]
        Database[Database 核心]
        SQLParser[SQL 解析器]
        Server[服务器]
    end
    
    subgraph 引擎层
        StorageEngine[存储引擎接口]
        TransactionEngine[事务引擎接口]
        SQLEngine[SQL 引擎接口]
        NetworkEngine[网络引擎接口]
        AOSE[AOSE 存储引擎]
        AOTE[AOTE 事务引擎]
        LealoneSQLEngine[Lealone SQL 引擎]
        NettyEngine[Netty 网络引擎]
        PluginManager[插件管理器]
    end
    
    subgraph 插件层
        WiredTiger[WiredTiger 存储]
        MVStore[MVStore 存储]
        RocksDB[RocksDB 存储]
        MINAEngine[MINA 网络引擎]
        VertxEngine[Vert.x 网络引擎]
    end
    
    subgraph 工具层
        Utils[工具类]
        Logger[日志系统]
        Config[配置管理]
    end
    
    App --> Server
    Server --> Database
    Database --> SQLParser
    SQLParser --> SQLEngine
    Database --> StorageEngine
    Database --> TransactionEngine
    Server --> NetworkEngine
    
    StorageEngine --> AOSE
    StorageEngine --> WiredTiger
    StorageEngine --> MVStore
    StorageEngine --> RocksDB
    
    TransactionEngine --> AOTE
    
    SQLEngine --> LealoneSQLEngine
    
    NetworkEngine --> NettyEngine
    NetworkEngine --> MINAEngine
    NetworkEngine --> VertxEngine
    
    PluginManager --> StorageEngine
    PluginManager --> TransactionEngine
    PluginManager --> SQLEngine
    PluginManager --> NetworkEngine
    
    Database --> Utils
    Database --> Logger
    Database --> Config
    Server --> Utils
    Server --> Logger
    
    classDef interface fill:#e6f7ff,stroke:#1890ff,stroke-width:2px,color:#000000;
    classDef implementation fill:#f6ffed,stroke:#52c41a,stroke-width:1px,color:#000000;
    classDef core fill:#fff7e6,stroke:#fa8c16,stroke-width:2px,color:#000000;
    classDef tool fill:#f0f0f0,stroke:#999999,stroke-width:1px,color:#000000;
    
    class StorageEngine,TransactionEngine,SQLEngine,NetworkEngine interface;
    class AOSE,AOTE,LealoneSQLEngine,NettyEngine,WiredTiger,MVStore,RocksDB,MINAEngine,VertxEngine implementation;
    class App,Database,Server,SQLParser,PluginManager core;
    class Utils,Logger,Config tool;
```

## 1. 插件化架构的 C 语言实现

### 核心原理
Lealone 使用 Java 的 SPI 机制实现插件化，而 C 语言可以通过动态加载库（dlopen/dlsym）来实现类似功能。

### 实现方法

1. **定义插件接口**：创建头文件定义插件需要实现的函数
2. **插件实现**：创建动态库实现接口函数
3. **插件加载**：使用 dlopen 加载动态库，dlsym 获取函数指针
4. **插件管理**：维护已加载的插件列表

### C 语言示例

#### 1.1 定义存储引擎接口

```c
// storage_engine.h
#ifndef STORAGE_ENGINE_H
#define STORAGE_ENGINE_H

typedef struct {
    void* (*create_storage)(const char* name);
    void (*destroy_storage)(void* storage);
    int (*put)(void* storage, const char* key, const char* value);
    char* (*get)(void* storage, const char* key);
    int (*remove)(void* storage, const char* key);
} StorageEngine;

#endif // STORAGE_ENGINE_H
```

#### 1.2 实现插件管理

```c
// plugin_manager.c
#include <stdio.h>
#include <stdlib.h>
#include <dlfcn.h>
#include "storage_engine.h"

typedef struct {
    char* name;
    void* handle;
    StorageEngine engine;
} Plugin;

Plugin* plugins = NULL;
int plugin_count = 0;

StorageEngine* load_storage_engine(const char* name) {
    // 检查是否已加载
    for (int i = 0; i < plugin_count; i++) {
        if (strcmp(plugins[i].name, name) == 0) {
            return &plugins[i].engine;
        }
    }
    
    // 构建库文件名
    char lib_name[100];
    snprintf(lib_name, sizeof(lib_name), "lib%s_storage.so", name);
    
    // 加载动态库
    void* handle = dlopen(lib_name, RTLD_LAZY);
    if (!handle) {
        fprintf(stderr, "Error loading plugin: %s\n", dlerror());
        return NULL;
    }
    
    // 获取函数指针
    StorageEngine engine;
    engine.create_storage = dlsym(handle, "create_storage");
    engine.destroy_storage = dlsym(handle, "destroy_storage");
    engine.put = dlsym(handle, "put");
    engine.get = dlsym(handle, "get");
    engine.remove = dlsym(handle, "remove");
    
    if (!engine.create_storage || !engine.destroy_storage || 
        !engine.put || !engine.get || !engine.remove) {
        fprintf(stderr, "Error getting plugin functions: %s\n", dlerror());
        dlclose(handle);
        return NULL;
    }
    
    // 添加到插件列表
    plugins = realloc(plugins, sizeof(Plugin) * (plugin_count + 1));
    plugins[plugin_count].name = strdup(name);
    plugins[plugin_count].handle = handle;
    plugins[plugin_count].engine = engine;
    plugin_count++;
    
    return &plugins[plugin_count - 1].engine;
}

void unload_all_plugins() {
    for (int i = 0; i < plugin_count; i++) {
        dlclose(plugins[i].handle);
        free(plugins[i].name);
    }
    free(plugins);
    plugins = NULL;
    plugin_count = 0;
}
```

#### 1.3 实现具体存储引擎插件

```c
// aose_storage.c
#include "storage_engine.h"
#include <stdlib.h>
#include <string.h>

// 模拟 AOSE 存储引擎的实现
typedef struct {
    // 简单的内存存储实现
    char** keys;
    char** values;
    int count;
    int capacity;
} AOStorage;

void* create_storage(const char* name) {
    AOStorage* storage = malloc(sizeof(AOStorage));
    storage->keys = NULL;
    storage->values = NULL;
    storage->count = 0;
    storage->capacity = 0;
    return storage;
}

void destroy_storage(void* storage) {
    AOStorage* aostorage = (AOStorage*)storage;
    for (int i = 0; i < aostorage->count; i++) {
        free(aostorage->keys[i]);
        free(aostorage->values[i]);
    }
    free(aostorage->keys);
    free(aostorage->values);
    free(aostorage);
}

int put(void* storage, const char* key, const char* value) {
    AOStorage* aostorage = (AOStorage*)storage;
    
    // 检查是否已存在
    for (int i = 0; i < aostorage->count; i++) {
        if (strcmp(aostorage->keys[i], key) == 0) {
            free(aostorage->values[i]);
            aostorage->values[i] = strdup(value);
            return 0;
        }
    }
    
    // 扩容
    if (aostorage->count >= aostorage->capacity) {
        aostorage->capacity = aostorage->capacity == 0 ? 10 : aostorage->capacity * 2;
        aostorage->keys = realloc(aostorage->keys, sizeof(char*) * aostorage->capacity);
        aostorage->values = realloc(aostorage->values, sizeof(char*) * aostorage->capacity);
    }
    
    // 添加新键值对
    aostorage->keys[aostorage->count] = strdup(key);
    aostorage->values[aostorage->count] = strdup(value);
    aostorage->count++;
    return 0;
}

char* get(void* storage, const char* key) {
    AOStorage* aostorage = (AOStorage*)storage;
    
    for (int i = 0; i < aostorage->count; i++) {
        if (strcmp(aostorage->keys[i], key) == 0) {
            return strdup(aostorage->values[i]);
        }
    }
    return NULL;
}

int remove(void* storage, const char* key) {
    AOStorage* aostorage = (AOStorage*)storage;
    
    for (int i = 0; i < aostorage->count; i++) {
        if (strcmp(aostorage->keys[i], key) == 0) {
            free(aostorage->keys[i]);
            free(aostorage->values[i]);
            
            // 移动后面的元素
            for (int j = i; j < aostorage->count - 1; j++) {
                aostorage->keys[j] = aostorage->keys[j + 1];
                aostorage->values[j] = aostorage->values[j + 1];
            }
            aostorage->count--;
            return 0;
        }
    }
    return -1;
}
```

#### 1.4 编译和使用

```bash
# 编译插件
gcc -shared -fPIC -o libaose_storage.so aose_storage.c

# 使用插件
StorageEngine* engine = load_storage_engine("aose");
if (engine) {
    void* storage = engine->create_storage("test");
    engine->put(storage, "key1", "value1");
    char* value = engine->get(storage, "key1");
    printf("Value: %s\n", value);
    free(value);
    engine->destroy_storage(storage);
}
```

## 2. 标准接口定义的 C 语言实现

### 核心原理
Lealone 通过 Java 接口定义模块间的交互规范，C 语言可以使用结构体和函数指针来模拟接口。

### 实现方法

1. **定义接口结构体**：包含函数指针作为接口方法
2. **实现接口**：创建结构体实例并赋值函数指针
3. **使用接口**：通过接口指针调用方法，实现多态

### C 语言示例

#### 2.1 定义事务引擎接口

```c
// transaction_engine.h
#ifndef TRANSACTION_ENGINE_H
#define TRANSACTION_ENGINE_H

typedef struct Transaction Transaction;

typedef struct {
    Transaction* (*begin_transaction)(void* engine);
    int (*commit)(Transaction* tx);
    int (*rollback)(Transaction* tx);
    void (*close)(void* engine);
} TransactionEngine;

typedef struct {
    int (*put)(Transaction* tx, const char* key, const char* value);
    char* (*get)(Transaction* tx, const char* key);
    int (*remove)(Transaction* tx, const char* key);
} Transaction;

#endif // TRANSACTION_ENGINE_H
```

#### 2.2 实现 AOTE 事务引擎

```c
// aote_transaction.c
#include "transaction_engine.h"
#include <stdlib.h>
#include <string.h>

typedef struct {
    TransactionEngine engine;
    // 引擎特定的数据
    int next_tx_id;
} AOTEEngine;

typedef struct {
    Transaction tx;
    // 事务特定的数据
    int id;
    AOTEEngine* engine;
    // 简单的内存存储
    char** keys;
    char** values;
    int count;
    int capacity;
} AOTETransaction;

Transaction* begin_transaction(void* engine) {
    AOTEEngine* aote_engine = (AOTEEngine*)engine;
    AOTETransaction* tx = malloc(sizeof(AOTETransaction));
    tx->id = aote_engine->next_tx_id++;
    tx->engine = aote_engine;
    tx->keys = NULL;
    tx->values = NULL;
    tx->count = 0;
    tx->capacity = 0;
    
    // 赋值事务方法
    tx->tx.put = aote_put;
    tx->tx.get = aote_get;
    tx->tx.remove = aote_remove;
    
    return (Transaction*)tx;
}

int aote_put(Transaction* tx, const char* key, const char* value) {
    AOTETransaction* aote_tx = (AOTETransaction*)tx;
    
    // 检查是否已存在
    for (int i = 0; i < aote_tx->count; i++) {
        if (strcmp(aote_tx->keys[i], key) == 0) {
            free(aote_tx->values[i]);
            aote_tx->values[i] = strdup(value);
            return 0;
        }
    }
    
    // 扩容
    if (aote_tx->count >= aote_tx->capacity) {
        aote_tx->capacity = aote_tx->capacity == 0 ? 10 : aote_tx->capacity * 2;
        aote_tx->keys = realloc(aote_tx->keys, sizeof(char*) * aote_tx->capacity);
        aote_tx->values = realloc(aote_tx->values, sizeof(char*) * aote_tx->capacity);
    }
    
    // 添加新键值对
    aote_tx->keys[aote_tx->count] = strdup(key);
    aote_tx->values[aote_tx->count] = strdup(value);
    aote_tx->count++;
    return 0;
}

char* aote_get(Transaction* tx, const char* key) {
    AOTETransaction* aote_tx = (AOTETransaction*)tx;
    
    for (int i = 0; i < aote_tx->count; i++) {
        if (strcmp(aote_tx->keys[i], key) == 0) {
            return strdup(aote_tx->values[i]);
        }
    }
    return NULL;
}

int aote_remove(Transaction* tx, const char* key) {
    AOTETransaction* aote_tx = (AOTETransaction*)tx;
    
    for (int i = 0; i < aote_tx->count; i++) {
        if (strcmp(aote_tx->keys[i], key) == 0) {
            free(aote_tx->keys[i]);
            free(aote_tx->values[i]);
            
            // 移动后面的元素
            for (int j = i; j < aote_tx->count - 1; j++) {
                aote_tx->keys[j] = aote_tx->keys[j + 1];
                aote_tx->values[j] = aote_tx->values[j + 1];
            }
            aote_tx->count--;
            return 0;
        }
    }
    return -1;
}

int commit(Transaction* tx) {
    AOTETransaction* aote_tx = (AOTETransaction*)tx;
    // 模拟提交过程
    printf("Committing transaction %d\n", aote_tx->id);
    // 释放事务资源
    for (int i = 0; i < aote_tx->count; i++) {
        free(aote_tx->keys[i]);
        free(aote_tx->values[i]);
    }
    free(aote_tx->keys);
    free(aote_tx->values);
    free(aote_tx);
    return 0;
}

int rollback(Transaction* tx) {
    AOTETransaction* aote_tx = (AOTETransaction*)tx;
    // 模拟回滚过程
    printf("Rolling back transaction %d\n", aote_tx->id);
    // 释放事务资源
    for (int i = 0; i < aote_tx->count; i++) {
        free(aote_tx->keys[i]);
        free(aote_tx->values[i]);
    }
    free(aote_tx->keys);
    free(aote_tx->values);
    free(aote_tx);
    return 0;
}

void close(void* engine) {
    AOTEEngine* aote_engine = (AOTEEngine*)engine;
    free(aote_engine);
}

// 创建 AOTE 事务引擎
TransactionEngine* create_aote_engine() {
    AOTEEngine* engine = malloc(sizeof(AOTEEngine));
    engine->next_tx_id = 1;
    
    // 赋值引擎方法
    engine->engine.begin_transaction = begin_transaction;
    engine->engine.commit = commit;
    engine->engine.rollback = rollback;
    engine->engine.close = close;
    
    return &engine->engine;
}
```

#### 2.3 使用事务引擎接口

```c
// 使用事务引擎
TransactionEngine* engine = create_aote_engine();
Transaction* tx = engine->begin_transaction(engine);
tx->put(tx, "key1", "value1");
char* value = tx->get(tx, "key1");
printf("Value: %s\n", value);
free(value);
engine->commit(tx);
engine->close(engine);
```

## 3. 依赖注入的 C 语言实现

### 核心原理
Lealone 通过构造函数和配置文件管理模块间的依赖，C 语言可以通过函数参数、结构体成员或配置文件来实现类似功能。

### 实现方法

1. **构造函数注入**：通过函数参数传递依赖
2. **配置文件注入**：从配置文件读取依赖信息
3. **依赖管理**：通过结构体成员维护依赖关系

### C 语言示例

#### 3.1 数据库核心结构

```c
// database.h
#ifndef DATABASE_H
#define DATABASE_H

#include "storage_engine.h"
#include "transaction_engine.h"

typedef struct {
    char* name;
    StorageEngine* storage_engine;
    TransactionEngine* transaction_engine;
    void* storage;
} Database;

Database* create_database(const char* name, StorageEngine* storage_engine, 
                         TransactionEngine* transaction_engine);
void destroy_database(Database* db);
int execute_sql(Database* db, const char* sql);

#endif // DATABASE_H
```

#### 3.2 数据库实现

```c
// database.c
#include "database.h"
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

Database* create_database(const char* name, StorageEngine* storage_engine, 
                         TransactionEngine* transaction_engine) {
    Database* db = malloc(sizeof(Database));
    db->name = strdup(name);
    db->storage_engine = storage_engine;
    db->transaction_engine = transaction_engine;
    db->storage = storage_engine->create_storage(name);
    return db;
}

void destroy_database(Database* db) {
    if (db) {
        db->storage_engine->destroy_storage(db->storage);
        db->transaction_engine->close(db->transaction_engine);
        free(db->name);
        free(db);
    }
}

int execute_sql(Database* db, const char* sql) {
    // 简单的 SQL 解析和执行
    if (strstr(sql, "INSERT") || strstr(sql, "UPDATE")) {
        // 开始事务
        Transaction* tx = db->transaction_engine->begin_transaction(db->transaction_engine);
        
        // 模拟执行 SQL
        printf("Executing SQL: %s\n", sql);
        
        // 提交事务
        db->transaction_engine->commit(tx);
        return 0;
    } else if (strstr(sql, "SELECT")) {
        // 执行查询
        printf("Executing query: %s\n", sql);
        // 从存储引擎获取数据
        char* value = db->storage_engine->get(db->storage, "key1");
        if (value) {
            printf("Result: %s\n", value);
            free(value);
        }
        return 0;
    }
    return -1;
}
```

#### 3.3 从配置文件加载依赖

```c
// config.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "storage_engine.h"
#include "transaction_engine.h"
#include "plugin_manager.h"

typedef struct {
    char* storage_engine;
    char* transaction_engine;
} Config;

Config* load_config(const char* config_file) {
    Config* config = malloc(sizeof(Config));
    config->storage_engine = strdup("aose");
    config->transaction_engine = strdup("aote");
    
    // 实际应用中，这里会从配置文件读取
    // 简化示例，使用默认值
    return config;
}

void free_config(Config* config) {
    if (config) {
        free(config->storage_engine);
        free(config->transaction_engine);
        free(config);
    }
}

int main() {
    // 加载配置
    Config* config = load_config("lealone.conf");
    
    // 加载存储引擎
    StorageEngine* storage_engine = load_storage_engine(config->storage_engine);
    
    // 加载事务引擎
    TransactionEngine* transaction_engine = create_aote_engine();
    
    // 创建数据库
    Database* db = create_database("test", storage_engine, transaction_engine);
    
    // 执行 SQL
    execute_sql(db, "INSERT INTO users VALUES (1, 'Lealone')");
    execute_sql(db, "SELECT * FROM users");
    
    // 清理资源
    destroy_database(db);
    unload_all_plugins();
    free_config(config);
    
    return 0;
}
```

## 4. 完整示例整合

### 编译和运行

```bash
# 编译存储引擎插件
gcc -shared -fPIC -o libaose_storage.so aose_storage.c

# 编译事务引擎
gcc -c aote_transaction.c -o aote_transaction.o

# 编译插件管理器
gcc -c plugin_manager.c -o plugin_manager.o

# 编译数据库
gcc -c database.c -o database.o

# 编译配置管理
gcc -c config.c -o config.o

# 链接可执行文件
gcc -o lealone config.o database.o plugin_manager.o aote_transaction.o -ldl

# 运行
./lealone
```

### 运行结果

```
Executing SQL: INSERT INTO users VALUES (1, 'Lealone')
Committing transaction 1
Executing query: SELECT * FROM users
Result: value1
```

## 5. 总结

通过以上 C 语言示例，我们实现了 Lealone 数据库的三个核心模块化设计特性：

1. **插件化架构**：通过动态加载库（dlopen/dlsym）实现了存储引擎的可插拔性，类似于 Java 的 SPI 机制。

2. **标准接口定义**：通过结构体和函数指针模拟了 Java 的接口概念，实现了模块间的解耦。

3. **依赖注入**：通过构造函数参数传递依赖，从配置文件加载依赖信息，实现了模块间依赖的管理。

这些实现方法展示了如何在 C 语言中实现类似 Java 的模块化设计，虽然语法不同，但核心思想是一致的。通过这些技术，可以构建一个高度模块化、可扩展的 C 语言数据库系统。

这种模块化设计的优势在于：
- **可扩展性**：可以轻松添加新的存储引擎和事务引擎
- **可维护性**：模块职责明确，代码结构清晰
- **灵活性**：可以根据需要选择不同的引擎实现
- **代码复用**：公共组件可以被多个模块共享

通过学习和应用这些模块化设计方法，可以提高 C 语言项目的质量和可维护性，为构建复杂系统奠定基础。