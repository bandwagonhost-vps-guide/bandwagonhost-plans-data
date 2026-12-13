# 搬瓦工套餐和库存数据：在售套餐的配置、价格、库存一张表

搬瓦工（BandwagonHost）现在在售 **51** 个档位，缺货 13 个，已下架 3 个。这个仓库把每个套餐的配置、四种付款周期的价格和库存状态整理成 CSV 和 JSON，每周核对一次，可以直接筛选、排序，或者接进自己的脚本。

## 在售套餐速览

按最看重的一点选，三款里挑一款：

> [!TIP]
> **拿不准就选线路优先的 40G CN2 GIA-E：CN2 GIA 线路，晚高峰也稳，多个机房能免费换。** 价格优先选 40G KVM PROMO（年付 $99.99）；延迟优先选 40G 香港 CN2 GIA（离大陆最近）。

<!-- 推荐套餐三张卡：由 businesses/bwg/github/cards.py 生成，改内容改 cards.json -->
<table>
<thead>
<tr><th width="400" align="center">价格优先</th><th width="400" align="center">⭐ 线路优先 · 推荐</th><th width="400" align="center">延迟优先</th></tr>
</thead>
<tbody>
<tr><td align="center">40G KVM PROMO</td><td align="center"><b>40G CN2 GIA-E</b></td><td align="center">40G 香港 CN2 GIA</td></tr>
<tr><td align="center">$52.99&nbsp;/&nbsp;半年</td><td align="center"><b>$89.99&nbsp;/&nbsp;季</b></td><td align="center">$89.99&nbsp;/&nbsp;月</td></tr>
<tr><td align="center">2 GB 内存 · 40 GB 硬盘</td><td align="center"><b>2 GB 内存 · 40 GB 硬盘</b></td><td align="center">2 GB 内存 · 40 GB 硬盘</td></tr>
<tr><td align="center">普通线路 · 2 TB/月</td><td align="center"><b>CN2 GIA 线路 · 2000 GB/月</b></td><td align="center">CN2 GIA 线路 · 500 GB/月</td></tr>
<tr><td align="center">年付 $99.99，月均 8.3 美元</td><td align="center"><b>晚高峰也稳，可免费换机房</b></td><td align="center">香港机房，离大陆最近</td></tr>
<tr><td align="center"><a href="https://www.bwg-cn88.com/24.html?f=gh-vps">查看购买页</a></td><td align="center"><b><a href="https://www.bwg-cn88.com/9.html?f=gh-vps">👉 查看购买页</a></b></td><td align="center"><a href="https://www.bwg-cn88.com/19.html?f=gh-vps">查看购买页</a></td></tr>
</tbody>
</table>

