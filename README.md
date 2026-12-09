# 赛博窗口 V2 · Gesture Portal V2

用双手在实时摄像头画面里框出一格漫画。双手各比一个 L，用拇指和食指的四个指尖控制窗口的位置、大小和倾斜角度。

[在线体验 V2](https://www.legoliu.me/lab/gesture-portal-v2/) · [对照 V1](https://www.legoliu.me/lab/gesture-portal/)

## V2 更新

- 黑白漫画和红色滤镜加入开窗动画、集中线和拟声字。黑白漫画还增加了暗部排线。
- 四指追踪会平滑轻微抖动。手指短暂丢失时，窗口会保留片刻。
- 预览使用约 9.8 秒的循环 GIF（5.56 MB）。启用系统的减少动态效果设置时，体验页会显示静态封面。

## 本地运行

在仓库根目录运行：

```sh
python3 -m http.server 8000
```

用浏览器打开 <http://localhost:8000/>，点击 **Enable camera** 并授权摄像头。首次加载手势识别需要联网获取 MediaPipe 和手部模型。
