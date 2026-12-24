# pukeygoddess-pet Tap · 非官方交互补丁

基于 [NagasakiS0y0/pukeygoddess-pet @ 6cf2ec2](https://github.com/NagasakiS0y0/pukeygoddess-pet/tree/6cf2ec2)。只提供代码差异，不是游戏官方版本，也不含游戏图像、角色语音或编译产物。

- 左键按住压缩，松手回弹。快速点按也完整显示；开始拖动或丢失捕获时取消按压。
- 普通单击播放本地音效。口渴点击走原有喝酒逻辑，不添加喝酒音效。
- 设置 → 系统与更新：单击按压回弹、单击音效独立开关。完全鼠标穿透开启时不会接收点击。
- Tap 使用单独的托盘名、实例锁、设置目录和开机启动项，禁用覆盖式原版更新。建议测试前先退出原版。

## 应用补丁

在 Windows 上准备 Git 和 .NET 10 SDK。自行取得有权使用的上游源码和所需资源。在对应上游版本的源码根目录放入 `tap.patch`，执行：

```powershell
git apply --check tap.patch
git apply tap.patch
dotnet publish src/FxePet -c Release -r win-x64 --self-contained false -p:PublishSingleFile=true -o out
```

该命令生成的程序需要 Windows x64 的 .NET 10 Desktop Runtime。输出文件为 `out/pukeygoddess-pet-tap.exe`。不要使用上游原版的可执行文件来测试本补丁。

## 换声音

将自有或获许可的短音效转为 PCM WAV，命名为 `click.wav`，放在 EXE 同目录并重启。若希望内嵌默认音效，在编译前将 `click.wav` 放在 `src/FxePet`。外部文件优先；两者都没有时静音。

音效参考：[MeteorNOX/DeepSeek-Balance-Whale-Widget](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/tree/eba73e9bab96179bab2fa500319a7642218eb21d) 的小黄鸭预设，按下与松开音效重叠 40 ms。本仓库不分发第三方音频。

## 许可

上游源代码遵循 MIT，保留原作者声明，详见 LICENSE。游戏角色及相关美术不适用该授权。发布或再分发任何素材、截图、语音或带素材的构建前，请另行核实许可。
