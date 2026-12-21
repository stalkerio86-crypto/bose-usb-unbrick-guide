# [教程 / 已解决] 修复 Bose Sport Earbuds（动感耳塞）红白灯交替闪烁（USB 强制重刷官方 2.0.7 固件）

> **⚠️ 重要提示 — 请先阅读：**
> **必须在更换完所有电池（两只耳塞的 Varta CP1254 电池 + 充电盒电池）之后再执行此操作！**
> 如果电池已老化或电压过低，刷机过程会失败甚至导致永久变砖。请确保两只耳塞的新电池电压在 ~3.7–3.8V 以上，且充电盒电池正常。

如果你的 **Bose Sport Earbuds**（`USB PID 0x402D`，代号 `revel`）在更换新电池后依然**红白灯交替闪烁**，且访问 `btu.bose.com` 只会跳转到 `/device/na-ota-page`（提示已是最新 2.0.7 版本，无法通过 USB 重刷），你可以用下面的方法强制重刷官方签名版 `2.0.7` 固件，解除红白灯锁定。

---

## 准备工作
- **已更换新电池（两只耳塞 CP1254 + 充电盒电池）**，并清理干净充电触点。
- Windows 电脑 + **支持数据传输的 USB 线**（不能用纯充电线）。
- 已从 `https://btu.bose.com` 安装 **Bose Updater**。
- **Fiddler Classic**（免费）：`https://www.telerik.com/fiddler/fiddler-classic`

---

## 第一步：创建 `index.xml` 文件

将以下内容保存为 `index.xml`（例如 `C:\bose_revel\index.xml`）：

```xml
<INDEX REVISION="01.00.00">
    <DEVICE ID="0x402D" PRODUCTNAME="Earbuds 500" USE_CLOUD="0">
        <HARDWARE REVISION="01.00.00">
            <RELEASE HTTPHOST="downloads.bose.com" LANGUAGES="en-us,es-mx,de,it,fr,zh-cn,nl,ja,pt-br,ru,pl" REVISION="2.0.8-fb87694" URLPATH="/ced/bose_music_china/revel/">
                <IMAGE CRC="0x3A15D305" FILENAME="revel_2x1_rom_spin_encrypted_prod_2.0.7-fb87694.bin" LENGTH="6144812" NOFORCE="0" REVISION="2.0.8-fb87694" SUBID="0"/>
            </RELEASE>
        </HARDWARE>
    </DEVICE>
</INDEX>
```

---

## 第二步：配置 Fiddler Classic

1. 打开 **Fiddler Classic** → **Tools → Options → HTTPS**：
   - 勾选 **`Capture HTTPS CONNECTs`** 和 **`Decrypt HTTPS traffic`**。
   - 同意安装 Fiddler 的本地根证书。
2. 切换到右侧的 **AutoResponder** 选项卡：
   - 勾选 **`Enable rules`** 和 **`Unmatched requests passthrough`**。
   - 点击 **`Add Rule`**：
     - 上方输入框（不要加 `EXACT:`）：`/ced/revel/index.xml`
     - 下方输入框：选择 **`Find a file...`** → 选中你保存的 `index.xml`。
   - 点击 **`Save`**。

---

## 第三步：通过 USB 强制刷机

1. **彻底退出 Bose Updater**（在任务栏托盘右键 → 退出），然后重新启动。
2. 将两只耳塞放稳在充电盒中（合上盖子），用 USB 数据线连接电脑。
3. 浏览器打开 **`https://btu.bose.com`**。
   - 页面会跳转到 `btu.bose.com/device/echo1-device-page`，并显示绿色的 **`Update Now` (Version 2.0.8)** 按钮。
4. 点击 **`Update Now`**，**全程约 30–35 分钟，切勿断开 USB 线**（约 27 分钟传输 + 约 5 分钟 DFU 与重启）。可在 `%TEMP%\BoseUpdater.log` 中查看实时进度。

---

## 第四步：最后提示 "Update failed" 反而说明成功了！

DFU 和重启全部完成后，网页会弹出 **"Update failed"**。
打开 `%TEMP%\BoseUpdater.log` 会看到：
`Expecting version to be 2.0.8, read 2.0.7`

这是**完全正常的**，因为我们为了强刷官方 `2.0.7` 固件，在 `index.xml` 中把版本号伪装成了 `2.0.8`。此时红白灯故障锁已彻底清除，耳机恢复正常！

---

## 第五步：清理证书
关闭 Fiddler Classic，并删除临时根证书：**Tools → Options → HTTPS → Actions → Reset All Certificates**。
