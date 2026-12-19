# SpringIce 图床

SpringIce 的图片仓库：图片文件与清单，独立域名直接访问。

## 结构

```
springice-images/
├─ index.html       图床首页（读 manifest 展示）
├─ manifest.json    图片清单（唯一数据源）
├─ media/           图片文件（内容哈希命名）
│  └─ YYYY/MM/<hash16>.<ext>
├─ CNAME            自定义域名
└─ LICENSE
```

## 使用

- 图片链接：`https://<你的图床域名>/media/YYYY/MM/<hash16>.<ext>`
- 清单：`https://<你的图床域名>/manifest.json`
- 上传走 SpringIce console 图床页：哈希命名、秒传、EXIF 清理、引用检查、回收站
- 链接规则可切换：自有域名 / GitHub / jsDelivr，存储与访问分离

## 说明

- 图片不可变命名，长缓存，访客拿 HIT
- 独立域名与博客域名并行建连接，图片不排队等页面资源
- manifest 损坏时禁止以空清单覆盖

MIT License，作者 SpringIce。
