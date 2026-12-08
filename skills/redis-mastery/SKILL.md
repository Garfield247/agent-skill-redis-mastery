---
name: redis-mastery
description: >-
  Redis 7.0 生产级高并发缓存架构、分布式锁与数据安全规范技能。
  当任务涉及 Redis 缓存设计、Key/TTL 治理、穿透/击穿/雪崩防护、双写一致性或 Lua 分布式锁实现时自动激活。
  涵盖规范 Key 命名与强制 TTL 约束、BigKey/HotKey 治理红线与高危禁用命令清单 (禁 KEYS/FLUSHALL)、
  缓存三大灾难终结方案 (穿透/击穿/雪崩)、双写一致性标准 (Cache Aside / 延迟双删) 及原子 Lua 分布式锁铁律。
---

# Redis 生产级高并发缓存与数据安全规范 (Redis Mastery Skill)

本技能定义了基于 **Redis 7.0 / 6.x** 进行高并发缓存架构设计、分布式锁实现、BigKey 治理与数据安全时的核心门禁与渐进式手册索引。

---

## 1. 核心铁律与绝对红线 (Core Redlines)

1. 🚨 **环境感知 Key 命名与强制 TTL 约束**：
   - 统一采用 `{project}:[{env}:]{module}:{object}:{id}` 分层命名；
   - 除系统级不可变字典外，**所有写入业务数据强制设置显式 TTL**，严禁无限期冷数据常驻。
2. 🚨 **BigKey 治理阈值与高危命令禁令**：
   - String 超过 10KB、集合超过 5000 条强制拆分；
   - **生产环境坚决禁用 `KEYS *`、`FLUSHALL`、大 Hash `HGETALL`**；删除大集合必须使用 `UNLINK` 异步释放。
3. 🚨 **缓存三大灾难防患门禁**：
   - 穿透：缓存空对象（短 TTL）或布隆过滤器；
   - 击穿：热点 Key 互斥锁重建或逻辑过期；
   - 雪崩：**所有缓存 TTL 强制累加随机扰动因子**打散时间点。
4. 🚨 **Cache Aside 双写与分布式锁原子释放**：
   - 坚持 Cache Aside 模式：**先改 DB，再删缓存**；
   - 分布式锁加锁必须 `SET key uuid NX PX`，**释放锁必须通过 Lua 脚本原子校验 UUID**，严禁裸 `DEL` 误删他人锁。

---

## 2. 标准开发工作流 (Standard Workflow)

1. **命名组装**：通过统一前缀方法生成带有环境标签与业务模块的规范 Key；
2. **容量规划**：核对 Value 大小与集合容量，确保单 Key < 10KB 且 < 5000 元素；
3. **读写实现**：按 Cache Aside 模式组织读写流程，TTL 增加随机抖动；
4. **互斥锁闭环**：加锁带唯一 UUID，释放锁走标准 Lua 原子脚本；
5. **排障监控**：通过 `SLOWLOG GET` 与 `MEMORY USAGE` 持续审计高耗时与大键。

---

## 3. 渐进式专业参考手册 (Progressive Disclosure References)

根据具体涉及的业务场景，**按需查阅 `references/` 目录下的专门规约**，严禁将全量子文档一次性无脑全部展开：

| 场景模块 | 参考子文档 | 核心涵盖规范 |
| :--- | :--- | :--- |
| **Key 命名与生命周期** | [01_key_namespace_and_ttl.md](references/01_key_namespace_and_ttl.md) | • 环境感知分层命名规范与配置化注入<br>• 强制 TTL 约束与冷数据防 OOM 铁律 |
| **BigKey 治理与禁令** | [02_bigkey_governance_and_blacklisted_commands.md](references/02_bigkey_governance_and_blacklisted_commands.md) | • BigKey 判决阈值 (10KB/5000条) 与 Hash 分片<br>• `KEYS *` / `HGETALL` 替代方案与 `UNLINK` |
| **缓存三灾终结方案** | [03_cache_disasters_solutions.md](references/03_cache_disasters_solutions.md) | • 缓存穿透空对象与布隆过滤器<br>• 热点 Key 击穿互斥锁与逻辑过期<br>• 缓存雪崩随机扰动因子公式 |
| **双写一致性与双删** | [04_cache_aside_and_delayed_double_delete.md](references/04_cache_aside_and_delayed_double_delete.md) | • Cache Aside 先更 DB 后删缓存原则<br>• 读写分离主从延迟双删流程图与代码 |
| **分布式锁与 Lua 脚本** | [05_distributed_lock_and_lua.md](references/05_distributed_lock_and_lua.md) | • 分布式锁安全五大铁律<br>• UUID 校验与防误删原子 Lua 脚本 |
