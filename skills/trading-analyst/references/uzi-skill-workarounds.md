# UZI-Skill 已知问题 & 变通方案

## 问题1：基金持仓面板卡死（856页数据）

**现象**：`python run.py <代码> --depth lite` 在以下位置卡住：
```
0%|          | 0/856 [00:00<?, ?it/s]
```

**原因**：akshare 的基金持仓 fetcher 不加限制地翻页所有基金持有记录，小盘股也可能有856页。

**解决方法**：
```bash
# 使用 lite 模式（跳过基金持仓维度）
python run.py <代码> --depth lite --no-browser
```
Lite 模式只采集核心7维，30-60秒出结果。

**注意**：即使 time out，UZI-Skill 实际可能已经完成（退出码0），只是输出没传回来。

## 问题2：Clash/V2Ray 代理干扰国内金融API

**现象**：
```
ProxyError: Unable to connect to proxy
Connection aborted. RemoteDisconnected
```

**原因**：Clash/V2Ray 配置在 `HTTP_PROXY=http://127.0.0.1:10808`，但 `.cn` 域名没加入 `NO_PROXY`，导致国内金融API被路由到境外节点后被阻断。

**解决方法**：
```bash
# 在 .bashrc 或 shell 中设置
export NO_PROXY="$NO_PROXY,.cn,eastmoney.com,10jqka.com.cn,xueqiu.com,sina.com.cn,dfcfw.com,dfcfs.com"
```

**变通方案**：用 web_search 代替直连 API，web_search 走云端，不受本地代理影响。

## 问题3：PE数据不一致

**现象**：不同来源给出不同 PE（如 静态PE 268 vs TTM PE 345）

**原因**：静态PE用上一年度净利润，TTM用最近4个季度。不同源更新时间不同。

**解决方法**：标注是静态还是TTM；优先用TTM（更反映当前情况）；至少引用2个来源交叉验证。

## 问题4：股价不是实时

**现象**：Investing.com 数据可能延迟15-20分钟；雪球/Moomoo 相对实时。

**解决方法**：
- 雪球、Moomoo 数据更新更及时
- 标注数据时间："截至 06/11 15:00"
- 不标时间的股价数据 = 不可信
