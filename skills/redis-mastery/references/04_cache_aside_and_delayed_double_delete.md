# 双写一致性与延迟双删标准 (Cache Consistency)

## 1. 工业级主流模式：Cache Aside Pattern (旁路缓存)

- **读流程**：先查缓存；命中直接返回；未命中查数据库，回写缓存后返回；
- **写流程**：**先更新数据库，再删除缓存 (Delete Cache)**。
  - **为什么删缓存而不是改缓存？**
    1. 避免为了可能不被读取的数据执行复杂的缓存计算；
    2. 规避并发写入时“事务 A 后写 DB 但先写缓存，事务 B 先写 DB 但后写缓存”的逆序脏写。

---

## 2. 强一致场景：延迟双删标准规范 (Delayed Double Deletion)

在存在从库读写分离与主从同步延迟的环境下：

```python
import time

def delayed_double_delete(key: str, update_db_func, delay_ms: int = 500) -> None:
    # 1. 先删缓存 (淘汰旧值)
    redis_client.delete(key)
    # 2. 更新数据库主库
    update_db_func()
    # 3. 休眠等待从库同步与并发读完成
    time.sleep(delay_ms / 1000.0)
    # 4. 再次删除缓存 (清除休眠期间可能产生的回写脏缓存)
    redis_client.delete(key)
```
