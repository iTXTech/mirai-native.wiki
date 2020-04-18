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

### 重要：如果你正在使用控制台版Mirai-console(Pure)则需要进行以下步骤

1. 完成上述安装过程并登录账号，你将会看到，此时控制台将会卡死

``` 
12:45:02 [INFO] [MiraiNative] [NP io.github.richardchien.coolqhttpapi 配置] 没有找到配置文件，写入默认配置
12:45:02 [INFO] [MiraiNative] [NP io.github.richardchien.coolqhttpapi 配置] 已加载的配置：
```
2. 关闭软件
3. 在cqhttp的配置文件内进行以下修改

```
"show_log_console": false    //不弹出独立控制台
"disable_coolq_log": false   //此设置项目可能需要手动添加
```

除以上修改外请按照你的需求自行修改其他配置项目

4. 开启软件并完成登录，你会在mirai-console的控制台看到类似以下的内容

```
 12:51:08 [INFO] [MiraiNative] [NP io.github.richardchien.coolqhttpapi 日志] 日志系统初始化完成
 12:51:08 [INFO] [MiraiNative] [NP io.github.richardchien.coolqhttpapi 日志] 请在 酷Q 主目录的 MiraiNative\io.github.richardchien.coolqhttpapi\log\ 中查看日志文件
 12:51:08 [INFO] [MiraiNative] [NP io.github.richardchien.coolqhttpapi HTTP] 开启 HTTP 服务器成功，开始监听 http://[::]:5700
```
5. 配置完成

