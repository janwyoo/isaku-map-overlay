# Isaku Map Overlay

《遗作 Remake》旧校舍地图悬浮助手。包含五层中文地图、房间道具清单和每层关键流程提示。

## 使用

1. 解压 `release/IsakuMapOverlay-Windows.zip`。
2. 启动游戏，再运行 `遗作地图悬浮助手.exe`。
3. 按 `Alt+M` 显示或收起地图；顶部按钮或 `Ctrl+Alt+1` 到 `5` 选择楼层。
4. `Ctrl+Alt+←/→` 切换楼层。

若窗口没有覆盖游戏画面，请将游戏设为窗口化或无边框模式。运行包需要 .NET 9 Windows Desktop Runtime。

## 从源码构建

需要 .NET 9 SDK 和 Windows Desktop targeting pack。

```powershell
dotnet publish src/IsakuMapOverlay.csproj -c Release -o publish
```

地图 PNG 位于 `maps/`，由项目作为嵌入资源编入程序。仓库只包含助手代码、翻译地图和运行包，不包含游戏程序、原始游戏档案或存档。

## 版权说明

游戏名称和原作内容属于各自权利人。地图为根据用户提供的游戏手册地图整理的中文辅助素材。
