# 民族管弦乐舞台 v10 · 手机加速版

布局与 v10 完全相同（颤音琴在马林巴正后方；D7 大提琴椅在左弦乐前排），只重做了手机加载与渲染，**解决二维码打开很慢/一直转的问题**。

**新的 3D 预览（可直接发微信扫码）：**
<https://lwl-xjtu.github.io/minyue-stage-v10-fast-preview/>

二维码：[share/qr-public.png](share/qr-public.png)

## 这版针对手机做了什么

1. **不再把模型base64塞进 HTML**
   - 原 v10 单文件 HTML 解码后 7.85MB，模型、Three.js、布局、代码全部内嵌，手机解析负担大。
   - 新版 HTML 只有 **约 0.80MB**，3D 模型改为单独下载；页面先出现，随后边下载边显示进度。
2. **模型用 Draco 压缩 + 适度减面**
   - 模型文件从 5.29MB 降至 **约 0.94MB**；使用 Draco 解码器在手机上解压。
   - 几何按约 50%减面（音箱/桁架等装饰件更多），轮廓和座位位置保持；更适合手机 GPU。
3. **加载进度可见**
   - 加载层会显示“正在下载 3D 模型 0.35 / 0.91 MB…”以及进度条，下载完显示“正在解码模型”，不再只是无名转圈。
   - Draco 解码器与模型并行预加载，减少等待。
4. **默认不自动旋转**
   - 打开后是稳定的全舞台全景，不会自己一直转；需要旋转时再点底部“自动旋转”。
   - 手机像素比上限降为 1.5（桌面仍 2），并在无操作/无动画时停止逐帧重绘，降低发热和耗电。
5. **DRACO 兼容**
   - 同时部署 wasm 与 JS 解码器；现代手机浏览器优先用 wasm，旧环境回退 JS。

## 当前布局（与 v10 相同）

- 古筝 O5/O6 与马林巴/颤音琴互换区域：古筝 +90°侧向，椅子在左区 `(-6.65,-1.29)`、`(-6.65,+0.16)`。
- 马林巴在 `(-8.60,-0.40)`；颤音琴移到马林巴正后方 `(-8.60,+0.40)`，谱架/麦架随行。
- D7 大提琴椅在左弦乐前排 `(-3.35,-0.70)`，+90°侧向；空预备椅 EX-01 在同列内排 `(-3.35,+0.15)`。
- 左右弦乐各10张椅子；打击乐只保留定音鼓、小军鼓两把椅子；两侧弦乐麦克风在两把椅子中间；无钢琴；页面无“柳琴并入中阮”等说明文字。
- 数量：67位演奏员、60把椅子、音乐谱架58+1、麦架36。

## 文件

- 公网链接：<https://lwl-xjtu.github.io/minyue-stage-v10-fast-preview/>
- 二维码：[share/qr-public.png](share/qr-public.png)
- 页面模板/构建：[web3d/build_page.py](web3d/build_page.py)、[web3d/viewer.js](web3d/viewer.js)、[web3d/viewer_template.html](web3d/viewer_template.html)
- 轻量模型导出脚本：[web3d/export_scene.py](web3d/export_scene.py)
- 3D 模型：[web3d/stage.glb](web3d/stage.glb)
- Draco 解码器：[web3d/draco/](web3d/draco/)

## 部署文件

仓库页面根目录需要：`index.html`、`stage.glb`、`draco/`（三个解码文件）、`qr-public.png`、`robots.txt`、`.nojekyll`。

## 备注

- 上一版 v10 单文件 3D 页仍保留在 [minyue-stage-v10-preview](https://lwl-xjtu.github.io/minyue-stage-v10-preview/)。
- 如果之前的标注图是发给我的那张理财文字截图，请重新发一版；布局改动我还没动手，等看到正确的圈/框标注后再改。
