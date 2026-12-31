# 更新日志 / Changelog

### v0.5.8 (2026-12-30)

**清理 HA 弃用 API + 支持「网关不报 state* 的开关面板」**

- **弃用 API 清理**（未来 HA 版本会删除，启动时刷 warning）：
  - `sensor.py`：`CONCENTRATION_MICROGRAMS_PER_CUBIC_METER` / `CONCENTRATION_PARTS_PER_MILLION` → `UnitOfDensity.MICROGRAMS_PER_CUBIC_METER` / `UnitOfRatio.PARTS_PER_MILLION`
  - `climate.py`：`_attr_temperature_unit` → `_attr_native_temperature_unit`
- **新增云端通道开关实体**：部分开关面板（如露台单键开关 ZSW5BGJ）网关只上报 `devName`、没有 `state*` 属性，旧版直接跳过不建实体。现在若云端元数据里有它接的普通灯通道（如 `state1 = 壁灯`），仍会建一个 switch 实体：状态读云端协调器，控制走本地网关（写 `stateN`），失败回退云端普通灯接口。

### v0.5.7 (2026-12-30)

**修复多配置项共用云端账号时云端传感器唯一 ID 冲突报错**

- **场景**：同一账号下多个配置项（例如主网关 entry + 独立网关 entry）都启用云端登录时，两边都会给云端专属设备（四合一水处理器 / 地暖防冻状态）创建同一批 `habitat_cloud_*` 唯一 ID，后注册的 entry 触发 `Platform habitat does not generate unique IDs. ... already exists - ignoring ...` 报错（实体被忽略，数值仍由先注册的 entry 正常提供）。
- **修复**：`sensor.py` 创建云端传感器前先查实体注册表——唯一 ID 已被**其它配置项**持有则跳过，由第一个注册的 entry 持有该批实体；同一 entry 内不受影响。
