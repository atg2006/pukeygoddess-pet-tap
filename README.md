# pukeygoddess-pet Tap · 非官方交互补丁

基于 [NagasakiS0y0/pukeygoddess-pet @ 6cf2ec2](https://github.com/NagasakiS0y0/pukeygoddess-pet/tree/6cf2ec2)，非官方增强版。源码区仅提供代码差异。[私有 Releases](https://github.com/atg2006/pukeygoddess-pet-tap/releases/latest) 提供 Windows x64 EXE，运行 v1.8.1 需要 .NET 9 Desktop Runtime。先退出旧 Tap 再启动新版。构建含第三方素材，请勿公开转发。

- 左键按住压缩，松手回弹。快速点按也完整显示；开始拖动或丢失捕获时取消按压。
- 普通单击默认播放 Darling，可在设置中切换为噗叽。共饮仍走原有逻辑；喝酒动画中也能轻点发声，不重复记酒。
- 设置 → 系统与更新：单击按压回弹、单击音效独立开关。完全鼠标穿透开启时不会接收点击。
- Tap 使用单独的托盘名、实例锁、设置目录和开机启动项，禁用覆盖式原版更新。建议测试前先退出原版。
- v1.6.2：托盘图标注册失败每 2 秒重试，运行中每 30 秒检查。也可右键桌宠 → 恢复托盘图标。
- 设置 → 系统与更新 → 检查更新：分别对比 Tap 与原版最新正式 Release。仅点击检查时，通过默认安装位置的 Git for Windows 读取本机已有的 GitHub 登录凭据，用于访问 GitHub API 的私有库发布信息，不保存令牌。网络或登录失败时也可直接打开相应发布页。原版的比较基准为 v1.6.1。

## v1.8.1 · 法姆突变与 16 只上限

- 设置 → 外观与爬行 → 法姆冲锋：数量上限可调至 16 只（含主宠），保留旧设置。
- “分裂时随机突变”默认开启。新生法姆独立抽取：普通 75%、异色 10%、巨大 10%、异色巨大 5%。异色每 3.2 秒循环变色，巨大体型为普通的 1.8 倍。关闭仅影响后续出生的法姆。
- 受击恢复、同步跳舞和接替主宠时都保留天生特征。共饮和群舞分别缓存，减少反复加载。

## 法姆冲锋

设置 → 外观与爬行 → 法姆冲锋。每 6 秒爬行时间有 50% 概率长大，约 4 秒后分裂。数量上限默认 3，可设为 1～16；设为 1 关闭分裂。点击攻击会让目标缩小掉头，多只时受击者钻地，最后一只会恢复。

- 多只可以一起跟随音乐跳舞。移动喊声错开且允许重叠，点击某只只打断它的移动声。移动喊声、攻击、受击喊 ski 分别可关。
- 改进单击、拖动和攻击后恢复，减少重复扫描和窗口层级变动。
- 找不到托盘图标时，再启动一次同版程序，已运行的实例会尝试恢复托盘并打开设置，左下角可以退出。也可右键桌宠 → 恢复托盘图标。
- 法姆图像改编自用户提供的 GIF，语音素材来自[指定视频](https://b23.tv/YH50Lgj)。仅供个人使用。

## v1.7.0 · 音乐跟拍

- 设置 → 互动与音乐：打开音乐律动，可分别设置跳舞跟随 BPM、想喝酒时跟拍收缩，以及跟拍偏移。正值提前，负值延后。
- 想喝酒时按原有 8 帧顺序播放，平滑调速到一拍一轮。每轮结束才微调速度；停歌或关闭跟拍后恢复每秒一轮。右键桌宠 → 让她现在想喝酒，可直接体验。
- 保留原版舞蹈和随机换舞，不追加形变。检测到符合筛选条件的音频即可跳舞，无须先锁定节拍。音频来源筛选用于控制何时分析，分析对象仍是系统混音。

## 应用补丁

在 Windows 上准备 Git 和 .NET 10 SDK。自行取得有权使用的上游源码和所需资源。v1.8.1 的代码补丁不含素材。编译前请在 `src/FxePet/` 准备有权使用的 `famu.wav`、`ski.wav`（PCM WAV）和 `Assets/famu_0.png` 到 `Assets/famu_2.png` 三张对齐的透明图。若仅运行，请直接下载 Release 中的 EXE 或 ZIP。

在对应上游版本的源码根目录放入 `tap.patch`，执行：

```powershell
git apply --check tap.patch
git apply tap.patch
dotnet publish src/FxePet -c Release -r win-x64 --self-contained false -p:PublishSingleFile=true -o out
```

该命令生成的程序需要 Windows x64 的 .NET 10 Desktop Runtime。输出文件为 `out/pukeygoddess-pet-tap.exe`。不要使用上游原版的可执行文件来测试本补丁。

## 换声音

将自有或获许可的短音效转为 PCM WAV，命名为 `darling.wav`（Darling）或 `click.wav`（噗叽），放在 EXE 同目录并重启。若希望内嵌默认音效，在编译前将对应的 WAV 文件放在 `src/FxePet`。外部文件优先。补丁不含音频。

私有构建的 Darling 语音节选自[用户指定的视频](https://www.bilibili.com/video/BV1FkmSzyEmC)，噗叽音效来自 [MeteorNOX/DeepSeek-Balance-Whale-Widget](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/tree/eba73e9bab96179bab2fa500319a7642218eb21d) 的小黄鸭预设，按下与松开音效重叠 40 ms。原许可见发布包中的 LICENSE-Whale.txt。

## 许可

上游源代码遵循 MIT，保留原作者声明，详见 LICENSE。游戏角色及相关美术不适用该授权。发布或再分发任何素材、截图、语音或带素材的构建前，请另行核实许可。
