# ad-set-hosts-shadowrocket

将 [rentianyu/Ad-set-hosts](https://github.com/rentianyu/Ad-set-hosts) 转为 Shadowrocket 可用的 `DOMAIN-SET` 域名列表（每行一个域名）。源规则仅供学习与自用，版权归原作者及各上游列表。

## 本地去广告（不走代理）

若只要拦截广告、其余流量直连，在「配置」右上角加号粘贴下面的地址，下载后点「使用配置」。若提示是否导入服务器，选「否」。全局路由选「配置」，然后打开连接。首页仍需选一个节点才能开启开关，但流量不会进入该节点。

```
https://raw.githubusercontent.com/yuanzitan/ad-set-hosts-shadowrocket/main/adblock-direct.conf
```

GitHub raw 不稳定时可用镜像：

```
https://p.xbta.cc/https://raw.githubusercontent.com/yuanzitan/ad-set-hosts-shadowrocket/main/adblock-direct.conf
```

要用代理时，回到原来的配置，再点一次「使用配置」。

可用 `https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js` 测试：拦截生效时页面会打不开，并在「数据」→「最近请求」里显示 `REJECT`。

## 推荐：订阅模块（只填一个 URL）

首页右上角加号里的 `Subscribe` 是节点订阅，不要把本仓库的地址填到那里。

去广告请用模块：打开 Shadowrocket →「配置」→「模块」→ 右上角加号，粘贴下面的地址，下载并启用，再重新应用当前配置并打开连接。首页的「全局路由」需设为「配置」。

```
https://raw.githubusercontent.com/yuanzitan/ad-set-hosts-shadowrocket/main/ad-set-hosts.module
```

GitHub raw 不稳定时可用镜像：

```
https://p.xbta.cc/https://raw.githubusercontent.com/yuanzitan/ad-set-hosts-shadowrocket/main/ad-set-hosts.module
```

## 也可以在规则里用 DOMAIN-SET

在当前配置的 `[Rule]` 段靠前（放在 `GEOIP`、`FINAL` 之前）加入：

```
DOMAIN-SET,https://raw.githubusercontent.com/yuanzitan/ad-set-hosts-shadowrocket/main/ad-set-hosts-domainset.txt,REJECT
```

或在配置的「ⓘ」→「规则」→加号中，类型选 `DOMAIN-SET`（不是 `Subscribe`），策略选 `REJECT`，粘贴上面的地址。

镜像：

```
DOMAIN-SET,https://p.xbta.cc/https://raw.githubusercontent.com/yuanzitan/ad-set-hosts-shadowrocket/main/ad-set-hosts-domainset.txt,REJECT
```

若有网站被误伤，把放行规则写在这条 `DOMAIN-SET` 上面：

```
DOMAIN-SUFFIX,被误伤的域名,DIRECT
```

列表约 20.6 万条，编译或运行若明显变卡，可先关掉这条再换更小的名单。Shadowrocket 需保持连接开启。本模块只做域名拦截，不必开启 HTTPS 解密。
