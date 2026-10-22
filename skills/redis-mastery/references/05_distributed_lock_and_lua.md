# 生产级分布式锁安全五大铁律与 Lua 脚本 (Distributed Locking)

## 1. 分布式锁安全五大铁律

1. **命名规范**：`{project}:[{env}:]lock:{biz}:{id}`（跨环境必须携带 `env`，杜绝测试环境锁死生产！）；
2. **独占加锁**：使用 `SET key uuid NX PX 30000` 原子完成，严禁分开执行 `SETNX` 与 `EXPIRE`；
3. **唯一持有者**：Value 必须为全局唯一的 RequestID 或 UUID；
4. **原子释放**：必须使用 Lua 脚本校验 Value 相等才允许 `DEL`，杜绝误删他人的锁；
5. **严禁裸 DEL**：绝对禁止直接执行 `DEL key`。

---

## 2. 释放锁标准原子 Lua 脚本

```lua
-- KEYS[1]: 锁 Key
-- ARGV[1]: 当前线程持有的唯一 UUID
if redis.call("get", KEYS[1]) == ARGV[1] then
    return redis.call("del", KEYS[1])
else
    return 0
end
```
