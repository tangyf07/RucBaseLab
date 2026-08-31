# RucBase 关系数据库内核实验

哈尔滨工业大学数据库系统课程实验。基于中国人民大学 [RUCBase](https://github.com/ruc-deke/rucbase-lab) 教学框架，完成关系库内核 **Lab0–Lab6** 的实现、联调与测试，课程测试全部通过。

本仓库是学习实现，不是生产数据库。代码仅供参考。

上游框架参考了 CMU 15-445 [BusTub](https://github.com/cmu-db/bustub) 与 Stanford CS346 [Redbase](https://web.stanford.edu/class/cs346/2015/redbase.html)。

## 我做了什么

| 模块 | 目录 | 内容 |
| --- | --- | --- |
| 存储 | `src/storage` `src/replacer` `src/record` | 页面管理、缓冲池、LRU 替换、记录管理 |
| 索引 | `src/index` | B+ 树查找 / 插入 / 删除，节点分裂与合并 |
| 查询 | `src/parser` `src/analyze` `src/optimizer` `src/execution` | SQL 解析、分析、计划与执行联调 |
| 事务与并发 | `src/transaction` | 事务、锁与并发控制 |
| 恢复 | `src/recovery` | 故障恢复相关接口联调 |
| 入口 | `src/rmdb.cpp` | 服务端主程序 |

测试覆盖存储、索引、查询、事务、并发与回归，见 `src/test/`。

## 环境

- Ubuntu 18.04+（64 位）
- GCC 7.1+（C++17）
- CMake 3.16+
- flex、bison、readline
- GoogleTest（git submodule）

```bash
sudo apt update
sudo apt install -y build-essential cmake flex bison libreadline-dev git
```

## 编译

```bash
git clone --recurse-submodules https://github.com/tangyf07/Tangyf-rubcase-lab.git
cd Tangyf-rubcase-lab
mkdir build && cd build
cmake ..
make -j
```

如果 clone 时没带 submodule：

```bash
git submodule update --init --recursive
```

可执行文件在 `build/bin/`，主程序为 `rmdb`。

## 测试

在 `build` 目录下按目标编译并运行，例如：

```bash
make lru_replacer_test
./bin/lru_replacer_test

make buffer_pool_manager_test
./bin/buffer_pool_manager_test

make b_plus_tree_insert_test
./bin/b_plus_tree_insert_test
```

常用测试目标：

- 存储：`disk_manager_test` `lru_replacer_test` `buffer_pool_manager_test` `record_manager_test`
- 索引：`b_plus_tree_insert_test` `b_plus_tree_delete_test` `b_plus_tree_concurrent_test`
- 查询 / 事务 / 并发：`query_test` `transaction_test` `concurrency_test` `regress_test`

## 文档

课程实验说明在 `docs/`：

- [存储管理](docs/Rucbase-Lab1[存储管理实验文档].md)
- [索引管理](docs/Rucbase-Lab2[索引管理实验文档].md)
- [查询执行](docs/Rucbase-Lab3[查询执行实验文档].md)
- [并发控制](docs/Rucbase-Lab4[并发控制实验文档].md)
- [环境配置](docs/Rucbase环境配置文档.md)

## 说明

- 仓库名 `Tangyf-rubcase-lab` 是历史拼写（应为 RucBase）。GitHub 上 Settings → Rename 可改成 `Tangyf-rucbase-lab`，旧链接会自动跳转。
- 框架版权与实验设计属于 RUCBase 教学团队；本仓库只包含个人实验实现。