价格和库存以购买页为准。三款都不合适，看[全部在售方案](https://www.bwg-cn88.com/all.html?f=gh-vps)。

## 仓库里有什么

<table>
<thead>
<tr><th width="165" align="left">文件</th><th width="848" align="left">内容</th></tr>
</thead>
<tbody>
<tr><td align="left"><a href="plans.csv"><code>plans.csv</code></a></td><td align="left">67 个套餐，一行一个：配置、四种付款周期的价格、库存状态</td></tr>
<tr><td align="left"><a href="plans.json"><code>plans.json</code></a></td><td align="left">同一份数据的 JSON 格式，方便程序读取</td></tr>
<tr><td align="left"><a href="latency.csv"><code>latency.csv</code></a></td><td align="left">10 个机房的公开测试地址，和云服务器实测的延迟、丢包</td></tr>
</tbody>
</table>

## 怎么用

下载后用任何表格软件都能打开 `plans.csv`。在命令行里可以直接筛：

```bash
git clone https://github.com/bandwagonhost-vps-guide/bandwagonhost-plans-data.git
cd bandwagonhost-plans-data

# 所有在售的 40G 档，按年付价格从低到高
awk -F, '$5=="在售" && $2 ~ /^40G/ {print $14, $2, $9}' OFS='  ' plans.csv | sort -t'$' -k2 -n
```

```text
$99.99  40G KVM PROMO  2 TB
$299.99  40G CN2 GIA-E  2000 GB
$299.99  40G 迪拜  1000 GB
$399.99  40G ECOMMERCE SLA  2000 GB
$499.99  40G 大阪 CN2 GIA  500 GB
$499.99  40G 新加坡 CN2 GIA  500 GB
$899.99  40G 东京 CN2 GIA  500 GB
$899.99  40G 香港 CN2 GIA  500 GB
```

```bash
# 能按月付的套餐里最便宜的 5 个
awk -F, '$5=="在售" && $11!="" {print $11, $2}' OFS='  ' plans.csv | sort -t'$' -k2 -n | head -5
```

```text
$19.99  80G KVM PROMO
$32.99  40G 迪拜
$39.99  160G KVM PROMO
$49.99  40G 大阪 CN2 GIA
$49.99  40G 新加坡 CN2 GIA
```

```bash
# 在售、缺货、已下架各有多少
tail -n +2 plans.csv | cut -d, -f5 | sort | uniq -c
```

```text
     51 在售
      3 已下架
     13 缺货
```

想测自己的网络到各机房的延迟，用 `latency.csv` 里的测试地址：

```bash
ping -c 20 测试地址
```

## 字段说明

`plans.csv` 的列：

<table>
<thead>
<tr><th width="173" align="left">列</th><th width="656" align="left">含义</th><th width="198" align="left">例子</th></tr>
</thead>
<tbody>
<tr><td align="left"><code>pid</code></td><td align="left">套餐编号，购买页网址里的那个数字</td><td align="left">88</td></tr>
<tr><td align="left"><code>name</code></td><td align="left">套餐名</td><td align="left">40G CN2 GIA-E</td></tr>
<tr><td align="left"><code>series</code></td><td align="left">所属系列</td><td align="left">CN2 GIA-E</td></tr>
<tr><td align="left"><code>location</code></td><td align="left">机房</td><td align="left">洛杉矶 DC6、DC9 等</td></tr>
<tr><td align="left"><code>status</code></td><td align="left">库存状态：在售、缺货、已下架</td><td align="left">在售</td></tr>
<tr><td align="left"><code>ram</code> / <code>disk</code> / <code>cpu</code></td><td align="left">内存、硬盘、处理器核心数</td><td align="left">2 GB</td></tr>
<tr><td align="left"><code>transfer_per_month</code></td><td align="left">每月流量</td><td align="left">2000 GB</td></tr>
<tr><td align="left"><code>link_speed</code></td><td align="left">端口速度</td><td align="left">2.5 Gigabit</td></tr>
<tr><td align="left"><code>price_monthly</code> 等四列</td><td align="left">月付、季付、半年付、年付的价格（美元）；空着表示这个周期不能选</td><td align="left">$89.99</td></tr>
<tr><td align="left"><code>english_name</code></td><td align="left">购买页上显示的英文名</td><td align="left">40G KVM - PROMO VPS</td></tr>
</tbody>
</table>

缺货和已下架的套餐，购买页不再显示配置和价格，这几列是空的。

`latency.csv` 的列：机房代号、位置、测试地址、平均延迟（毫秒）、丢包率、ping 的次数。

## 数据从哪来，多久更新

- **套餐数据**：来自搬瓦工购物车页面公开显示的套餐名、配置、价格和库存状态。每周核对一次，有变化才更新。当前是 2026 年的数据。
- **延迟数据**：2026 年在云服务器上对每个机房的公开测试地址各 ping 6 次，有丢包的加测 20 次。
- 发现哪一行和购买页对不上，欢迎提 issue。

## 许可

数据和说明按 [MIT](LICENSE) 许可发布，可以自由使用。
