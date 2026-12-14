# 哈密頓蒙地卡羅採樣器 — HMC Sampler

單一自包含 `index.html`（零外部相依），實作哈密頓蒙地卡羅（HMC）：
Leapfrog 積分產生提議、Metropolis 準則接受／拒絕，四鏈並行並計算收斂診斷。

## 功能

- 三種教學目標分布（解析 log 密度與梯度）：相關高斯（ρ=0.9）、香蕉形（Rosenbrock 型）、
  Neal 漏斗（多尺度幾何）。
- 真實 Leapfrog 積分器（辛、可逆）：半步動量 → 整步位置 → 半步動量；
  接受機率 `min(1, exp(H₀ − H₁))`，H = −log π(q) + ½‖p‖²。
- 可調步長 ε、每提議步數 L、每鏈迭代數；暖身 25% 捨棄；分散初始值四鏈。
- 診斷：接受率、發散次數（|ΔH| > 1）、平均 |ΔH|、每維後驗平均／標準差、
  ESS（Geyer 初始正序列法）、R-hat（經典潛在尺度縮減因子）。
- 樣本散佈圖（含密度底紋示意）、Leapfrog 軌跡示範、trace plot。
- `window.__app` 暴露核心函數供測試：`TARGETS`、`leapfrog`、`hmcStep`、`runChains`、
  `essForDim`、`rhatForDim`、`diagnostics` 等。

## 免責聲明

非營利教育用途。目標分布為教學模型（示意），診斷為教學簡化版
（正式分析請用 split-R-hat 與 bulk/tail-ESS）。結果不構成統計推論結論或專業建議。
