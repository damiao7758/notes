---
title: 天书奇谈手游（3D版本）内置GM开启方法+GM命令
date: 2022-12-15
tags: [游戏GM, 手游, 逆向]
category: 游戏 GM
description: "3D 版本客户端的改法与 GM 命令，主体思路和 2D 版一致，主要卡在入口判断那一步。"
---

# 天书奇谈手游（3D版本）内置GM开启方法+GM命令

<picture><source srcset="../assets/2022-12-tianshuqitan-gm/50386f1778e454e0c97d59bfe4255b357d8c47f1.webp" type="image/webp"><img src="../assets/2022-12-tianshuqitan-gm/50386f1778e454e0c97d59bfe4255b357d8c47f1.jpg" alt="内置GM控制台" loading="lazy" decoding="async"></picture>

之前发布了那个版本的天书奇谈GM命令专栏，最近这个3D版本的好多人玩，发现有内置GM，开启后如图所示（网页后台的也可以用，内置的还是方便些）。

> （注：仅供学习交流，如有侵权，请联系我删除[本次用到的文件均来自互联网，所有相关文件已于24h内删除]）

---

依旧是没有看到类似的内置GM命令的文章，简单挖了下。

本次修改基于我认为你已经搭建完毕整个环境（你搭建一遍就知道我说的是什么），或者你文件齐全的话，在虚拟机一键端里改也可以。

## 一、客户端修改

1. 首先客户端，反编译 apk 后，用附带的加解密工具将 `assets` 文件夹下 `gameres.zip` 文件解密，解密完解压缩，找到 `launch/init.lua`，右键打开。

   看第 27 行，有一个 `G_IS_WIN32`：

   ```lua
   G_IS_WIN32  = G_Device_Platform == G_Target_PlatForm.WIN32
   ```

   在它下面一行再定义一个 `G_IS_ANDROID`，如下：

   ```lua
   G_IS_ANDROID  = G_Device_Platform == G_Target_PlatForm.ANDROID
   ```

   然后看第 104 行：

   ```lua
   GM_COMMAND_MODE = G_IS_WIN32 and Core.IConfig.instance:GetIntDef("version", "gmMode", "0", "config.ini") or 0
   ```

   改成：

   ```lua
   GM_COMMAND_MODE = G_IS_ANDROID and Core.IConfig.instance:GetIntDef("version", "gmMode", "0", "config.ini") or 0
   ```

   修改完保存。

2. 将上面修改好的 `init.lua`（这个文件不用再加密了）放到 `assets/launch` 下。

3. 打开 `assets/config.ini`，在最后一行加 `gmMode=1`，如下：

   ```ini
   [version]
   appVer=1.1.7.1
   resVer=1.3.2.0
   gmMode=1
   ```

4. 回编译 + 签名。

安装完后再次进游戏，左下角聊天窗口右边就会有一个小齿轮图标，点开就是内置GM面板。

<picture><source srcset="../assets/2022-12-tianshuqitan-gm/03762cb8dbc0bf253dc0f70070a1cb89b86aa4cb.webp" type="image/webp"><img src="../assets/2022-12-tianshuqitan-gm/03762cb8dbc0bf253dc0f70070a1cb89b86aa4cb.png" alt="小齿轮入口" loading="lazy" decoding="async"></picture>

**GM内置面板**

注：下面那两个没有找是什么意思，"回" 点多了游戏容易出问题，重新登录即可。

---

## 二、服务端修改

5. 然后是服务端修改，这个就简单了，找到服务端 `/data/gameserver/game_s1/scripts/init/global.lua`，编辑，找一行加入：

   ```lua
   g_clientSwitch = true
   ```

   例如我加在了第 9 行，如下：

   ```lua
   g_allGM = true
   g_clientSwitch = true
   g_taskHuoYanNpc = nil --火眼金睛任务npc
   ```

   保存修改。

6. 重启游戏服务，登录游戏，使用内置GM快乐吧，附几张图。

   （获得物品那个，你要先点一下，获得物品那个命令，不要执行，再去找任务装备里面点一下装备，最后加数量，如 `@give me item 3021 1`）得是带数量才能成功获得。

<picture><source srcset="../assets/2022-12-tianshuqitan-gm/83e359fc83eae2e312b7c60c4ffc6a80a50a01b4.webp" type="image/webp"><img src="../assets/2022-12-tianshuqitan-gm/83e359fc83eae2e312b7c60c4ffc6a80a50a01b4.jpg" alt="获得灵石" loading="lazy" decoding="async"></picture>

<picture><source srcset="../assets/2022-12-tianshuqitan-gm/5c996af69224657684d806d11333890f06e3deff.webp" type="image/webp"><img src="../assets/2022-12-tianshuqitan-gm/5c996af69224657684d806d11333890f06e3deff.jpg" alt="获得金子" loading="lazy" decoding="async"></picture>

<picture><source srcset="../assets/2022-12-tianshuqitan-gm/482092ff880a152b18d504cbc8896f7b9670f838.webp" type="image/webp"><img src="../assets/2022-12-tianshuqitan-gm/482092ff880a152b18d504cbc8896f7b9670f838.jpg" alt="获得装备" loading="lazy" decoding="async"></picture>
