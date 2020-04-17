欢迎来到 `Mirai Native` 的 Wiki 页面。

```
Mirai Native Wiki, built by PeratX.
Copyright (C) 2020 iTX Technologies All Rights Reserved.
```

## Mirai Native 目录结构

```
└─MiraiNative
    │  config.json // Mirai Native 配置文件
    │  CQP.dll // Mirai Native Bridge
    │
    ├─data // 原生插件数据文件夹
    │  ├─io.github.richardchien.coolqhttpapi // CQHTTP数据文件夹
    │  └─net.peratx.tester // Mirai Native API Tester数据文件夹
    │
    ├─libraries // 原生插件依赖的dll文件，最先被 Mirai Native加载
    │      libiconv.dll // 被 CQHTTP 依赖
    │      sqlite3.dll // 被 CQHTTP 依赖
    │
    └─plugins // 插件文件夹
            http.dll // CQHTTP插件dll
            http.json // CQHTTP插件json
            test.dll // Tester dll
            test.json // Tester json
```

## 如何获取及安装CQHTTP

1. 加入Mirai官方群获取`http.dll`和`http.json`，或自行编译CQHTTP
1. 将 `libiconv.dll` 和 `sqlite3.dll` 放入 `libraries` 文件夹
1. 将 `http.dll`和`http.json` 放入 `plugins` 文件夹
1. 启动 `mirai-console`
