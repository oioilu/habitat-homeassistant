# 安装、凭证获取与多网关配置

[← 返回首页](../README.md)

---

## 一、安装方式

### 方式一：通过应用商店 / HACS 安装（强烈推荐）

无需命令行，支持后续一键升级。

> Home Assistant **2026.11 起，HACS 已并入 HA 内置的「应用商店」（Marketplace）**（设置 → 应用商店）；2026.10 及更早版本继续用 HACS。

#### Home Assistant 2026.11 及以上（内置应用商店）

1. 打开 **设置 → 应用商店**（Settings → Marketplace）。
2. 点右上角 **从链接添加（Add from link）**，填 `https://github.com/oioilu/habitat-homeassistant`，点 **添加**。
   - 第一次会要求先连接 GitHub（按提示输设备码登录，只读公开信息）。
   - 也可以直接点下方按钮跳转到添加页面：

   [![打开我的 Home Assistant 应用商店](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=oioilu&repository=habitat-homeassistant&category=integration)

3. 在列表里点开 **栖息地智能家庭** → 点 **安装（Install）**。
4. 装完会直接弹出添加集成向导；个别情况（YAML 配置等）系统会在「修复」里提示重启。

#### Home Assistant 2026.10 及更早（HACS）

1. 确保你的 Home Assistant 已安装 [HACS](https://hacs.xyz/)。
2. 点击下方按钮一键添加仓库，或在 HACS 中手动添加：

   [![添加自定义仓库到 HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=oioilu&repository=habitat-homeassistant&category=integration)

   **手动添加步骤**：
   - 打开 **HACS** → 点击右上角 **⋮** → **自定义仓库（Custom repositories）**
   - 仓库地址填：`https://github.com/oioilu/habitat-homeassistant`
   - 类别选：**集成（Integration）** → 点击 **添加**
3. 在 HACS 中搜索 **栖息地**（或 **Habitat**），进入后点击右下角 **下载**。
4. 下载完成后，**重启 Home Assistant**。

### 方式二：手动安装（适合未使用应用商店 / HACS 的进阶用户）

将仓库内的核心文件复制到 Home Assistant 配置目录下的 `custom_components/habitat/`（注意目录名**必须**为 `habitat`，不能是 `habitat-homeassistant`）：

```bash
mkdir -p config/custom_components/habitat
cp __init__.py api.py climate.py cloud.py config_flow.py const.py control.py \
   cover.py fan.py helpers.py humidifier.py light.py manifest.json metadata.py \
   number.py select.py sensor.py strings.json switch.py services.yaml \
   config/custom_components/habitat/
cp -r translations brand config/custom_components/habitat/
```

然后 **重启 Home Assistant**。

### 升级说明

- **HACS 用户**：进入 HACS → 栖息地 → **更新** → **重启 Home Assistant**。
- **手动安装用户**：覆盖 `custom_components/habitat/` 下全部文件后 **重启 Home Assistant**。

---

## 二、获取网关 API 凭证（UID、Key、密码）

添加集成时需要填入 4 项网关信息：

| 字段 | 说明 | 示例 |
|---|---|---|
| **网关主机 / IP** | 网关的局域网 IP 或路由器主机名（建议在路由器里为网关做 DHCP 静态 IP 保留） | `192.168.1.100` |
| **网关 UID** | 网关序列号 | `2G01_00000001` |
| **API Key** | 网关本地接口的固定应用密钥 | 见下方获取方法 |
| **网关密码** | 32 位十六进制密码 | 见下方获取方法 |

### 获取方法

1. 在电脑浏览器里访问你的栖息地主网关地址：`http://<网关IP>/`（网关 IP 可在路由器后台设备列表中查找，通常名为 `2G01_*` 或厂商为 Feibit/飞比）。
2. 按 **F12** 打开浏览器开发者工具，切换到 **Network（网络）** 标签页，刷新页面或查看请求载荷即可看到 `uid`、`key`、`pwd`。
3. 如果会使用命令行，也可以在局域网内直接向网关查询 `gatewayId` 和 `gatewayPwd`（`key` 可从网关首页源码的 `fetch("/gateway/getMatterInformation", ...)` 中找到）：

```bash
curl -s -X POST http://<网关IP>/gateway/getgatewayproperties \
  -H 'Content-Type: application/json' \
  -d '{"accessID":"FBee.key","key":"<网关页面中的key>","ver":"1.0","uid":"","pwd":""}'
```

> ⚠️ **局域网安全提示**：网关本地 80 端口的 `/gateway/getgatewayproperties` 无需鉴权即可返回密码。**切勿将栖息地网关映射到公网**，建议将其放在独立的 IoT 网段或受信任的家庭内网中。

---

## 三、多网关（主网关 + 子网关）配置

如果家里有不止一台栖息地 Zigbee 网关（例如大户型配了 1 台主网关 + 1 台子网关）：

1. 首次添加集成时，先填写**主网关**的连接信息。
2. 添加完成后，进入 **设置 → 设备与服务 → 栖息地智能家庭 → 配置**。
3. 在下方「子网关」区域填入子网关的主机/IP、端口（默认 80）、UID、Key 和密码并保存。

集成会自动从主网关获取全屋设备列表，并在每次控制时按设备当前所属网关（`childGatewayId`）路由到正确的网关；设备在主/子网关间迁移后无需重载集成。

---

## 四、轮询间隔建议

网关本地 API 没有主动推送能力，通过物理面板或栖息地 App 引起的状态变化需要靠定时轮询同步：

- **推荐保持默认 15 秒**：兼顾响应及时与网关稳定性。
- **不要设为 5 秒（尤其家里设备超过 30 台时）**：嵌入式网关单次返回设备列表约 85 KB+，轮询过于频繁会导致网关 HTTP 和 Zigbee 协调器变慢。详见 [GATEWAY.md §10](../GATEWAY.md)。
