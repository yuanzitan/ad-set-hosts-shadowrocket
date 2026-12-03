# ad-set-hosts-shadowrocket

将 [rentianyu/Ad-set-hosts](https://github.com/rentianyu/Ad-set-hosts) 转为 Shadowrocket 可用的 `DOMAIN-SET` 域名列表（每行一个域名）。源规则仅供学习与自用，版权归原作者及各上游列表。

## 在 Shadowrocket 中使用

在当前配置的 `[Rule]` 段靠前（放在 `GEOIP`、`FINAL` 之前）加入：

```
DOMAIN-SET,https://raw.githubusercontent.com/yuanzitan/ad-set-hosts-shadowrocket/main/ad-set-hosts-domainset.txt,REJECT
```

也可在配置的「ⓘ」→「规则」→加号中，类型选 `DOMAIN-SET`，策略选 `REJECT`，粘贴上面的地址。

GitHub raw 访问不稳定时，可改用镜像，例如：

```
DOMAIN-SET,https://p.xbta.cc/https://raw.githubusercontent.com/yuanzitan/ad-set-hosts-shadowrocket/main/ad-set-hosts-domainset.txt,REJECT
```

若有网站被误伤，把放行规则写在这条 `DOMAIN-SET` 上面：

```
DOMAIN-SUFFIX,被误伤的域名,DIRECT
```

列表约 20.6 万条，编译或运行若明显变卡，可先关掉这条再换更小的名单。Shadowrocket 需保持连接开启。
