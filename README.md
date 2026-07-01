# 🛡️ 对抗Anthropic（Claude）对中国的封锁专栏

> **文档最近更新时间：** 2026年7月1日

如果您是中国大陆/香港身份，且希望通过伪装的方式正常使用官方的 Claude App、CLI、IDE 或网页版服务，您可以参考以下教程。本教程由网友和我们反复实验且持续更新的经验总结得出，请务必与您的实际情况进行对齐。

---

## 📌 文字措辞解释

- 💡 **建议**：目前没有发现 Anthropic 因该问题而对账号封禁的显著迹象，因此采取措施了更稳，不采取措施影响也不大。
- ⚠️ **务必**：可能是导致 Anthropic 封号的主要原因，因此强烈建议采取对应措施。

---

## 💻 1. 设备设置 (macOS)

- 💡 **建议**：将设备时区改为 **美国洛杉矶/纽约**（如果有美国 ISP 住宅 IP 节点的话）。
- ⚠️ **务必**：不要设置中国或中国香港的时区。
- ⚠️ **务必**：使用过程中关闭设备的 **定位服务（GPS）**。
- ⚠️ **务必**：将 `系统设置` -> `通用` -> `语言与地区` 中的 **地区** 改为 **美国**。
- 💡 **建议**：如果条件允许，将设备首选语言更改为 **英文**。

## 🌐 2. 浏览器设置

如果您有时会使用网页服务或打算首次在浏览器中注册 Claude 账号（首次注册账号不建议开启无痕模式注册）：

### Chrome 浏览器
- ⚠️ **务必**：在 `设置` -> `隐私与安全` -> `网站设置` -> `位置信息` 中，将 **默认行为** 改为 **“不允许网站查看您的位置信息”**。

### Edge 浏览器
- ⚠️ **务必**：在 `设置` -> `隐私搜索和服务` -> `站点权限` -> `所有权限` -> `位置` 中，将 **访问前询问** 改为 **关闭**。
- 💡 **建议**：如果条件允许，在 `设置` -> `语言` 中，添加英文并移到顶部。

> **注：** 其他浏览器同理。不建议使用国产浏览器（例如 QQ浏览器、360浏览器等）。

## 🚀 3. 代理软件选择与配置

### 软件选择
- 💡 **建议**：强烈建议使用 App Store 中的 **Shadowrocket**。
- ⚠️ **务必**：不要使用可在应用内付款订阅的 VPN 软件。

### Shadowrocket 配置
⚠️ **务必** 在“全局路由”中选择“配置文件”，进入“配置”点击 `default.conf`，点击纯文本编辑，全部删除并替换为以下内容（配置后无需额外在其他地方配置 DNS，几乎不会泄漏真实 DNS）：

```ini
Shadowrocket: 2026-07-01 02:47:26

[General]
bypass-system = true
skip-proxy = 192.168.0.0/16, 10.0.0.0/8, 172.16.0.0/12, localhost, *.local, captive.apple.com
tun-excluded-routes = 10.0.0.0/8, 100.64.0.0/10, 127.0.0.0/8, 169.254.0.0/16, 172.16.0.0/12, 192.168.0.0/16
dns-server = fake-ip
fake-ip-filter = *.lan, *.local, *.localhost, captive.apple.com
ipv6 = false
prefer-ipv6 = false
dns-direct-system = false
private-ip-answer = true
dns-direct-fallback-proxy = true
udp-policy-not-supported-behaviour = REJECT

[Rule]
AND,((PROTOCOL,UDP),(DEST-PORT,443)),REJECT-NO-DROP
IP-CIDR,8.8.8.8/32,PROXY,no-resolve
IP-CIDR,8.8.4.4/32,PROXY,no-resolve
IP-CIDR,1.1.1.1/32,PROXY,no-resolve
IP-CIDR,1.0.0.1/32,PROXY,no-resolve
IP-CIDR,192.168.0.0/16,DIRECT,no-resolve
IP-CIDR,10.0.0.0/8,DIRECT,no-resolve
IP-CIDR,172.16.0.0/12,DIRECT,no-resolve
IP-CIDR,127.0.0.0/8,DIRECT,no-resolve
FINAL,PROXY

[Host]
localhost = 127.0.0.1
```

### 🎯 配置成功标准
1. **Google 搜索**：任意内容，底部位置显示的是节点位置。
2. **Edge 浏览器**：进入默认新建标签页后，天气显示的是节点位置的天气，而不是当前真实位置。
3. **DNS 泄漏测试**：进入任意一个 DNS 泄漏网站进行测试，结果都与节点同地区。

## 🌍 4. 节点选择
- ⚠️ **务必**：不要使用 IDC/CDN 属性的 IP 节点，尤其是在首次注册账号时。
- ⚠️ **务必**：让系统时区与 IP 位置一致。

> **✅ 综合检测**
> 做完上面的一切后，可访问 [IP透视 (iptoushi.com)](https://www.iptoushi.com/)。综合评分在 **S** 以上为伪装度较高的网络环境，可以放心使用 Claude，封号概率较低。

## 📱 5. 海外手机号验证
目前没有发现手机号问题对于 Claude 账号被封的显著影响。
- 💡 **建议**：使用接码平台 [hero-sms.com](https://hero-sms.com)。
- 💡 **建议**：如果您打算拥有一个永久属于自己的、可携号转网的、人在国内也可以激活的美国 eSIM 手机卡，建议选择 [pandamobile.com](https://pandamobile.com)（前提是需要准备一个外版支持 eSIM 的手机）。

## 💳 6. 支付与订阅
- 💡 **建议**：使用礼品卡给美区 App Store 充值，然后在 iPhone 上订阅。
- 💡 **建议**：使用 Plasma One 或 Bitget Wallet fiat24 卡（目前大陆身份已无法开户）直接订阅。
- ⚠️ **务必**：如果条件允许，使用非大陆/香港发行的 Master/Visa 实体卡进行订阅。账单地址务必与 IP 地址一致。

---

## 📌 补充注意事项
- 🚫 如果您的账号之前被封禁过，那么新账号 **⚠️ 务必不要** 使用原来的节点 IP。
- 🚫 **💡 建议**：不要一张银行卡多账户订阅。
- 🚫 电脑在关闭 Shadowrocket 之前，**⚠️ 务必** 关闭 Claude 相关所有应用，包括 CLI、IDE、网页版、App 等。