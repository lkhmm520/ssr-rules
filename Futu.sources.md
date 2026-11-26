# 富途牛牛 / moomoo 分流维护记录

核对日期：2026-11-26。适用香港版富途牛牛和国际版 moomoo。

## 本次变化

`Futu.list` 从 21 条域名规则扩展为 35 条域名后缀、12 条精确主机和 242 条精确 IPv4 规则，共 289 条。保留原有域名；没有修改其他业务策略。

原版没有 IP 规则。社区的客户端记录显示，富途会直接连接 IP 接入点，单靠 `futunn.com`、`moomoo.com` 等域名后缀不能匹配这类连接。补充的 IP 均按 `/32,no-resolve` 匹配，不根据相邻 IP、ASN 或云服务归属扩大网段。IP 会调度、轮换，当前清单不构成覆盖所有版本和地区的保证。

`CustomRules.ini` 已将本清单放在通用直连、广告、国内 IP 和 FINAL 之前。“🐂 富途牛牛”仍默认跟随“🚀 节点选择”，也可在客户端单独选择线路。

## 来源与取用范围

以下链接固定到实际核对的提交，日期是对应文件的数据提交日期，而非仓库自动更新时间。

| 来源 | 日期 | 本次取用 |
| --- | --- | --- |
| [v2fly/data/futu](https://github.com/v2fly/domain-list-community/blob/5e1035c6f2458efa45ac825a798960ed0c310110/data/futu) | 2026-06-13 | 保留原有 21 个域名后缀 |
| [proxyBug/Moomoo.list](https://github.com/proxyBug/tigertrade-moomoo-rules/blob/d0538b3f6825e13b7f4c328a1e4f3e616efd5d5f/Moomoo.list) | 2026-08-20（UTC+8） | `moomoo.ca`、`moomoobull.com`、`fututrustee.com` |
| [forecho/futu.conf](https://github.com/forecho/broker-rules/blob/88f05d3e0141fbadc47663ccdd7a1efe67c0d83a/Source/broker/futu.conf)及[核验记录](https://github.com/forecho/broker-rules/blob/88f05d3e0141fbadc47663ccdd7a1efe67c0d83a/Source/broker/futu-notes.md) | 2026-09-22 | 地区及企业服务域名、`collect.us.moomoocrypto.com`、IM 双栈入口及精确 IP `175.97.184.235` |
| [Gufiye/Futu.list](https://github.com/Gufiye/Rule/blob/27ff59474792965187647aeb7901b68cf1aeba9f/rules/Futu.list) | 2026-11-23 | 全部 227 个精确 IPv4 地址及富途 SDK 专用主机；不采用宽泛关键词 |
| [StricklandF/Futubull.list](https://github.com/StricklandF/Filter/blob/2a253fb15a660778a0014b271c9796220fb7e2d1/Futubull.list) | 2026-07-22 | 46 个精确 IPv4 地址、富途专用 IM 与 COS 资源主机；合并后去重 |
| [czy13724/futunn.list](https://github.com/czy13724/Surge/blob/5ac613d52308f07edf4132f1c68f90d54f7c1df9/Rules/futunn.list) | 2026-07-14 | 市场判定规则中的 8 个精确 IPv4 地址；不采用通用云域名 |
| [JasonRD/futu.conf](https://github.com/JasonRD/rules/blob/a15df69ef16e67f004b1defa32b25f9ce4674635/ai/futu.conf)及[社区提案 #1687](https://github.com/blackmatrix7/ios_rule_script/issues/1687) | 2026-06-12；提案后续有更新 | 富途段的精确 IPv4、两个应用专用 AppsFlyer 主机；不采用跨券商条目和扩段推断 |
| [masnmarc PR #1](https://github.com/masnmarc/broker-rules/pull/1) | 2026-06-12 创建，2026-09-10 更新 | 补充精确 IP `60.29.232.85`；其余精确 IP 已被上述来源覆盖；不采用推断扩大的 `/23`、`/24` |

IP 是社区维护者针对富途 / moomoo 的连接记录，并非富途官方发布的地址清单，也未在本次用户的 iPhone 上抓包复核。部分 IM 入口是共享服务，其他应用访问同一主机或 IP 时也会命中本策略。

## 筛选记录

- 不复制其他券商（长桥、老虎、嘉信等）条目，也不因父域已覆盖而重复添加 `api.futunn.com`、`cdn.futustatic.com` 等子域规则。
- 不采用 `DOMAIN-KEYWORD,futu` / `moomoo`，不采用整个 `qcloud.com`、`myqcloud.com`、`cloud.tencent.com`、AppsFlyer 或共享云 ASN / 大网段。
- `futuapi.com` 当前是第三方 FUTU-OpenD-rs 项目网站，没有本次 iOS 客户端证据；`qtlcdn.com` 未找到富途专属主机证据，均未添加。
- 本次 DNS 与页面检查发现 `futu0.com`–`futu4.com`、`futu6.com`、`futu7.com`、`futu9.com`、`futuin.com`、`futuinc.com` 指向停放基础设施，未照抄历史备份域名表。`futu.com`、`futu8.com` 暂缺足够的当前服务关联证据，也未新增。
- 某些地区或历史服务的根域没有 A 记录，不等于其子域不存在；保留在明确富途专项源中列出的地区服务后缀。

## 小火箭更新与复测

1. 更新使用本仓库 `CustomRules.ini` 的完整配置订阅；本规则集仍使用原来的 `Futu.list` 地址。
2. 确认“🐂 富途牛牛”最终使用的节点与此前全局模式正常时一致，再切回配置 / 规则模式。
3. 完全退出富途 / moomoo 后重新打开，建立新连接。检查小火箭连接记录，确认域名和直接 IP 请求均命中“🐂 富途牛牛”。
4. 若仍有差异，比较规则模式与全局模式的同一启动流程，记录仍走 DIRECT 的目标主机 / IP、端口及时间，再据实际连接补充；仅凭地区提示不能确定剩余漏项。

本次已校验规则格式、去重、精确 IP 范围、源清单覆盖及规则优先级，未实测用户 iPhone 上的登录、交易或地区识别结果。
