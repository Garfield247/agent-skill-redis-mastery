# Key 命名规范与强制 TTL 生命周期 (Key Standards & TTL)

## 1. 环境感知 Key 命名空间 (Environment-Aware Key Namespace)

为了支持多套环境（local/dev/test/stage/prod）共用 Redis 实例时的安全隔离，Key 统一采用分层分段冒号命名法：

```text
{project}:[{env}:]{module}:{object}:{identifier}
```

### 生产标杆范例
- 普通业务缓存：`myproject:prod:order:detail:100821`
- 鉴权凭证缓存：`myproject:prod:user:token:890123`
- 多租户聚合数据：`myproject:prod:account:load:{company_id}:{account_id}`
- 长连接路由映射：`myproject:prod:route:user:{company_id}:{user_id}`

### 约束准则
1. **控制长度**：尽量保持在 40~60 字节内，禁止包含空格、换行或不可见字符；
2. **统一配置注入**：在配置中声明 `KeyPrefix: "{project}:{env}:"`，通过统一的构建函数 `BuildKey(...)` 透明组装，严禁在业务中随意散落 `if env == "dev"`。

---

## 2. 🚨 强制 TTL 生命周期铁律 (No Infinite Cold Keys)

- **冷数据严禁无期常驻**：除系统级只读字典与静态配置外，**所有写入 Redis 的业务数据必须设置显式过期时间（TTL）**；
- 严禁写入永久不带 TTL 的登录态、验证码或中间临时状态，防止内存持续耗尽触发 OOM Eviction 逐出故障。
