**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 하루의 실험실 : 뉴런의 드롭아웃

**AHNBOAT LAB · 조수 하루의 3차원 실험실 · EP.01** — 랩타운 2층 실험 방의 실험대 (12, 0, 12): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

실험조수 하루가 드롭아웃 실험을 직접 다시 돌리고, 숫자와 그림으로 설명합니다.

- 페이지: https://adminmrobo.github.io/Dropout-neural-network-tutorial/
- 연구실 홈: https://www.ahnboat.xyz/

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## 무엇을 하나

학습할 때 은닉 뉴런마다 동전을 던져 약 절반을 끄고(p = 0.5), 살아남은 뉴런에는 2를 곱합니다(역 드롭아웃). 학습이 끝나면 모두 켭니다.

같은 1-64-1 tanh 망을 잡음 섞인 sin(3x) 점 12개로 두 번 학습시켰습니다. 한 번은 그냥, 한 번은 드롭아웃으로 학습했고, 학습은 경사하강법 60,000 스텝, 학습률 0.002입니다.

| | 일반 망 | 드롭아웃 망 |
|---|---:|---:|
| 새 점 99개 오차 (최종) | 0.135 | 0.045 |
| 새 점 오차 (100스텝) | 0.026 | 0.055 |
| 학습 점 오차 (최종) | 0.000 | 0.069 |
| 상위 8개 뉴런의 출력 가중치 몫 | 47 % | 33 % |

드롭아웃 망의 새 점 오차가 3배 작습니다. 대신 학습 점은 덜 외웁니다.

## 페이지 구성 (10개 파트, 대사 35개)

1. 인트로 · 2. 매 스텝 동전 던지기 · 3. 일반 망의 과적합 · 4. 이웃에 기댈 수 없다 · 5. 작은 시험들 · 6. 학습 후: 평균 · 7. Hinton et al., 2012 · 8. 코드: 마스크와 ×2 · 9. 결과: 3배 작은 오차 · 10. 정리

장면은 모두 캔버스로 그립니다. 작은 망 곡선과 평균 곡선은 학습이 끝난 가중치로 페이지 안에서 직접 계산합니다.

## 폴더

| 경로 | 내용 |
|---|---|
| `index.html` | 완성 페이지 (한 파일, 외부 요청 없음) |
| `data/dropout_run.json` | 실험 기록: 오차 곡선, 스냅숏 곡선 80개, 최종 가중치, 첫 60스텝 마스크 |
| `data/haru_lines.json` | 하루의 대사 (화면용) |
| `data/haru_sprites.json` | 하루 표정 7장 (WebP, 216px) |
| `tools/experiment.py` | 실험 재현 (numpy, 시드 51) |
| `tools/haru_sprites.py` | 캐릭터 팩에서 표정 그림 만들기 |
| `tools/build_page.py` | `page_template.html` + 데이터 → `index.html` |

다시 만들기 (저장소 맨 위 폴더에서):

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## 출처

- 실험 아이디어와 16줄 코드: “Machine Learning from Scratch, part 51: dropout” 릴. 원본 영상과 소리는 쓰지 않았고, 코드를 같은 시드로 다시 돌린 결과로 장면을 새로 그렸습니다.
- 드롭아웃 원 논문: Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- 하루 그림: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) 캐릭터 팩. 쓴 표정은 E07 설명, E01 기쁨, E08 안내, E04 놀람, E09 생각, E12 응원, E10 확인입니다.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="en"></a>

# Haru's Lab: Neuron Dropout

**AHNBOAT LAB · Haru's 3D Lab · EP.01** — the experiment bench (12, 0, 12) in the 2nd-floor lab of Lab Town: https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Lab assistant Haru reruns the dropout experiment directly and explains it with numbers and charts.

- Page: https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html
- Lab home: https://www.ahnboat.xyz/

## Language

This series is available in the original Korean and six translated editions.

- How to choose: pick from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is a supported one, it moves you to that language edition. Opening a translated address opens it as-is.
- Append `?lang=en` (and so on) to the address to open that language directly.
- Language edition files use the form `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What it does

During training, a coin is thrown for each hidden neuron to switch off about half (p = 0.5), and survivors are multiplied by 2 (inverted dropout). When training ends, everything is switched on.

The same 1-64-1 tanh network was trained twice on 12 noisy sin(3x) points: once plainly, once with dropout. Training used 60,000 steps of gradient descent with learning rate 0.002.

| | Regular net | Dropout net |
|---|---:|---:|
| Error on 99 new points (final) | 0.135 | 0.045 |
| New-point error (100 steps) | 0.026 | 0.055 |
| Training-point error (final) | 0.000 | 0.069 |
| Share of output weights held by the top 8 neurons | 47 % | 33 % |

The dropout net's new-point error is 3× smaller. In exchange, it memorizes the training points less.

## Page structure (10 parts, 35 lines)

1. Intro · 2. Coin flips every step · 3. Overfitting in the regular net · 4. Cannot rely on neighbors · 5. Small tests · 6. After training: the average · 7. Hinton et al., 2012 · 8. Code: mask and ×2 · 9. Result: 3× smaller error · 10. Summary

All scenes are drawn on canvas. The small-network curves and the average curve are computed on the page directly from the trained weights.

## Folder

| Path | Content |
|---|---|
| `index.html` | Finished page (single file, no external requests) |
| `data/dropout_run.json` | Experiment records: error curves, 80 snapshot curves, final weights, mask for the first 60 steps |
| `data/haru_lines.json` | Haru's lines (for display) |
| `data/haru_sprites.json` | Haru's 7 expression images (WebP, 216px) |
| `tools/experiment.py` | Experiment replication (NumPy, seed 51) |
| `tools/haru_sprites.py` | Making expression images from the character pack |
| `tools/build_page.py` | `page_template.html` + data → `index.html` |

To rebuild (from the top folder of the repository):

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## Sources

- Experiment idea and 16-line code: the "Machine Learning from Scratch, part 51: dropout" reel. The original video and sound were not used; the scenes were redrawn from rerunning the code with the same seed.
- Original dropout paper: Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- Haru illustrations: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Expressions used: E07 explain, E01 joy, E08 guide, E04 surprise, E09 think, E12 cheer, E10 confirm.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="zh"></a>

# Haru 的实验室：神经元的 Dropout

**AHNBOAT LAB · Haru 的 3D 实验室 · EP.01** — Lab Town 二层实验室的实验台 (12, 0, 12)：https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

实验助手 Haru 亲自重新运行 Dropout 实验，并用数字和图像进行讲解。

- 页面：https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html
- 研究室主页：https://www.ahnboat.xyz/

## 语言

本系列提供韩语原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，如果浏览器语言是受支持的语言，会切换到对应语言版本。通过译文地址访问时则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## 做了什么

训练时，每个隐藏神经元抛一次硬币，约一半被关掉（p = 0.5），存活的神经元乘以 2（逆 Dropout）。训练结束后全部开启。

用含噪声的 sin(3x) 12 个点，对同样的 1-64-1 tanh 网络训练两次。一次普通训练，一次使用 Dropout，训练采用梯度下降 60,000 步，学习率 0.002。

| | 普通网络 | Dropout 网络 |
|---|---:|---:|
| 99 个新点的误差（最终） | 0.135 | 0.045 |
| 新点误差（100 步） | 0.026 | 0.055 |
| 训练点误差（最终） | 0.000 | 0.069 |
| 前 8 个神经元的输出权重占比 | 47 % | 33 % |

Dropout 网络在新点上的误差小 3 倍。代价是训练点的记忆没有那么多。

## 页面结构（10 个段落，35 句台词）

1. 开场 · 2. 每一步抛硬币 · 3. 普通网络的过拟合 · 4. 无法依赖邻居 · 5. 小型测试 · 6. 训练后：取平均 · 7. Hinton et al., 2012 · 8. 代码：掩码与 ×2 · 9. 结果：误差小 3 倍 · 10. 小结

所有场景都用 Canvas 绘制。小网络曲线和平均曲线由训练完成的权重直接在页面中计算。

## 文件夹

| 路径 | 内容 |
|---|---|
| `index.html` | 完成版页面（单文件，无外部请求） |
| `data/dropout_run.json` | 实验记录：误差曲线、80 条快照曲线、最终权重、前 60 步掩码 |
| `data/haru_lines.json` | Haru 的台词（用于画面） |
| `data/haru_sprites.json` | Haru 表情 7 张（WebP, 216px） |
| `tools/experiment.py` | 实验复现（numpy，种子 51） |
| `tools/haru_sprites.py` | 从角色包生成表情图 |
| `tools/build_page.py` | `page_template.html` + 数据 → `index.html` |

重新生成（在仓库根目录执行）：

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## 出处

- 实验构思与 16 行代码来自“Machine Learning from Scratch, part 51: dropout”短片。未使用原视频画面和声音，而是用相同种子重新运行代码，并据此重绘场景。
- Dropout 原论文：Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012)。
- Haru 形象：[fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) 角色包。使用的表情为 E07 讲解、E01 开心、E08 指引、E04 惊讶、E09 思考、E12 鼓励、E10 确认。

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="ja"></a>

# ハルの実験室：ニューロンのドロップアウト

**AHNBOAT LAB · ハルの3次元実験室 · EP.01** — ラブタウン2階の実験室の実験台 (12, 0, 12)：https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

実験助手のハルが、ドロップアウトの実験を直接再び回し、数字と図で説明します。

- ページ：https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html
- 研究室ホーム：https://www.ahnboat.xyz/

## 言語

このシリーズは韓国語の原本と、外国語版6つで見られます。

- 選び方：画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移動します。翻訳版のアドレスから入ったときはそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## 何をするのか

学習時、隠れ層のニューロンごとにコインを投げて約半分を消し（p = 0.5）、残ったニューロンには2を掛けます（逆ドロップアウト）。学習が終わるとすべてオンにします。

同じ 1-64-1 tanh ネットワークを、ノイズの混じった sin(3x) の点 12 個で 2 回学習させました。1 回は通常どおり、もう 1 回はドロップアウトを使って学習し、学習は勾配降下法 60,000 ステップ、学習率 0.002 です。

| | 通常のネットワーク | ドロップアウトのネットワーク |
|---|---:|---:|
| 新しい点99個の誤差（最終） | 0.135 | 0.045 |
| 新しい点の誤差（100ステップ） | 0.026 | 0.055 |
| 学習点の誤差（最終） | 0.000 | 0.069 |
| 上位8個のニューロンの出力重みの割合 | 47 % | 33 % |

ドロップアウトのネットワークは、新しい点の誤差が3倍小さいです。その代わり、学習点はあまり丸暗記しません。

## ページ構成（10パート、台詞35個）

1. イントロ · 2. 毎ステップのコイン投げ · 3. 通常のネットワークの過学習 · 4. 隣人に頼れない · 5. 小さなテスト · 6. 学習後：平均 · 7. Hinton et al., 2012 · 8. コード：マスクと×2 · 9. 結果：3倍小さい誤差 · 10. まとめ

場面はすべてキャンバスで描いています。小さなネットワークの曲線と平均の曲線は、学習済みの重みからページ内で直接計算します。

## フォルダ

| パス | 内容 |
|---|---|
| `index.html` | 完成ページ（1ファイル、外部リクエストなし） |
| `data/dropout_run.json` | 実験記録：誤差曲線、スナップショット曲線80本、最終の重み、最初の60ステップのマスク |
| `data/haru_lines.json` | ハルの台詞（画面用） |
| `data/haru_sprites.json` | ハルの表情7枚（WebP、216px） |
| `tools/experiment.py` | 実験の再現（numpy、シード51） |
| `tools/haru_sprites.py` | キャラクターパックから表情の絵を作る |
| `tools/build_page.py` | `page_template.html` + データ → `index.html` |

作り直す（リポジトリの一番上のフォルダで）：

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## 出典

- 実験のアイデアと16行のコード：“Machine Learning from Scratch, part 51: dropout” のリール。元の動画と音声は使わず、コードを同じシードで再び回した結果から場面を新しく描きました。
- ドロップアウトの原論文：Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- ハルの絵：[fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) キャラクターパック。使った表情は E07 説明、E01 喜び、E08 案内、E04 驚き、E09 思考、E12 応援、E10 確認です。

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="uz"></a>

# Haru laboratoriyasi: neyronlar uchun dropout

**AHNBOAT LAB · Haru uch oʻlchamli laboratoriyasi · EP.01** — lab shahar 2-qavat tajriba xonasidagi stol (12, 0, 12): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Tajriba yordamchisi Haru dropout tajribasini oʻzi qaytadan ishga tushirib, raqamlar va rasmlar bilan tushuntiradi.

- Sahifa: https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html
- Laboratoriya uy sahifasi: https://www.ahnboat.xyz/

## Til

Bu seriyani koreys asl nusxasi va 6 ta tarjima tilida koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manziliga kirsangiz, u oʻz holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## Nima qilinadi

Oʻqish paytida har bir yashirin neyron uchun tanga tashlanib, taxminan yarmi oʻchiriladi (p = 0.5), qolganlariga esa 2 koʻpaytiriladi (teskari dropout). Oʻqitish tugagach hammasi yoqiladi.

Xuddi shu 1-64-1 tanh tarmoq shovqinli sin(3x) ning 12 ta nuqtasi bilan ikki marta oʻqitildi. Bir marta oddiy, bir marta dropout bilan; oʻqitish gradiyent tushish boʻyicha 60 000 qadam, oʻrganish tezligi 0.002.

| | Oddiy tarmoq | Dropout tarmoq |
|---|---:|---:|
| 99 ta yangi nuqta xatosi (yakuniy) | 0.135 | 0.045 |
| Yangi nuqta xatosi (100-qadam) | 0.026 | 0.055 |
| Oʻquv nuqtalari xatosi (yakuniy) | 0.000 | 0.069 |
| Yuqori 8 ta neyronning chiqish vazni ulushi | 47 % | 33 % |

Dropout tarmoqning yangi nuqta xatosi 3 marta kichik. Evaziga oʻquv nuqtalarini kamroq yodlaydi.

## Sahifa tuzilishi (10 qism, 35 replika)

1. Kirish · 2. Har qadamda tanga tashlash · 3. Oddiy tarmoqning haddan tashqari moslashishi · 4. Qoʻshnilarga tayanib boʻlmaydi · 5. Kichik sinovlar · 6. Oʻqitishdan keyin: oʻrtacha · 7. Hinton et al., 2012 · 8. Kod: maska va ×2 · 9. Natija: 3 marta kichik xato · 10. Xulosa

Barcha sahnalar kanvasda chiziladi. Kichik tarmoq va oʻrtacha egri chiziqlar oʻrgatilgan vaznlar bilan sahifaning oʻzida hisoblanadi.

## Papka

| Yoʻl | Mazmun |
|---|---|
| `index.html` | Tayyor sahifa (bitta fayl, tashqi soʻrovlarsiz) |
| `data/dropout_run.json` | Tajriba yozuvlari: xato egri chiziqlari, 80 ta oniy egri chiziq, yakuniy vaznlar, birinchi 60 qadam maskalari |
| `data/haru_lines.json` | Harуning replikalari (ekran uchun) |
| `data/haru_sprites.json` | Haru ifodalari 7 ta rasm (WebP, 216px) |
| `tools/experiment.py` | Tajribani takrorlash (numpy, urugʻ 51) |
| `tools/haru_sprites.py` | Xarakter toʻplamidan ifoda rasmlarini yaratish |
| `tools/build_page.py` | `page_template.html` + maʼlumotlar → `index.html` |

Qaytadan yaratish (repozitoriya ildiz papkasidan):

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## Manba

- Tajriba gʻoyasi va 16 qatorli kod: “Machine Learning from Scratch, part 51: dropout” rolik. Asl video va ovoz ishlatilmagan; kod bir xil urugʻ bilan qayta ishga tushirilib, sahnalar yangidan chizilgan.
- Dropout asl maqolasi: Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- Haru rasmi: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) xarakter toʻplami. Ishlatilgan ifodalar: E07 tushuntirish, E01 quvonch, E08 yoʻl-yoʻriq, E04 hayrat, E09 oʻylash, E12 qoʻllab-quvvatlash, E10 tasdiq.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="ru"></a>

# Лаборатория Хару: Дропаут нейронов

**AHNBOAT LAB · 3D-лаборатория ассистента Хару · EP.01** — экспериментальный стол (12, 0, 12) во 2-м этаже лаборатории LabTown: https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Ассистент Хару снова запускает эксперимент с дропаутом и объясняет его через цифры и графики.

- Страница: https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html
- Домашняя страница лаборатории: https://www.ahnboat.xyz/

## Язык

Этот цикл доступен на исходном корейском и на 6 переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, откроется языковая версия. Если вы зашли по адресу перевода, откроется он.
- Чтобы открыть нужный язык сразу, добавьте в конец адреса, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## Что делает

При обучении каждому скрытому нейрону бросается монета: примерно половина выключается (p = 0.5), выжившим умножается на 2 (inverted dropout). После обучения все включаются.

Ту же сеть 1-64-1 tanh обучили дважды на 12 точках sin(3x) с шумом: один раз без дропаута, один раз с дропаутом. Обучение — градиентный спуск, 60 000 шагов, скорость обучения 0.002.

| | Обычная сеть | Сеть с дропаутом |
|---|---:|---:|
| Ошибка на 99 новых точках (итог) | 0.135 | 0.045 |
| Ошибка на новых точках (100 шаг) | 0.026 | 0.055 |
| Ошибка на точках обучения (итог) | 0.000 | 0.069 |
| Доля топ-8 нейронов в выходных весах | 47 % | 33 % |

Ошибка сети с дропаутом на новых точках втрое меньше. Зато на точках обучения она меньше заучивает.

## Структура страницы (10 частей, 35 реплик)

1. Вступление · 2. Бросок монеты на каждом шаге · 3. Переобучение обычной сети · 4. Нельзя опереться на соседей · 5. Маленькие эксперименты · 6. После обучения: среднее · 7. Hinton et al., 2012 · 8. Код: маска и ×2 · 9. Результат: ошибка в 3 раза меньше · 10. Итог

Все сцены рисуются на canvas. Кривые малых сетей и кривая среднего вычисляются на странице прямо по обученным весам.

## Папка

| Путь | Содержание |
|---|---|
| `index.html` | Готовая страница (один файл, без внешних запросов) |
| `data/dropout_run.json` | Журнал эксперимента: кривые ошибок, 80 кривых снимков, итоговые веса, маски первых 60 шагов |
| `data/haru_lines.json` | Реплики Хару (для экрана) |
| `data/haru_sprites.json` | 7 выражений Хару (WebP, 216 px) |
| `tools/experiment.py` | Воспроизведение эксперимента (numpy, seed 51) |
| `tools/haru_sprites.py` | Создание рисунков выражений из набора персонажа |
| `tools/build_page.py` | `page_template.html` + данные → `index.html` |

Пересборка (из корневой папки репозитория):

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## Источник

- Идея эксперимента и 16 строк кода: ролик «Machine Learning from Scratch, part 51: dropout». Исходное видео и звук не использовались — сцена перерисована по результатам повторного запуска кода с тем же seed.
- Оригинальная статья о дропауте: Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- Рисунки Хару: набор персонажа [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/). Использованные выражения: E07 объяснение, E01 радость, E08 пояснение, E04 удивление, E09 раздумье, E12 поддержка, E10 подтверждение.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="vi"></a>

# Phòng thí nghiệm của Haru: Dropout trong neuron

**AHNBOAT LAB · Phòng thí nghiệm 3D của trợ lý Haru · EP.01** — Bàn thí nghiệm (12, 0, 12) ở phòng thí nghiệm tầng 2 của Lab Town: https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Trợ lý thí nghiệm Haru chạy lại thí nghiệm dropout và giải thích bằng số liệu và hình vẽ.

- Trang: https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html
- Trang chủ phòng nghiên cứu: https://www.ahnboat.xyz/

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: dùng ô 🌐 Ngôn ngữ trên thanh menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trong trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tên tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## Làm gì

Khi học, mỗi neuron ẩn tung đồng xu để tắt khoảng một nửa (p = 0,5), và neuron sống sót được nhân với 2 (dropout ngược). Học xong thì bật lại tất cả.

Cùng một mạng tanh 1-64-1 được huấn luyện hai lần trên 12 điểm sin(3x) có lẫn nhiễu. Một lần huấn luyện bình thường, một lần dùng dropout; việc huấn luyện dùng hạ gradient 60,000 bước, tốc độ học 0.002.

| | Mạng thường | Mạng dropout |
|---|---:|---:|
| Lỗi trên 99 điểm mới (cuối) | 0.135 | 0.045 |
| Lỗi điểm mới (100 bước) | 0.026 | 0.055 |
| Lỗi trên điểm học (cuối) | 0.000 | 0.069 |
| Tỷ lệ trọng số đầu ra của 8 neuron hàng đầu | 47 % | 33 % |

Lỗi điểm mới của mạng dropout nhỏ hơn 3 lần. Đổi lại, nó thuộc lòng điểm học ít hơn.

## Cấu trúc trang (10 phần, 35 lời thoại)

1. Mở đầu · 2. Tung đồng xu ở mỗi bước · 3. Quá khớp ở mạng thường · 4. Không thể dựa vào láng giềng · 5. Những bài thi nhỏ · 6. Sau khi học: trung bình · 7. Hinton et al., 2012 · 8. Mã: mặt nạ và ×2 · 9. Kết quả: lỗi nhỏ hơn 3 lần · 10. Tổng kết

Mọi cảnh đều được vẽ bằng canvas. Đường cong mạng nhỏ và đường trung bình được tính trực tiếp trên trang bằng trọng số đã học xong.

## Thư mục

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang hoàn chỉnh (một tệp, không yêu cầu bên ngoài) |
| `data/dropout_run.json` | Bản ghi thí nghiệm: đường cong lỗi, 80 đường cong ảnh chụp, trọng số cuối, mặt nạ 60 bước đầu |
| `data/haru_lines.json` | Lời thoại của Haru (cho màn hình) |
| `data/haru_sprites.json` | 7 biểu cảm của Haru (WebP, 216px) |
| `tools/experiment.py` | Chạy lại thí nghiệm (numpy, hạt giống 51) |
| `tools/haru_sprites.py` | Tạo hình biểu cảm từ bộ nhân vật |
| `tools/build_page.py` | `page_template.html` + dữ liệu → `index.html` |

Dựng lại (từ thư mục gốc của kho):

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## Nguồn

- Ý tưởng thí nghiệm và mã 16 dòng: video “Machine Learning from Scratch, part 51: dropout”. Không dùng video hay âm thanh gốc; cảnh được vẽ lại từ kết quả chạy lại mã với cùng hạt giống.
- Bài báo gốc về dropout: Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- Hình Haru: bộ nhân vật [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/). Các biểu cảm dùng là E07 giải thích, E01 vui, E08 hướng dẫn, E04 ngạc nhiên, E09 suy nghĩ, E12 cổ vũ, E10 xác nhận.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Haru's Lab: Neuron Dropout

**AHNBOAT LAB · Haru's 3D Lab · EP.01** — the experiment bench (12, 0, 12) in the 2nd-floor lab of Lab Town: https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Lab assistant Haru reruns the dropout experiment directly and explains it with numbers and charts.

- Page: https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html
- Lab home: https://www.ahnboat.xyz/

## Language

This series is available in the original Korean and six translated editions.

- How to choose: pick from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is a supported one, it moves you to that language edition. Opening a translated address opens it as-is.
- Append `?lang=en` (and so on) to the address to open that language directly.
- Language edition files use the form `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What it does

During training, a coin is thrown for each hidden neuron to switch off about half (p = 0.5), and survivors are multiplied by 2 (inverted dropout). When training ends, everything is switched on.

The same 1-64-1 tanh network was trained twice on 12 noisy sin(3x) points: once plainly, once with dropout. Training used 60,000 steps of gradient descent with learning rate 0.002.

| | Regular net | Dropout net |
|---|---:|---:|
| Error on 99 new points (final) | 0.135 | 0.045 |
| New-point error (100 steps) | 0.026 | 0.055 |
| Training-point error (final) | 0.000 | 0.069 |
| Share of output weights held by the top 8 neurons | 47 % | 33 % |

The dropout net's new-point error is 3× smaller. In exchange, it memorizes the training points less.

## Page structure (10 parts, 35 lines)

1. Intro · 2. Coin flips every step · 3. Overfitting in the regular net · 4. Cannot rely on neighbors · 5. Small tests · 6. After training: the average · 7. Hinton et al., 2012 · 8. Code: mask and ×2 · 9. Result: 3× smaller error · 10. Summary

All scenes are drawn on canvas. The small-network curves and the average curve are computed on the page directly from the trained weights.

## Folder

| Path | Content |
|---|---|
| `index.html` | Finished page (single file, no external requests) |
| `data/dropout_run.json` | Experiment records: error curves, 80 snapshot curves, final weights, mask for the first 60 steps |
| `data/haru_lines.json` | Haru's lines (for display) |
| `data/haru_sprites.json` | Haru's 7 expression images (WebP, 216px) |
| `tools/experiment.py` | Experiment replication (NumPy, seed 51) |
| `tools/haru_sprites.py` | Making expression images from the character pack |
| `tools/build_page.py` | `page_template.html` + data → `index.html` |

To rebuild (from the top folder of the repository):

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## Sources

- Experiment idea and 16-line code: the "Machine Learning from Scratch, part 51: dropout" reel. The original video and sound were not used; the scenes were redrawn from rerunning the code with the same seed.
- Original dropout paper: Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- Haru illustrations: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Expressions used: E07 explain, E01 joy, E08 guide, E04 surprise, E09 think, E12 cheer, E10 confirm.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="en"></a>

# Haru's Lab: Neuron Dropout

**AHNBOAT LAB · Haru's 3D Lab · EP.01** — the experiment bench (12, 0, 12) in the 2nd-floor lab of Lab Town: https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Lab assistant Haru reruns the dropout experiment directly and explains it with numbers and charts.

- Page: https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html
- Lab home: https://www.ahnboat.xyz/

## Language

This series is available in the original Korean and six translated editions.

- How to choose: pick from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is a supported one, it moves you to that language edition. Opening a translated address opens it as-is.
- Append `?lang=en` (and so on) to the address to open that language directly.
- Language edition files use the form `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What it does

During training, a coin is thrown for each hidden neuron to switch off about half (p = 0.5), and survivors are multiplied by 2 (inverted dropout). When training ends, everything is switched on.

The same 1-64-1 tanh network was trained twice on 12 noisy sin(3x) points: once plainly, once with dropout. Training used 60,000 steps of gradient descent with learning rate 0.002.

| | Regular net | Dropout net |
|---|---:|---:|
| Error on 99 new points (final) | 0.135 | 0.045 |
| New-point error (100 steps) | 0.026 | 0.055 |
| Training-point error (final) | 0.000 | 0.069 |
| Share of output weights held by the top 8 neurons | 47 % | 33 % |

The dropout net's new-point error is 3× smaller. In exchange, it memorizes the training points less.

## Page structure (10 parts, 35 lines)

1. Intro · 2. Coin flips every step · 3. Overfitting in the regular net · 4. Cannot rely on neighbors · 5. Small tests · 6. After training: the average · 7. Hinton et al., 2012 · 8. Code: mask and ×2 · 9. Result: 3× smaller error · 10. Summary

All scenes are drawn on canvas. The small-network curves and the average curve are computed on the page directly from the trained weights.

## Folder

| Path | Content |
|---|---|
| `index.html` | Finished page (single file, no external requests) |
| `data/dropout_run.json` | Experiment records: error curves, 80 snapshot curves, final weights, mask for the first 60 steps |
| `data/haru_lines.json` | Haru's lines (for display) |
| `data/haru_sprites.json` | Haru's 7 expression images (WebP, 216px) |
| `tools/experiment.py` | Experiment replication (NumPy, seed 51) |
| `tools/haru_sprites.py` | Making expression images from the character pack |
| `tools/build_page.py` | `page_template.html` + data → `index.html` |

To rebuild (from the top folder of the repository):

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## Sources

- Experiment idea and 16-line code: the "Machine Learning from Scratch, part 51: dropout" reel. The original video and sound were not used; the scenes were redrawn from rerunning the code with the same seed.
- Original dropout paper: Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- Haru illustrations: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Expressions used: E07 explain, E01 joy, E08 guide, E04 surprise, E09 think, E12 cheer, E10 confirm.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="zh"></a>

# Haru 的实验室：神经元的 Dropout

**AHNBOAT LAB · Haru 的 3D 实验室 · EP.01** — Lab Town 二层实验室的实验台 (12, 0, 12)：https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

实验助手 Haru 亲自重新运行 Dropout 实验，并用数字和图像进行讲解。

- 页面：https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html
- 研究室主页：https://www.ahnboat.xyz/

## 语言

本系列提供韩语原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，如果浏览器语言是受支持的语言，会切换到对应语言版本。通过译文地址访问时则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## 做了什么

训练时，每个隐藏神经元抛一次硬币，约一半被关掉（p = 0.5），存活的神经元乘以 2（逆 Dropout）。训练结束后全部开启。

用含噪声的 sin(3x) 12 个点，对同样的 1-64-1 tanh 网络训练两次。一次普通训练，一次使用 Dropout，训练采用梯度下降 60,000 步，学习率 0.002。

| | 普通网络 | Dropout 网络 |
|---|---:|---:|
| 99 个新点的误差（最终） | 0.135 | 0.045 |
| 新点误差（100 步） | 0.026 | 0.055 |
| 训练点误差（最终） | 0.000 | 0.069 |
| 前 8 个神经元的输出权重占比 | 47 % | 33 % |

Dropout 网络在新点上的误差小 3 倍。代价是训练点的记忆没有那么多。

## 页面结构（10 个段落，35 句台词）

1. 开场 · 2. 每一步抛硬币 · 3. 普通网络的过拟合 · 4. 无法依赖邻居 · 5. 小型测试 · 6. 训练后：取平均 · 7. Hinton et al., 2012 · 8. 代码：掩码与 ×2 · 9. 结果：误差小 3 倍 · 10. 小结

所有场景都用 Canvas 绘制。小网络曲线和平均曲线由训练完成的权重直接在页面中计算。

## 文件夹

| 路径 | 内容 |
|---|---|
| `index.html` | 完成版页面（单文件，无外部请求） |
| `data/dropout_run.json` | 实验记录：误差曲线、80 条快照曲线、最终权重、前 60 步掩码 |
| `data/haru_lines.json` | Haru 的台词（用于画面） |
| `data/haru_sprites.json` | Haru 表情 7 张（WebP, 216px） |
| `tools/experiment.py` | 实验复现（numpy，种子 51） |
| `tools/haru_sprites.py` | 从角色包生成表情图 |
| `tools/build_page.py` | `page_template.html` + 数据 → `index.html` |

重新生成（在仓库根目录执行）：

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## 出处

- 实验构思与 16 行代码来自“Machine Learning from Scratch, part 51: dropout”短片。未使用原视频画面和声音，而是用相同种子重新运行代码，并据此重绘场景。
- Dropout 原论文：Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012)。
- Haru 形象：[fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) 角色包。使用的表情为 E07 讲解、E01 开心、E08 指引、E04 惊讶、E09 思考、E12 鼓励、E10 确认。

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="ja"></a>

# ハルの実験室：ニューロンのドロップアウト

**AHNBOAT LAB · ハルの3次元実験室 · EP.01** — ラブタウン2階の実験室の実験台 (12, 0, 12)：https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

実験助手のハルが、ドロップアウトの実験を直接再び回し、数字と図で説明します。

- ページ：https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html
- 研究室ホーム：https://www.ahnboat.xyz/

## 言語

このシリーズは韓国語の原本と、外国語版6つで見られます。

- 選び方：画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移動します。翻訳版のアドレスから入ったときはそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## 何をするのか

学習時、隠れ層のニューロンごとにコインを投げて約半分を消し（p = 0.5）、残ったニューロンには2を掛けます（逆ドロップアウト）。学習が終わるとすべてオンにします。

同じ 1-64-1 tanh ネットワークを、ノイズの混じった sin(3x) の点 12 個で 2 回学習させました。1 回は通常どおり、もう 1 回はドロップアウトを使って学習し、学習は勾配降下法 60,000 ステップ、学習率 0.002 です。

| | 通常のネットワーク | ドロップアウトのネットワーク |
|---|---:|---:|
| 新しい点99個の誤差（最終） | 0.135 | 0.045 |
| 新しい点の誤差（100ステップ） | 0.026 | 0.055 |
| 学習点の誤差（最終） | 0.000 | 0.069 |
| 上位8個のニューロンの出力重みの割合 | 47 % | 33 % |

ドロップアウトのネットワークは、新しい点の誤差が3倍小さいです。その代わり、学習点はあまり丸暗記しません。

## ページ構成（10パート、台詞35個）

1. イントロ · 2. 毎ステップのコイン投げ · 3. 通常のネットワークの過学習 · 4. 隣人に頼れない · 5. 小さなテスト · 6. 学習後：平均 · 7. Hinton et al., 2012 · 8. コード：マスクと×2 · 9. 結果：3倍小さい誤差 · 10. まとめ

場面はすべてキャンバスで描いています。小さなネットワークの曲線と平均の曲線は、学習済みの重みからページ内で直接計算します。

## フォルダ

| パス | 内容 |
|---|---|
| `index.html` | 完成ページ（1ファイル、外部リクエストなし） |
| `data/dropout_run.json` | 実験記録：誤差曲線、スナップショット曲線80本、最終の重み、最初の60ステップのマスク |
| `data/haru_lines.json` | ハルの台詞（画面用） |
| `data/haru_sprites.json` | ハルの表情7枚（WebP、216px） |
| `tools/experiment.py` | 実験の再現（numpy、シード51） |
| `tools/haru_sprites.py` | キャラクターパックから表情の絵を作る |
| `tools/build_page.py` | `page_template.html` + データ → `index.html` |

作り直す（リポジトリの一番上のフォルダで）：

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## 出典

- 実験のアイデアと16行のコード：“Machine Learning from Scratch, part 51: dropout” のリール。元の動画と音声は使わず、コードを同じシードで再び回した結果から場面を新しく描きました。
- ドロップアウトの原論文：Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- ハルの絵：[fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) キャラクターパック。使った表情は E07 説明、E01 喜び、E08 案内、E04 驚き、E09 思考、E12 応援、E10 確認です。

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="uz"></a>

# Haru laboratoriyasi: neyronlar uchun dropout

**AHNBOAT LAB · Haru uch oʻlchamli laboratoriyasi · EP.01** — lab shahar 2-qavat tajriba xonasidagi stol (12, 0, 12): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Tajriba yordamchisi Haru dropout tajribasini oʻzi qaytadan ishga tushirib, raqamlar va rasmlar bilan tushuntiradi.

- Sahifa: https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html
- Laboratoriya uy sahifasi: https://www.ahnboat.xyz/

## Til

Bu seriyani koreys asl nusxasi va 6 ta tarjima tilida koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manziliga kirsangiz, u oʻz holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## Nima qilinadi

Oʻqish paytida har bir yashirin neyron uchun tanga tashlanib, taxminan yarmi oʻchiriladi (p = 0.5), qolganlariga esa 2 koʻpaytiriladi (teskari dropout). Oʻqitish tugagach hammasi yoqiladi.

Xuddi shu 1-64-1 tanh tarmoq shovqinli sin(3x) ning 12 ta nuqtasi bilan ikki marta oʻqitildi. Bir marta oddiy, bir marta dropout bilan; oʻqitish gradiyent tushish boʻyicha 60 000 qadam, oʻrganish tezligi 0.002.

| | Oddiy tarmoq | Dropout tarmoq |
|---|---:|---:|
| 99 ta yangi nuqta xatosi (yakuniy) | 0.135 | 0.045 |
| Yangi nuqta xatosi (100-qadam) | 0.026 | 0.055 |
| Oʻquv nuqtalari xatosi (yakuniy) | 0.000 | 0.069 |
| Yuqori 8 ta neyronning chiqish vazni ulushi | 47 % | 33 % |

Dropout tarmoqning yangi nuqta xatosi 3 marta kichik. Evaziga oʻquv nuqtalarini kamroq yodlaydi.

## Sahifa tuzilishi (10 qism, 35 replika)

1. Kirish · 2. Har qadamda tanga tashlash · 3. Oddiy tarmoqning haddan tashqari moslashishi · 4. Qoʻshnilarga tayanib boʻlmaydi · 5. Kichik sinovlar · 6. Oʻqitishdan keyin: oʻrtacha · 7. Hinton et al., 2012 · 8. Kod: maska va ×2 · 9. Natija: 3 marta kichik xato · 10. Xulosa

Barcha sahnalar kanvasda chiziladi. Kichik tarmoq va oʻrtacha egri chiziqlar oʻrgatilgan vaznlar bilan sahifaning oʻzida hisoblanadi.

## Papka

| Yoʻl | Mazmun |
|---|---|
| `index.html` | Tayyor sahifa (bitta fayl, tashqi soʻrovlarsiz) |
| `data/dropout_run.json` | Tajriba yozuvlari: xato egri chiziqlari, 80 ta oniy egri chiziq, yakuniy vaznlar, birinchi 60 qadam maskalari |
| `data/haru_lines.json` | Harуning replikalari (ekran uchun) |
| `data/haru_sprites.json` | Haru ifodalari 7 ta rasm (WebP, 216px) |
| `tools/experiment.py` | Tajribani takrorlash (numpy, urugʻ 51) |
| `tools/haru_sprites.py` | Xarakter toʻplamidan ifoda rasmlarini yaratish |
| `tools/build_page.py` | `page_template.html` + maʼlumotlar → `index.html` |

Qaytadan yaratish (repozitoriya ildiz papkasidan):

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## Manba

- Tajriba gʻoyasi va 16 qatorli kod: “Machine Learning from Scratch, part 51: dropout” rolik. Asl video va ovoz ishlatilmagan; kod bir xil urugʻ bilan qayta ishga tushirilib, sahnalar yangidan chizilgan.
- Dropout asl maqolasi: Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- Haru rasmi: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) xarakter toʻplami. Ishlatilgan ifodalar: E07 tushuntirish, E01 quvonch, E08 yoʻl-yoʻriq, E04 hayrat, E09 oʻylash, E12 qoʻllab-quvvatlash, E10 tasdiq.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="ru"></a>

# Лаборатория Хару: Дропаут нейронов

**AHNBOAT LAB · 3D-лаборатория ассистента Хару · EP.01** — экспериментальный стол (12, 0, 12) во 2-м этаже лаборатории LabTown: https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Ассистент Хару снова запускает эксперимент с дропаутом и объясняет его через цифры и графики.

- Страница: https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html
- Домашняя страница лаборатории: https://www.ahnboat.xyz/

## Язык

Этот цикл доступен на исходном корейском и на 6 переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, откроется языковая версия. Если вы зашли по адресу перевода, откроется он.
- Чтобы открыть нужный язык сразу, добавьте в конец адреса, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## Что делает

При обучении каждому скрытому нейрону бросается монета: примерно половина выключается (p = 0.5), выжившим умножается на 2 (inverted dropout). После обучения все включаются.

Ту же сеть 1-64-1 tanh обучили дважды на 12 точках sin(3x) с шумом: один раз без дропаута, один раз с дропаутом. Обучение — градиентный спуск, 60 000 шагов, скорость обучения 0.002.

| | Обычная сеть | Сеть с дропаутом |
|---|---:|---:|
| Ошибка на 99 новых точках (итог) | 0.135 | 0.045 |
| Ошибка на новых точках (100 шаг) | 0.026 | 0.055 |
| Ошибка на точках обучения (итог) | 0.000 | 0.069 |
| Доля топ-8 нейронов в выходных весах | 47 % | 33 % |

Ошибка сети с дропаутом на новых точках втрое меньше. Зато на точках обучения она меньше заучивает.

## Структура страницы (10 частей, 35 реплик)

1. Вступление · 2. Бросок монеты на каждом шаге · 3. Переобучение обычной сети · 4. Нельзя опереться на соседей · 5. Маленькие эксперименты · 6. После обучения: среднее · 7. Hinton et al., 2012 · 8. Код: маска и ×2 · 9. Результат: ошибка в 3 раза меньше · 10. Итог

Все сцены рисуются на canvas. Кривые малых сетей и кривая среднего вычисляются на странице прямо по обученным весам.

## Папка

| Путь | Содержание |
|---|---|
| `index.html` | Готовая страница (один файл, без внешних запросов) |
| `data/dropout_run.json` | Журнал эксперимента: кривые ошибок, 80 кривых снимков, итоговые веса, маски первых 60 шагов |
| `data/haru_lines.json` | Реплики Хару (для экрана) |
| `data/haru_sprites.json` | 7 выражений Хару (WebP, 216 px) |
| `tools/experiment.py` | Воспроизведение эксперимента (numpy, seed 51) |
| `tools/haru_sprites.py` | Создание рисунков выражений из набора персонажа |
| `tools/build_page.py` | `page_template.html` + данные → `index.html` |

Пересборка (из корневой папки репозитория):

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## Источник

- Идея эксперимента и 16 строк кода: ролик «Machine Learning from Scratch, part 51: dropout». Исходное видео и звук не использовались — сцена перерисована по результатам повторного запуска кода с тем же seed.
- Оригинальная статья о дропауте: Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- Рисунки Хару: набор персонажа [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/). Использованные выражения: E07 объяснение, E01 радость, E08 пояснение, E04 удивление, E09 раздумье, E12 поддержка, E10 подтверждение.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="vi"></a>

# Phòng thí nghiệm của Haru: Dropout trong neuron

**AHNBOAT LAB · Phòng thí nghiệm 3D của trợ lý Haru · EP.01** — Bàn thí nghiệm (12, 0, 12) ở phòng thí nghiệm tầng 2 của Lab Town: https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Trợ lý thí nghiệm Haru chạy lại thí nghiệm dropout và giải thích bằng số liệu và hình vẽ.

- Trang: https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html
- Trang chủ phòng nghiên cứu: https://www.ahnboat.xyz/

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: dùng ô 🌐 Ngôn ngữ trên thanh menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trong trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tên tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## Làm gì

Khi học, mỗi neuron ẩn tung đồng xu để tắt khoảng một nửa (p = 0,5), và neuron sống sót được nhân với 2 (dropout ngược). Học xong thì bật lại tất cả.

Cùng một mạng tanh 1-64-1 được huấn luyện hai lần trên 12 điểm sin(3x) có lẫn nhiễu. Một lần huấn luyện bình thường, một lần dùng dropout; việc huấn luyện dùng hạ gradient 60,000 bước, tốc độ học 0.002.

| | Mạng thường | Mạng dropout |
|---|---:|---:|
| Lỗi trên 99 điểm mới (cuối) | 0.135 | 0.045 |
| Lỗi điểm mới (100 bước) | 0.026 | 0.055 |
| Lỗi trên điểm học (cuối) | 0.000 | 0.069 |
| Tỷ lệ trọng số đầu ra của 8 neuron hàng đầu | 47 % | 33 % |

Lỗi điểm mới của mạng dropout nhỏ hơn 3 lần. Đổi lại, nó thuộc lòng điểm học ít hơn.

## Cấu trúc trang (10 phần, 35 lời thoại)

1. Mở đầu · 2. Tung đồng xu ở mỗi bước · 3. Quá khớp ở mạng thường · 4. Không thể dựa vào láng giềng · 5. Những bài thi nhỏ · 6. Sau khi học: trung bình · 7. Hinton et al., 2012 · 8. Mã: mặt nạ và ×2 · 9. Kết quả: lỗi nhỏ hơn 3 lần · 10. Tổng kết

Mọi cảnh đều được vẽ bằng canvas. Đường cong mạng nhỏ và đường trung bình được tính trực tiếp trên trang bằng trọng số đã học xong.

## Thư mục

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang hoàn chỉnh (một tệp, không yêu cầu bên ngoài) |
| `data/dropout_run.json` | Bản ghi thí nghiệm: đường cong lỗi, 80 đường cong ảnh chụp, trọng số cuối, mặt nạ 60 bước đầu |
| `data/haru_lines.json` | Lời thoại của Haru (cho màn hình) |
| `data/haru_sprites.json` | 7 biểu cảm của Haru (WebP, 216px) |
| `tools/experiment.py` | Chạy lại thí nghiệm (numpy, hạt giống 51) |
| `tools/haru_sprites.py` | Tạo hình biểu cảm từ bộ nhân vật |
| `tools/build_page.py` | `page_template.html` + dữ liệu → `index.html` |

Dựng lại (từ thư mục gốc của kho):

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## Nguồn

- Ý tưởng thí nghiệm và mã 16 dòng: video “Machine Learning from Scratch, part 51: dropout”. Không dùng video hay âm thanh gốc; cảnh được vẽ lại từ kết quả chạy lại mã với cùng hạt giống.
- Bài báo gốc về dropout: Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- Hình Haru: bộ nhân vật [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/). Các biểu cảm dùng là E07 giải thích, E01 vui, E08 hướng dẫn, E04 ngạc nhiên, E09 suy nghĩ, E12 cổ vũ, E10 xác nhận.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Haru 的实验室：神经元的 Dropout

**AHNBOAT LAB · Haru 的 3D 实验室 · EP.01** — Lab Town 二层实验室的实验台 (12, 0, 12)：https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

实验助手 Haru 亲自重新运行 Dropout 实验，并用数字和图像进行讲解。

- 页面：https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html
- 研究室主页：https://www.ahnboat.xyz/

## 语言

本系列提供韩语原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，如果浏览器语言是受支持的语言，会切换到对应语言版本。通过译文地址访问时则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## 做了什么

训练时，每个隐藏神经元抛一次硬币，约一半被关掉（p = 0.5），存活的神经元乘以 2（逆 Dropout）。训练结束后全部开启。

用含噪声的 sin(3x) 12 个点，对同样的 1-64-1 tanh 网络训练两次。一次普通训练，一次使用 Dropout，训练采用梯度下降 60,000 步，学习率 0.002。

| | 普通网络 | Dropout 网络 |
|---|---:|---:|
| 99 个新点的误差（最终） | 0.135 | 0.045 |
| 新点误差（100 步） | 0.026 | 0.055 |
| 训练点误差（最终） | 0.000 | 0.069 |
| 前 8 个神经元的输出权重占比 | 47 % | 33 % |

Dropout 网络在新点上的误差小 3 倍。代价是训练点的记忆没有那么多。

## 页面结构（10 个段落，35 句台词）

1. 开场 · 2. 每一步抛硬币 · 3. 普通网络的过拟合 · 4. 无法依赖邻居 · 5. 小型测试 · 6. 训练后：取平均 · 7. Hinton et al., 2012 · 8. 代码：掩码与 ×2 · 9. 结果：误差小 3 倍 · 10. 小结

所有场景都用 Canvas 绘制。小网络曲线和平均曲线由训练完成的权重直接在页面中计算。

## 文件夹

| 路径 | 内容 |
|---|---|
| `index.html` | 完成版页面（单文件，无外部请求） |
| `data/dropout_run.json` | 实验记录：误差曲线、80 条快照曲线、最终权重、前 60 步掩码 |
| `data/haru_lines.json` | Haru 的台词（用于画面） |
| `data/haru_sprites.json` | Haru 表情 7 张（WebP, 216px） |
| `tools/experiment.py` | 实验复现（numpy，种子 51） |
| `tools/haru_sprites.py` | 从角色包生成表情图 |
| `tools/build_page.py` | `page_template.html` + 数据 → `index.html` |

重新生成（在仓库根目录执行）：

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## 出处

- 实验构思与 16 行代码来自“Machine Learning from Scratch, part 51: dropout”短片。未使用原视频画面和声音，而是用相同种子重新运行代码，并据此重绘场景。
- Dropout 原论文：Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012)。
- Haru 形象：[fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) 角色包。使用的表情为 E07 讲解、E01 开心、E08 指引、E04 惊讶、E09 思考、E12 鼓励、E10 确认。

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="en"></a>

# Haru's Lab: Neuron Dropout

**AHNBOAT LAB · Haru's 3D Lab · EP.01** — the experiment bench (12, 0, 12) in the 2nd-floor lab of Lab Town: https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Lab assistant Haru reruns the dropout experiment directly and explains it with numbers and charts.

- Page: https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html
- Lab home: https://www.ahnboat.xyz/

## Language

This series is available in the original Korean and six translated editions.

- How to choose: pick from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is a supported one, it moves you to that language edition. Opening a translated address opens it as-is.
- Append `?lang=en` (and so on) to the address to open that language directly.
- Language edition files use the form `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What it does

During training, a coin is thrown for each hidden neuron to switch off about half (p = 0.5), and survivors are multiplied by 2 (inverted dropout). When training ends, everything is switched on.

The same 1-64-1 tanh network was trained twice on 12 noisy sin(3x) points: once plainly, once with dropout. Training used 60,000 steps of gradient descent with learning rate 0.002.

| | Regular net | Dropout net |
|---|---:|---:|
| Error on 99 new points (final) | 0.135 | 0.045 |
| New-point error (100 steps) | 0.026 | 0.055 |
| Training-point error (final) | 0.000 | 0.069 |
| Share of output weights held by the top 8 neurons | 47 % | 33 % |

The dropout net's new-point error is 3× smaller. In exchange, it memorizes the training points less.

## Page structure (10 parts, 35 lines)

1. Intro · 2. Coin flips every step · 3. Overfitting in the regular net · 4. Cannot rely on neighbors · 5. Small tests · 6. After training: the average · 7. Hinton et al., 2012 · 8. Code: mask and ×2 · 9. Result: 3× smaller error · 10. Summary

All scenes are drawn on canvas. The small-network curves and the average curve are computed on the page directly from the trained weights.

## Folder

| Path | Content |
|---|---|
| `index.html` | Finished page (single file, no external requests) |
| `data/dropout_run.json` | Experiment records: error curves, 80 snapshot curves, final weights, mask for the first 60 steps |
| `data/haru_lines.json` | Haru's lines (for display) |
| `data/haru_sprites.json` | Haru's 7 expression images (WebP, 216px) |
| `tools/experiment.py` | Experiment replication (NumPy, seed 51) |
| `tools/haru_sprites.py` | Making expression images from the character pack |
| `tools/build_page.py` | `page_template.html` + data → `index.html` |

To rebuild (from the top folder of the repository):

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## Sources

- Experiment idea and 16-line code: the "Machine Learning from Scratch, part 51: dropout" reel. The original video and sound were not used; the scenes were redrawn from rerunning the code with the same seed.
- Original dropout paper: Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- Haru illustrations: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Expressions used: E07 explain, E01 joy, E08 guide, E04 surprise, E09 think, E12 cheer, E10 confirm.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="zh"></a>

# Haru 的实验室：神经元的 Dropout

**AHNBOAT LAB · Haru 的 3D 实验室 · EP.01** — Lab Town 二层实验室的实验台 (12, 0, 12)：https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

实验助手 Haru 亲自重新运行 Dropout 实验，并用数字和图像进行讲解。

- 页面：https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html
- 研究室主页：https://www.ahnboat.xyz/

## 语言

本系列提供韩语原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，如果浏览器语言是受支持的语言，会切换到对应语言版本。通过译文地址访问时则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## 做了什么

训练时，每个隐藏神经元抛一次硬币，约一半被关掉（p = 0.5），存活的神经元乘以 2（逆 Dropout）。训练结束后全部开启。

用含噪声的 sin(3x) 12 个点，对同样的 1-64-1 tanh 网络训练两次。一次普通训练，一次使用 Dropout，训练采用梯度下降 60,000 步，学习率 0.002。

| | 普通网络 | Dropout 网络 |
|---|---:|---:|
| 99 个新点的误差（最终） | 0.135 | 0.045 |
| 新点误差（100 步） | 0.026 | 0.055 |
| 训练点误差（最终） | 0.000 | 0.069 |
| 前 8 个神经元的输出权重占比 | 47 % | 33 % |

Dropout 网络在新点上的误差小 3 倍。代价是训练点的记忆没有那么多。

## 页面结构（10 个段落，35 句台词）

1. 开场 · 2. 每一步抛硬币 · 3. 普通网络的过拟合 · 4. 无法依赖邻居 · 5. 小型测试 · 6. 训练后：取平均 · 7. Hinton et al., 2012 · 8. 代码：掩码与 ×2 · 9. 结果：误差小 3 倍 · 10. 小结

所有场景都用 Canvas 绘制。小网络曲线和平均曲线由训练完成的权重直接在页面中计算。

## 文件夹

| 路径 | 内容 |
|---|---|
| `index.html` | 完成版页面（单文件，无外部请求） |
| `data/dropout_run.json` | 实验记录：误差曲线、80 条快照曲线、最终权重、前 60 步掩码 |
| `data/haru_lines.json` | Haru 的台词（用于画面） |
| `data/haru_sprites.json` | Haru 表情 7 张（WebP, 216px） |
| `tools/experiment.py` | 实验复现（numpy，种子 51） |
| `tools/haru_sprites.py` | 从角色包生成表情图 |
| `tools/build_page.py` | `page_template.html` + 数据 → `index.html` |

重新生成（在仓库根目录执行）：

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## 出处

- 实验构思与 16 行代码来自“Machine Learning from Scratch, part 51: dropout”短片。未使用原视频画面和声音，而是用相同种子重新运行代码，并据此重绘场景。
- Dropout 原论文：Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012)。
- Haru 形象：[fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) 角色包。使用的表情为 E07 讲解、E01 开心、E08 指引、E04 惊讶、E09 思考、E12 鼓励、E10 确认。

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="ja"></a>

# ハルの実験室：ニューロンのドロップアウト

**AHNBOAT LAB · ハルの3次元実験室 · EP.01** — ラブタウン2階の実験室の実験台 (12, 0, 12)：https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

実験助手のハルが、ドロップアウトの実験を直接再び回し、数字と図で説明します。

- ページ：https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html
- 研究室ホーム：https://www.ahnboat.xyz/

## 言語

このシリーズは韓国語の原本と、外国語版6つで見られます。

- 選び方：画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移動します。翻訳版のアドレスから入ったときはそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## 何をするのか

学習時、隠れ層のニューロンごとにコインを投げて約半分を消し（p = 0.5）、残ったニューロンには2を掛けます（逆ドロップアウト）。学習が終わるとすべてオンにします。

同じ 1-64-1 tanh ネットワークを、ノイズの混じった sin(3x) の点 12 個で 2 回学習させました。1 回は通常どおり、もう 1 回はドロップアウトを使って学習し、学習は勾配降下法 60,000 ステップ、学習率 0.002 です。

| | 通常のネットワーク | ドロップアウトのネットワーク |
|---|---:|---:|
| 新しい点99個の誤差（最終） | 0.135 | 0.045 |
| 新しい点の誤差（100ステップ） | 0.026 | 0.055 |
| 学習点の誤差（最終） | 0.000 | 0.069 |
| 上位8個のニューロンの出力重みの割合 | 47 % | 33 % |

ドロップアウトのネットワークは、新しい点の誤差が3倍小さいです。その代わり、学習点はあまり丸暗記しません。

## ページ構成（10パート、台詞35個）

1. イントロ · 2. 毎ステップのコイン投げ · 3. 通常のネットワークの過学習 · 4. 隣人に頼れない · 5. 小さなテスト · 6. 学習後：平均 · 7. Hinton et al., 2012 · 8. コード：マスクと×2 · 9. 結果：3倍小さい誤差 · 10. まとめ

場面はすべてキャンバスで描いています。小さなネットワークの曲線と平均の曲線は、学習済みの重みからページ内で直接計算します。

## フォルダ

| パス | 内容 |
|---|---|
| `index.html` | 完成ページ（1ファイル、外部リクエストなし） |
| `data/dropout_run.json` | 実験記録：誤差曲線、スナップショット曲線80本、最終の重み、最初の60ステップのマスク |
| `data/haru_lines.json` | ハルの台詞（画面用） |
| `data/haru_sprites.json` | ハルの表情7枚（WebP、216px） |
| `tools/experiment.py` | 実験の再現（numpy、シード51） |
| `tools/haru_sprites.py` | キャラクターパックから表情の絵を作る |
| `tools/build_page.py` | `page_template.html` + データ → `index.html` |

作り直す（リポジトリの一番上のフォルダで）：

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## 出典

- 実験のアイデアと16行のコード：“Machine Learning from Scratch, part 51: dropout” のリール。元の動画と音声は使わず、コードを同じシードで再び回した結果から場面を新しく描きました。
- ドロップアウトの原論文：Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- ハルの絵：[fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) キャラクターパック。使った表情は E07 説明、E01 喜び、E08 案内、E04 驚き、E09 思考、E12 応援、E10 確認です。

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="uz"></a>

# Haru laboratoriyasi: neyronlar uchun dropout

**AHNBOAT LAB · Haru uch oʻlchamli laboratoriyasi · EP.01** — lab shahar 2-qavat tajriba xonasidagi stol (12, 0, 12): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Tajriba yordamchisi Haru dropout tajribasini oʻzi qaytadan ishga tushirib, raqamlar va rasmlar bilan tushuntiradi.

- Sahifa: https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html
- Laboratoriya uy sahifasi: https://www.ahnboat.xyz/

## Til

Bu seriyani koreys asl nusxasi va 6 ta tarjima tilida koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manziliga kirsangiz, u oʻz holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## Nima qilinadi

Oʻqish paytida har bir yashirin neyron uchun tanga tashlanib, taxminan yarmi oʻchiriladi (p = 0.5), qolganlariga esa 2 koʻpaytiriladi (teskari dropout). Oʻqitish tugagach hammasi yoqiladi.

Xuddi shu 1-64-1 tanh tarmoq shovqinli sin(3x) ning 12 ta nuqtasi bilan ikki marta oʻqitildi. Bir marta oddiy, bir marta dropout bilan; oʻqitish gradiyent tushish boʻyicha 60 000 qadam, oʻrganish tezligi 0.002.

| | Oddiy tarmoq | Dropout tarmoq |
|---|---:|---:|
| 99 ta yangi nuqta xatosi (yakuniy) | 0.135 | 0.045 |
| Yangi nuqta xatosi (100-qadam) | 0.026 | 0.055 |
| Oʻquv nuqtalari xatosi (yakuniy) | 0.000 | 0.069 |
| Yuqori 8 ta neyronning chiqish vazni ulushi | 47 % | 33 % |

Dropout tarmoqning yangi nuqta xatosi 3 marta kichik. Evaziga oʻquv nuqtalarini kamroq yodlaydi.

## Sahifa tuzilishi (10 qism, 35 replika)

1. Kirish · 2. Har qadamda tanga tashlash · 3. Oddiy tarmoqning haddan tashqari moslashishi · 4. Qoʻshnilarga tayanib boʻlmaydi · 5. Kichik sinovlar · 6. Oʻqitishdan keyin: oʻrtacha · 7. Hinton et al., 2012 · 8. Kod: maska va ×2 · 9. Natija: 3 marta kichik xato · 10. Xulosa

Barcha sahnalar kanvasda chiziladi. Kichik tarmoq va oʻrtacha egri chiziqlar oʻrgatilgan vaznlar bilan sahifaning oʻzida hisoblanadi.

## Papka

| Yoʻl | Mazmun |
|---|---|
| `index.html` | Tayyor sahifa (bitta fayl, tashqi soʻrovlarsiz) |
| `data/dropout_run.json` | Tajriba yozuvlari: xato egri chiziqlari, 80 ta oniy egri chiziq, yakuniy vaznlar, birinchi 60 qadam maskalari |
| `data/haru_lines.json` | Harуning replikalari (ekran uchun) |
| `data/haru_sprites.json` | Haru ifodalari 7 ta rasm (WebP, 216px) |
| `tools/experiment.py` | Tajribani takrorlash (numpy, urugʻ 51) |
| `tools/haru_sprites.py` | Xarakter toʻplamidan ifoda rasmlarini yaratish |
| `tools/build_page.py` | `page_template.html` + maʼlumotlar → `index.html` |

Qaytadan yaratish (repozitoriya ildiz papkasidan):

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## Manba

- Tajriba gʻoyasi va 16 qatorli kod: “Machine Learning from Scratch, part 51: dropout” rolik. Asl video va ovoz ishlatilmagan; kod bir xil urugʻ bilan qayta ishga tushirilib, sahnalar yangidan chizilgan.
- Dropout asl maqolasi: Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- Haru rasmi: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) xarakter toʻplami. Ishlatilgan ifodalar: E07 tushuntirish, E01 quvonch, E08 yoʻl-yoʻriq, E04 hayrat, E09 oʻylash, E12 qoʻllab-quvvatlash, E10 tasdiq.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="ru"></a>

# Лаборатория Хару: Дропаут нейронов

**AHNBOAT LAB · 3D-лаборатория ассистента Хару · EP.01** — экспериментальный стол (12, 0, 12) во 2-м этаже лаборатории LabTown: https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Ассистент Хару снова запускает эксперимент с дропаутом и объясняет его через цифры и графики.

- Страница: https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html
- Домашняя страница лаборатории: https://www.ahnboat.xyz/

## Язык

Этот цикл доступен на исходном корейском и на 6 переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, откроется языковая версия. Если вы зашли по адресу перевода, откроется он.
- Чтобы открыть нужный язык сразу, добавьте в конец адреса, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## Что делает

При обучении каждому скрытому нейрону бросается монета: примерно половина выключается (p = 0.5), выжившим умножается на 2 (inverted dropout). После обучения все включаются.

Ту же сеть 1-64-1 tanh обучили дважды на 12 точках sin(3x) с шумом: один раз без дропаута, один раз с дропаутом. Обучение — градиентный спуск, 60 000 шагов, скорость обучения 0.002.

| | Обычная сеть | Сеть с дропаутом |
|---|---:|---:|
| Ошибка на 99 новых точках (итог) | 0.135 | 0.045 |
| Ошибка на новых точках (100 шаг) | 0.026 | 0.055 |
| Ошибка на точках обучения (итог) | 0.000 | 0.069 |
| Доля топ-8 нейронов в выходных весах | 47 % | 33 % |

Ошибка сети с дропаутом на новых точках втрое меньше. Зато на точках обучения она меньше заучивает.

## Структура страницы (10 частей, 35 реплик)

1. Вступление · 2. Бросок монеты на каждом шаге · 3. Переобучение обычной сети · 4. Нельзя опереться на соседей · 5. Маленькие эксперименты · 6. После обучения: среднее · 7. Hinton et al., 2012 · 8. Код: маска и ×2 · 9. Результат: ошибка в 3 раза меньше · 10. Итог

Все сцены рисуются на canvas. Кривые малых сетей и кривая среднего вычисляются на странице прямо по обученным весам.

## Папка

| Путь | Содержание |
|---|---|
| `index.html` | Готовая страница (один файл, без внешних запросов) |
| `data/dropout_run.json` | Журнал эксперимента: кривые ошибок, 80 кривых снимков, итоговые веса, маски первых 60 шагов |
| `data/haru_lines.json` | Реплики Хару (для экрана) |
| `data/haru_sprites.json` | 7 выражений Хару (WebP, 216 px) |
| `tools/experiment.py` | Воспроизведение эксперимента (numpy, seed 51) |
| `tools/haru_sprites.py` | Создание рисунков выражений из набора персонажа |
| `tools/build_page.py` | `page_template.html` + данные → `index.html` |

Пересборка (из корневой папки репозитория):

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## Источник

- Идея эксперимента и 16 строк кода: ролик «Machine Learning from Scratch, part 51: dropout». Исходное видео и звук не использовались — сцена перерисована по результатам повторного запуска кода с тем же seed.
- Оригинальная статья о дропауте: Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- Рисунки Хару: набор персонажа [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/). Использованные выражения: E07 объяснение, E01 радость, E08 пояснение, E04 удивление, E09 раздумье, E12 поддержка, E10 подтверждение.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="vi"></a>

# Phòng thí nghiệm của Haru: Dropout trong neuron

**AHNBOAT LAB · Phòng thí nghiệm 3D của trợ lý Haru · EP.01** — Bàn thí nghiệm (12, 0, 12) ở phòng thí nghiệm tầng 2 của Lab Town: https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Trợ lý thí nghiệm Haru chạy lại thí nghiệm dropout và giải thích bằng số liệu và hình vẽ.

- Trang: https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html
- Trang chủ phòng nghiên cứu: https://www.ahnboat.xyz/

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: dùng ô 🌐 Ngôn ngữ trên thanh menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trong trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tên tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## Làm gì

Khi học, mỗi neuron ẩn tung đồng xu để tắt khoảng một nửa (p = 0,5), và neuron sống sót được nhân với 2 (dropout ngược). Học xong thì bật lại tất cả.

Cùng một mạng tanh 1-64-1 được huấn luyện hai lần trên 12 điểm sin(3x) có lẫn nhiễu. Một lần huấn luyện bình thường, một lần dùng dropout; việc huấn luyện dùng hạ gradient 60,000 bước, tốc độ học 0.002.

| | Mạng thường | Mạng dropout |
|---|---:|---:|
| Lỗi trên 99 điểm mới (cuối) | 0.135 | 0.045 |
| Lỗi điểm mới (100 bước) | 0.026 | 0.055 |
| Lỗi trên điểm học (cuối) | 0.000 | 0.069 |
| Tỷ lệ trọng số đầu ra của 8 neuron hàng đầu | 47 % | 33 % |

Lỗi điểm mới của mạng dropout nhỏ hơn 3 lần. Đổi lại, nó thuộc lòng điểm học ít hơn.

## Cấu trúc trang (10 phần, 35 lời thoại)

1. Mở đầu · 2. Tung đồng xu ở mỗi bước · 3. Quá khớp ở mạng thường · 4. Không thể dựa vào láng giềng · 5. Những bài thi nhỏ · 6. Sau khi học: trung bình · 7. Hinton et al., 2012 · 8. Mã: mặt nạ và ×2 · 9. Kết quả: lỗi nhỏ hơn 3 lần · 10. Tổng kết

Mọi cảnh đều được vẽ bằng canvas. Đường cong mạng nhỏ và đường trung bình được tính trực tiếp trên trang bằng trọng số đã học xong.

## Thư mục

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang hoàn chỉnh (một tệp, không yêu cầu bên ngoài) |
| `data/dropout_run.json` | Bản ghi thí nghiệm: đường cong lỗi, 80 đường cong ảnh chụp, trọng số cuối, mặt nạ 60 bước đầu |
| `data/haru_lines.json` | Lời thoại của Haru (cho màn hình) |
| `data/haru_sprites.json` | 7 biểu cảm của Haru (WebP, 216px) |
| `tools/experiment.py` | Chạy lại thí nghiệm (numpy, hạt giống 51) |
| `tools/haru_sprites.py` | Tạo hình biểu cảm từ bộ nhân vật |
| `tools/build_page.py` | `page_template.html` + dữ liệu → `index.html` |

Dựng lại (từ thư mục gốc của kho):

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## Nguồn

- Ý tưởng thí nghiệm và mã 16 dòng: video “Machine Learning from Scratch, part 51: dropout”. Không dùng video hay âm thanh gốc; cảnh được vẽ lại từ kết quả chạy lại mã với cùng hạt giống.
- Bài báo gốc về dropout: Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- Hình Haru: bộ nhân vật [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/). Các biểu cảm dùng là E07 giải thích, E01 vui, E08 hướng dẫn, E04 ngạc nhiên, E09 suy nghĩ, E12 cổ vũ, E10 xác nhận.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# ハルの実験室：ニューロンのドロップアウト

**AHNBOAT LAB · ハルの3次元実験室 · EP.01** — ラブタウン2階の実験室の実験台 (12, 0, 12)：https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

実験助手のハルが、ドロップアウトの実験を直接再び回し、数字と図で説明します。

- ページ：https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html
- 研究室ホーム：https://www.ahnboat.xyz/

## 言語

このシリーズは韓国語の原本と、外国語版6つで見られます。

- 選び方：画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移動します。翻訳版のアドレスから入ったときはそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## 何をするのか

学習時、隠れ層のニューロンごとにコインを投げて約半分を消し（p = 0.5）、残ったニューロンには2を掛けます（逆ドロップアウト）。学習が終わるとすべてオンにします。

同じ 1-64-1 tanh ネットワークを、ノイズの混じった sin(3x) の点 12 個で 2 回学習させました。1 回は通常どおり、もう 1 回はドロップアウトを使って学習し、学習は勾配降下法 60,000 ステップ、学習率 0.002 です。

| | 通常のネットワーク | ドロップアウトのネットワーク |
|---|---:|---:|
| 新しい点99個の誤差（最終） | 0.135 | 0.045 |
| 新しい点の誤差（100ステップ） | 0.026 | 0.055 |
| 学習点の誤差（最終） | 0.000 | 0.069 |
| 上位8個のニューロンの出力重みの割合 | 47 % | 33 % |

ドロップアウトのネットワークは、新しい点の誤差が3倍小さいです。その代わり、学習点はあまり丸暗記しません。

## ページ構成（10パート、台詞35個）

1. イントロ · 2. 毎ステップのコイン投げ · 3. 通常のネットワークの過学習 · 4. 隣人に頼れない · 5. 小さなテスト · 6. 学習後：平均 · 7. Hinton et al., 2012 · 8. コード：マスクと×2 · 9. 結果：3倍小さい誤差 · 10. まとめ

場面はすべてキャンバスで描いています。小さなネットワークの曲線と平均の曲線は、学習済みの重みからページ内で直接計算します。

## フォルダ

| パス | 内容 |
|---|---|
| `index.html` | 完成ページ（1ファイル、外部リクエストなし） |
| `data/dropout_run.json` | 実験記録：誤差曲線、スナップショット曲線80本、最終の重み、最初の60ステップのマスク |
| `data/haru_lines.json` | ハルの台詞（画面用） |
| `data/haru_sprites.json` | ハルの表情7枚（WebP、216px） |
| `tools/experiment.py` | 実験の再現（numpy、シード51） |
| `tools/haru_sprites.py` | キャラクターパックから表情の絵を作る |
| `tools/build_page.py` | `page_template.html` + データ → `index.html` |

作り直す（リポジトリの一番上のフォルダで）：

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## 出典

- 実験のアイデアと16行のコード：“Machine Learning from Scratch, part 51: dropout” のリール。元の動画と音声は使わず、コードを同じシードで再び回した結果から場面を新しく描きました。
- ドロップアウトの原論文：Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- ハルの絵：[fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) キャラクターパック。使った表情は E07 説明、E01 喜び、E08 案内、E04 驚き、E09 思考、E12 応援、E10 確認です。

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="en"></a>

# Haru's Lab: Neuron Dropout

**AHNBOAT LAB · Haru's 3D Lab · EP.01** — the experiment bench (12, 0, 12) in the 2nd-floor lab of Lab Town: https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Lab assistant Haru reruns the dropout experiment directly and explains it with numbers and charts.

- Page: https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html
- Lab home: https://www.ahnboat.xyz/

## Language

This series is available in the original Korean and six translated editions.

- How to choose: pick from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is a supported one, it moves you to that language edition. Opening a translated address opens it as-is.
- Append `?lang=en` (and so on) to the address to open that language directly.
- Language edition files use the form `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What it does

During training, a coin is thrown for each hidden neuron to switch off about half (p = 0.5), and survivors are multiplied by 2 (inverted dropout). When training ends, everything is switched on.

The same 1-64-1 tanh network was trained twice on 12 noisy sin(3x) points: once plainly, once with dropout. Training used 60,000 steps of gradient descent with learning rate 0.002.

| | Regular net | Dropout net |
|---|---:|---:|
| Error on 99 new points (final) | 0.135 | 0.045 |
| New-point error (100 steps) | 0.026 | 0.055 |
| Training-point error (final) | 0.000 | 0.069 |
| Share of output weights held by the top 8 neurons | 47 % | 33 % |

The dropout net's new-point error is 3× smaller. In exchange, it memorizes the training points less.

## Page structure (10 parts, 35 lines)

1. Intro · 2. Coin flips every step · 3. Overfitting in the regular net · 4. Cannot rely on neighbors · 5. Small tests · 6. After training: the average · 7. Hinton et al., 2012 · 8. Code: mask and ×2 · 9. Result: 3× smaller error · 10. Summary

All scenes are drawn on canvas. The small-network curves and the average curve are computed on the page directly from the trained weights.

## Folder

| Path | Content |
|---|---|
| `index.html` | Finished page (single file, no external requests) |
| `data/dropout_run.json` | Experiment records: error curves, 80 snapshot curves, final weights, mask for the first 60 steps |
| `data/haru_lines.json` | Haru's lines (for display) |
| `data/haru_sprites.json` | Haru's 7 expression images (WebP, 216px) |
| `tools/experiment.py` | Experiment replication (NumPy, seed 51) |
| `tools/haru_sprites.py` | Making expression images from the character pack |
| `tools/build_page.py` | `page_template.html` + data → `index.html` |

To rebuild (from the top folder of the repository):

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## Sources

- Experiment idea and 16-line code: the "Machine Learning from Scratch, part 51: dropout" reel. The original video and sound were not used; the scenes were redrawn from rerunning the code with the same seed.
- Original dropout paper: Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- Haru illustrations: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Expressions used: E07 explain, E01 joy, E08 guide, E04 surprise, E09 think, E12 cheer, E10 confirm.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="zh"></a>

# Haru 的实验室：神经元的 Dropout

**AHNBOAT LAB · Haru 的 3D 实验室 · EP.01** — Lab Town 二层实验室的实验台 (12, 0, 12)：https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

实验助手 Haru 亲自重新运行 Dropout 实验，并用数字和图像进行讲解。

- 页面：https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html
- 研究室主页：https://www.ahnboat.xyz/

## 语言

本系列提供韩语原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，如果浏览器语言是受支持的语言，会切换到对应语言版本。通过译文地址访问时则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## 做了什么

训练时，每个隐藏神经元抛一次硬币，约一半被关掉（p = 0.5），存活的神经元乘以 2（逆 Dropout）。训练结束后全部开启。

用含噪声的 sin(3x) 12 个点，对同样的 1-64-1 tanh 网络训练两次。一次普通训练，一次使用 Dropout，训练采用梯度下降 60,000 步，学习率 0.002。

| | 普通网络 | Dropout 网络 |
|---|---:|---:|
| 99 个新点的误差（最终） | 0.135 | 0.045 |
| 新点误差（100 步） | 0.026 | 0.055 |
| 训练点误差（最终） | 0.000 | 0.069 |
| 前 8 个神经元的输出权重占比 | 47 % | 33 % |

Dropout 网络在新点上的误差小 3 倍。代价是训练点的记忆没有那么多。

## 页面结构（10 个段落，35 句台词）

1. 开场 · 2. 每一步抛硬币 · 3. 普通网络的过拟合 · 4. 无法依赖邻居 · 5. 小型测试 · 6. 训练后：取平均 · 7. Hinton et al., 2012 · 8. 代码：掩码与 ×2 · 9. 结果：误差小 3 倍 · 10. 小结

所有场景都用 Canvas 绘制。小网络曲线和平均曲线由训练完成的权重直接在页面中计算。

## 文件夹

| 路径 | 内容 |
|---|---|
| `index.html` | 完成版页面（单文件，无外部请求） |
| `data/dropout_run.json` | 实验记录：误差曲线、80 条快照曲线、最终权重、前 60 步掩码 |
| `data/haru_lines.json` | Haru 的台词（用于画面） |
| `data/haru_sprites.json` | Haru 表情 7 张（WebP, 216px） |
| `tools/experiment.py` | 实验复现（numpy，种子 51） |
| `tools/haru_sprites.py` | 从角色包生成表情图 |
| `tools/build_page.py` | `page_template.html` + 数据 → `index.html` |

重新生成（在仓库根目录执行）：

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## 出处

- 实验构思与 16 行代码来自“Machine Learning from Scratch, part 51: dropout”短片。未使用原视频画面和声音，而是用相同种子重新运行代码，并据此重绘场景。
- Dropout 原论文：Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012)。
- Haru 形象：[fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) 角色包。使用的表情为 E07 讲解、E01 开心、E08 指引、E04 惊讶、E09 思考、E12 鼓励、E10 确认。

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="ja"></a>

# ハルの実験室：ニューロンのドロップアウト

**AHNBOAT LAB · ハルの3次元実験室 · EP.01** — ラブタウン2階の実験室の実験台 (12, 0, 12)：https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

実験助手のハルが、ドロップアウトの実験を直接再び回し、数字と図で説明します。

- ページ：https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html
- 研究室ホーム：https://www.ahnboat.xyz/

## 言語

このシリーズは韓国語の原本と、外国語版6つで見られます。

- 選び方：画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移動します。翻訳版のアドレスから入ったときはそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## 何をするのか

学習時、隠れ層のニューロンごとにコインを投げて約半分を消し（p = 0.5）、残ったニューロンには2を掛けます（逆ドロップアウト）。学習が終わるとすべてオンにします。

同じ 1-64-1 tanh ネットワークを、ノイズの混じった sin(3x) の点 12 個で 2 回学習させました。1 回は通常どおり、もう 1 回はドロップアウトを使って学習し、学習は勾配降下法 60,000 ステップ、学習率 0.002 です。

| | 通常のネットワーク | ドロップアウトのネットワーク |
|---|---:|---:|
| 新しい点99個の誤差（最終） | 0.135 | 0.045 |
| 新しい点の誤差（100ステップ） | 0.026 | 0.055 |
| 学習点の誤差（最終） | 0.000 | 0.069 |
| 上位8個のニューロンの出力重みの割合 | 47 % | 33 % |

ドロップアウトのネットワークは、新しい点の誤差が3倍小さいです。その代わり、学習点はあまり丸暗記しません。

## ページ構成（10パート、台詞35個）

1. イントロ · 2. 毎ステップのコイン投げ · 3. 通常のネットワークの過学習 · 4. 隣人に頼れない · 5. 小さなテスト · 6. 学習後：平均 · 7. Hinton et al., 2012 · 8. コード：マスクと×2 · 9. 結果：3倍小さい誤差 · 10. まとめ

場面はすべてキャンバスで描いています。小さなネットワークの曲線と平均の曲線は、学習済みの重みからページ内で直接計算します。

## フォルダ

| パス | 内容 |
|---|---|
| `index.html` | 完成ページ（1ファイル、外部リクエストなし） |
| `data/dropout_run.json` | 実験記録：誤差曲線、スナップショット曲線80本、最終の重み、最初の60ステップのマスク |
| `data/haru_lines.json` | ハルの台詞（画面用） |
| `data/haru_sprites.json` | ハルの表情7枚（WebP、216px） |
| `tools/experiment.py` | 実験の再現（numpy、シード51） |
| `tools/haru_sprites.py` | キャラクターパックから表情の絵を作る |
| `tools/build_page.py` | `page_template.html` + データ → `index.html` |

作り直す（リポジトリの一番上のフォルダで）：

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## 出典

- 実験のアイデアと16行のコード：“Machine Learning from Scratch, part 51: dropout” のリール。元の動画と音声は使わず、コードを同じシードで再び回した結果から場面を新しく描きました。
- ドロップアウトの原論文：Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- ハルの絵：[fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) キャラクターパック。使った表情は E07 説明、E01 喜び、E08 案内、E04 驚き、E09 思考、E12 応援、E10 確認です。

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="uz"></a>

# Haru laboratoriyasi: neyronlar uchun dropout

**AHNBOAT LAB · Haru uch oʻlchamli laboratoriyasi · EP.01** — lab shahar 2-qavat tajriba xonasidagi stol (12, 0, 12): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Tajriba yordamchisi Haru dropout tajribasini oʻzi qaytadan ishga tushirib, raqamlar va rasmlar bilan tushuntiradi.

- Sahifa: https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html
- Laboratoriya uy sahifasi: https://www.ahnboat.xyz/

## Til

Bu seriyani koreys asl nusxasi va 6 ta tarjima tilida koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manziliga kirsangiz, u oʻz holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## Nima qilinadi

Oʻqish paytida har bir yashirin neyron uchun tanga tashlanib, taxminan yarmi oʻchiriladi (p = 0.5), qolganlariga esa 2 koʻpaytiriladi (teskari dropout). Oʻqitish tugagach hammasi yoqiladi.

Xuddi shu 1-64-1 tanh tarmoq shovqinli sin(3x) ning 12 ta nuqtasi bilan ikki marta oʻqitildi. Bir marta oddiy, bir marta dropout bilan; oʻqitish gradiyent tushish boʻyicha 60 000 qadam, oʻrganish tezligi 0.002.

| | Oddiy tarmoq | Dropout tarmoq |
|---|---:|---:|
| 99 ta yangi nuqta xatosi (yakuniy) | 0.135 | 0.045 |
| Yangi nuqta xatosi (100-qadam) | 0.026 | 0.055 |
| Oʻquv nuqtalari xatosi (yakuniy) | 0.000 | 0.069 |
| Yuqori 8 ta neyronning chiqish vazni ulushi | 47 % | 33 % |

Dropout tarmoqning yangi nuqta xatosi 3 marta kichik. Evaziga oʻquv nuqtalarini kamroq yodlaydi.

## Sahifa tuzilishi (10 qism, 35 replika)

1. Kirish · 2. Har qadamda tanga tashlash · 3. Oddiy tarmoqning haddan tashqari moslashishi · 4. Qoʻshnilarga tayanib boʻlmaydi · 5. Kichik sinovlar · 6. Oʻqitishdan keyin: oʻrtacha · 7. Hinton et al., 2012 · 8. Kod: maska va ×2 · 9. Natija: 3 marta kichik xato · 10. Xulosa

Barcha sahnalar kanvasda chiziladi. Kichik tarmoq va oʻrtacha egri chiziqlar oʻrgatilgan vaznlar bilan sahifaning oʻzida hisoblanadi.

## Papka

| Yoʻl | Mazmun |
|---|---|
| `index.html` | Tayyor sahifa (bitta fayl, tashqi soʻrovlarsiz) |
| `data/dropout_run.json` | Tajriba yozuvlari: xato egri chiziqlari, 80 ta oniy egri chiziq, yakuniy vaznlar, birinchi 60 qadam maskalari |
| `data/haru_lines.json` | Harуning replikalari (ekran uchun) |
| `data/haru_sprites.json` | Haru ifodalari 7 ta rasm (WebP, 216px) |
| `tools/experiment.py` | Tajribani takrorlash (numpy, urugʻ 51) |
| `tools/haru_sprites.py` | Xarakter toʻplamidan ifoda rasmlarini yaratish |
| `tools/build_page.py` | `page_template.html` + maʼlumotlar → `index.html` |

Qaytadan yaratish (repozitoriya ildiz papkasidan):

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## Manba

- Tajriba gʻoyasi va 16 qatorli kod: “Machine Learning from Scratch, part 51: dropout” rolik. Asl video va ovoz ishlatilmagan; kod bir xil urugʻ bilan qayta ishga tushirilib, sahnalar yangidan chizilgan.
- Dropout asl maqolasi: Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- Haru rasmi: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) xarakter toʻplami. Ishlatilgan ifodalar: E07 tushuntirish, E01 quvonch, E08 yoʻl-yoʻriq, E04 hayrat, E09 oʻylash, E12 qoʻllab-quvvatlash, E10 tasdiq.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="ru"></a>

# Лаборатория Хару: Дропаут нейронов

**AHNBOAT LAB · 3D-лаборатория ассистента Хару · EP.01** — экспериментальный стол (12, 0, 12) во 2-м этаже лаборатории LabTown: https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Ассистент Хару снова запускает эксперимент с дропаутом и объясняет его через цифры и графики.

- Страница: https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html
- Домашняя страница лаборатории: https://www.ahnboat.xyz/

## Язык

Этот цикл доступен на исходном корейском и на 6 переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, откроется языковая версия. Если вы зашли по адресу перевода, откроется он.
- Чтобы открыть нужный язык сразу, добавьте в конец адреса, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## Что делает

При обучении каждому скрытому нейрону бросается монета: примерно половина выключается (p = 0.5), выжившим умножается на 2 (inverted dropout). После обучения все включаются.

Ту же сеть 1-64-1 tanh обучили дважды на 12 точках sin(3x) с шумом: один раз без дропаута, один раз с дропаутом. Обучение — градиентный спуск, 60 000 шагов, скорость обучения 0.002.

| | Обычная сеть | Сеть с дропаутом |
|---|---:|---:|
| Ошибка на 99 новых точках (итог) | 0.135 | 0.045 |
| Ошибка на новых точках (100 шаг) | 0.026 | 0.055 |
| Ошибка на точках обучения (итог) | 0.000 | 0.069 |
| Доля топ-8 нейронов в выходных весах | 47 % | 33 % |

Ошибка сети с дропаутом на новых точках втрое меньше. Зато на точках обучения она меньше заучивает.

## Структура страницы (10 частей, 35 реплик)

1. Вступление · 2. Бросок монеты на каждом шаге · 3. Переобучение обычной сети · 4. Нельзя опереться на соседей · 5. Маленькие эксперименты · 6. После обучения: среднее · 7. Hinton et al., 2012 · 8. Код: маска и ×2 · 9. Результат: ошибка в 3 раза меньше · 10. Итог

Все сцены рисуются на canvas. Кривые малых сетей и кривая среднего вычисляются на странице прямо по обученным весам.

## Папка

| Путь | Содержание |
|---|---|
| `index.html` | Готовая страница (один файл, без внешних запросов) |
| `data/dropout_run.json` | Журнал эксперимента: кривые ошибок, 80 кривых снимков, итоговые веса, маски первых 60 шагов |
| `data/haru_lines.json` | Реплики Хару (для экрана) |
| `data/haru_sprites.json` | 7 выражений Хару (WebP, 216 px) |
| `tools/experiment.py` | Воспроизведение эксперимента (numpy, seed 51) |
| `tools/haru_sprites.py` | Создание рисунков выражений из набора персонажа |
| `tools/build_page.py` | `page_template.html` + данные → `index.html` |

Пересборка (из корневой папки репозитория):

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## Источник

- Идея эксперимента и 16 строк кода: ролик «Machine Learning from Scratch, part 51: dropout». Исходное видео и звук не использовались — сцена перерисована по результатам повторного запуска кода с тем же seed.
- Оригинальная статья о дропауте: Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- Рисунки Хару: набор персонажа [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/). Использованные выражения: E07 объяснение, E01 радость, E08 пояснение, E04 удивление, E09 раздумье, E12 поддержка, E10 подтверждение.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="vi"></a>

# Phòng thí nghiệm của Haru: Dropout trong neuron

**AHNBOAT LAB · Phòng thí nghiệm 3D của trợ lý Haru · EP.01** — Bàn thí nghiệm (12, 0, 12) ở phòng thí nghiệm tầng 2 của Lab Town: https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Trợ lý thí nghiệm Haru chạy lại thí nghiệm dropout và giải thích bằng số liệu và hình vẽ.

- Trang: https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html
- Trang chủ phòng nghiên cứu: https://www.ahnboat.xyz/

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: dùng ô 🌐 Ngôn ngữ trên thanh menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trong trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tên tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## Làm gì

Khi học, mỗi neuron ẩn tung đồng xu để tắt khoảng một nửa (p = 0,5), và neuron sống sót được nhân với 2 (dropout ngược). Học xong thì bật lại tất cả.

Cùng một mạng tanh 1-64-1 được huấn luyện hai lần trên 12 điểm sin(3x) có lẫn nhiễu. Một lần huấn luyện bình thường, một lần dùng dropout; việc huấn luyện dùng hạ gradient 60,000 bước, tốc độ học 0.002.

| | Mạng thường | Mạng dropout |
|---|---:|---:|
| Lỗi trên 99 điểm mới (cuối) | 0.135 | 0.045 |
| Lỗi điểm mới (100 bước) | 0.026 | 0.055 |
| Lỗi trên điểm học (cuối) | 0.000 | 0.069 |
| Tỷ lệ trọng số đầu ra của 8 neuron hàng đầu | 47 % | 33 % |

Lỗi điểm mới của mạng dropout nhỏ hơn 3 lần. Đổi lại, nó thuộc lòng điểm học ít hơn.

## Cấu trúc trang (10 phần, 35 lời thoại)

1. Mở đầu · 2. Tung đồng xu ở mỗi bước · 3. Quá khớp ở mạng thường · 4. Không thể dựa vào láng giềng · 5. Những bài thi nhỏ · 6. Sau khi học: trung bình · 7. Hinton et al., 2012 · 8. Mã: mặt nạ và ×2 · 9. Kết quả: lỗi nhỏ hơn 3 lần · 10. Tổng kết

Mọi cảnh đều được vẽ bằng canvas. Đường cong mạng nhỏ và đường trung bình được tính trực tiếp trên trang bằng trọng số đã học xong.

## Thư mục

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang hoàn chỉnh (một tệp, không yêu cầu bên ngoài) |
| `data/dropout_run.json` | Bản ghi thí nghiệm: đường cong lỗi, 80 đường cong ảnh chụp, trọng số cuối, mặt nạ 60 bước đầu |
| `data/haru_lines.json` | Lời thoại của Haru (cho màn hình) |
| `data/haru_sprites.json` | 7 biểu cảm của Haru (WebP, 216px) |
| `tools/experiment.py` | Chạy lại thí nghiệm (numpy, hạt giống 51) |
| `tools/haru_sprites.py` | Tạo hình biểu cảm từ bộ nhân vật |
| `tools/build_page.py` | `page_template.html` + dữ liệu → `index.html` |

Dựng lại (từ thư mục gốc của kho):

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## Nguồn

- Ý tưởng thí nghiệm và mã 16 dòng: video “Machine Learning from Scratch, part 51: dropout”. Không dùng video hay âm thanh gốc; cảnh được vẽ lại từ kết quả chạy lại mã với cùng hạt giống.
- Bài báo gốc về dropout: Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- Hình Haru: bộ nhân vật [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/). Các biểu cảm dùng là E07 giải thích, E01 vui, E08 hướng dẫn, E04 ngạc nhiên, E09 suy nghĩ, E12 cổ vũ, E10 xác nhận.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Haru laboratoriyasi: neyronlar uchun dropout

**AHNBOAT LAB · Haru uch oʻlchamli laboratoriyasi · EP.01** — lab shahar 2-qavat tajriba xonasidagi stol (12, 0, 12): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Tajriba yordamchisi Haru dropout tajribasini oʻzi qaytadan ishga tushirib, raqamlar va rasmlar bilan tushuntiradi.

- Sahifa: https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html
- Laboratoriya uy sahifasi: https://www.ahnboat.xyz/

## Til

Bu seriyani koreys asl nusxasi va 6 ta tarjima tilida koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manziliga kirsangiz, u oʻz holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## Nima qilinadi

Oʻqish paytida har bir yashirin neyron uchun tanga tashlanib, taxminan yarmi oʻchiriladi (p = 0.5), qolganlariga esa 2 koʻpaytiriladi (teskari dropout). Oʻqitish tugagach hammasi yoqiladi.

Xuddi shu 1-64-1 tanh tarmoq shovqinli sin(3x) ning 12 ta nuqtasi bilan ikki marta oʻqitildi. Bir marta oddiy, bir marta dropout bilan; oʻqitish gradiyent tushish boʻyicha 60 000 qadam, oʻrganish tezligi 0.002.

| | Oddiy tarmoq | Dropout tarmoq |
|---|---:|---:|
| 99 ta yangi nuqta xatosi (yakuniy) | 0.135 | 0.045 |
| Yangi nuqta xatosi (100-qadam) | 0.026 | 0.055 |
| Oʻquv nuqtalari xatosi (yakuniy) | 0.000 | 0.069 |
| Yuqori 8 ta neyronning chiqish vazni ulushi | 47 % | 33 % |

Dropout tarmoqning yangi nuqta xatosi 3 marta kichik. Evaziga oʻquv nuqtalarini kamroq yodlaydi.

## Sahifa tuzilishi (10 qism, 35 replika)

1. Kirish · 2. Har qadamda tanga tashlash · 3. Oddiy tarmoqning haddan tashqari moslashishi · 4. Qoʻshnilarga tayanib boʻlmaydi · 5. Kichik sinovlar · 6. Oʻqitishdan keyin: oʻrtacha · 7. Hinton et al., 2012 · 8. Kod: maska va ×2 · 9. Natija: 3 marta kichik xato · 10. Xulosa

Barcha sahnalar kanvasda chiziladi. Kichik tarmoq va oʻrtacha egri chiziqlar oʻrgatilgan vaznlar bilan sahifaning oʻzida hisoblanadi.

## Papka

| Yoʻl | Mazmun |
|---|---|
| `index.html` | Tayyor sahifa (bitta fayl, tashqi soʻrovlarsiz) |
| `data/dropout_run.json` | Tajriba yozuvlari: xato egri chiziqlari, 80 ta oniy egri chiziq, yakuniy vaznlar, birinchi 60 qadam maskalari |
| `data/haru_lines.json` | Harуning replikalari (ekran uchun) |
| `data/haru_sprites.json` | Haru ifodalari 7 ta rasm (WebP, 216px) |
| `tools/experiment.py` | Tajribani takrorlash (numpy, urugʻ 51) |
| `tools/haru_sprites.py` | Xarakter toʻplamidan ifoda rasmlarini yaratish |
| `tools/build_page.py` | `page_template.html` + maʼlumotlar → `index.html` |

Qaytadan yaratish (repozitoriya ildiz papkasidan):

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## Manba

- Tajriba gʻoyasi va 16 qatorli kod: “Machine Learning from Scratch, part 51: dropout” rolik. Asl video va ovoz ishlatilmagan; kod bir xil urugʻ bilan qayta ishga tushirilib, sahnalar yangidan chizilgan.
- Dropout asl maqolasi: Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- Haru rasmi: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) xarakter toʻplami. Ishlatilgan ifodalar: E07 tushuntirish, E01 quvonch, E08 yoʻl-yoʻriq, E04 hayrat, E09 oʻylash, E12 qoʻllab-quvvatlash, E10 tasdiq.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="en"></a>

# Haru's Lab: Neuron Dropout

**AHNBOAT LAB · Haru's 3D Lab · EP.01** — the experiment bench (12, 0, 12) in the 2nd-floor lab of Lab Town: https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Lab assistant Haru reruns the dropout experiment directly and explains it with numbers and charts.

- Page: https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html
- Lab home: https://www.ahnboat.xyz/

## Language

This series is available in the original Korean and six translated editions.

- How to choose: pick from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is a supported one, it moves you to that language edition. Opening a translated address opens it as-is.
- Append `?lang=en` (and so on) to the address to open that language directly.
- Language edition files use the form `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What it does

During training, a coin is thrown for each hidden neuron to switch off about half (p = 0.5), and survivors are multiplied by 2 (inverted dropout). When training ends, everything is switched on.

The same 1-64-1 tanh network was trained twice on 12 noisy sin(3x) points: once plainly, once with dropout. Training used 60,000 steps of gradient descent with learning rate 0.002.

| | Regular net | Dropout net |
|---|---:|---:|
| Error on 99 new points (final) | 0.135 | 0.045 |
| New-point error (100 steps) | 0.026 | 0.055 |
| Training-point error (final) | 0.000 | 0.069 |
| Share of output weights held by the top 8 neurons | 47 % | 33 % |

The dropout net's new-point error is 3× smaller. In exchange, it memorizes the training points less.

## Page structure (10 parts, 35 lines)

1. Intro · 2. Coin flips every step · 3. Overfitting in the regular net · 4. Cannot rely on neighbors · 5. Small tests · 6. After training: the average · 7. Hinton et al., 2012 · 8. Code: mask and ×2 · 9. Result: 3× smaller error · 10. Summary

All scenes are drawn on canvas. The small-network curves and the average curve are computed on the page directly from the trained weights.

## Folder

| Path | Content |
|---|---|
| `index.html` | Finished page (single file, no external requests) |
| `data/dropout_run.json` | Experiment records: error curves, 80 snapshot curves, final weights, mask for the first 60 steps |
| `data/haru_lines.json` | Haru's lines (for display) |
| `data/haru_sprites.json` | Haru's 7 expression images (WebP, 216px) |
| `tools/experiment.py` | Experiment replication (NumPy, seed 51) |
| `tools/haru_sprites.py` | Making expression images from the character pack |
| `tools/build_page.py` | `page_template.html` + data → `index.html` |

To rebuild (from the top folder of the repository):

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## Sources

- Experiment idea and 16-line code: the "Machine Learning from Scratch, part 51: dropout" reel. The original video and sound were not used; the scenes were redrawn from rerunning the code with the same seed.
- Original dropout paper: Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- Haru illustrations: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Expressions used: E07 explain, E01 joy, E08 guide, E04 surprise, E09 think, E12 cheer, E10 confirm.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="zh"></a>

# Haru 的实验室：神经元的 Dropout

**AHNBOAT LAB · Haru 的 3D 实验室 · EP.01** — Lab Town 二层实验室的实验台 (12, 0, 12)：https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

实验助手 Haru 亲自重新运行 Dropout 实验，并用数字和图像进行讲解。

- 页面：https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html
- 研究室主页：https://www.ahnboat.xyz/

## 语言

本系列提供韩语原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，如果浏览器语言是受支持的语言，会切换到对应语言版本。通过译文地址访问时则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## 做了什么

训练时，每个隐藏神经元抛一次硬币，约一半被关掉（p = 0.5），存活的神经元乘以 2（逆 Dropout）。训练结束后全部开启。

用含噪声的 sin(3x) 12 个点，对同样的 1-64-1 tanh 网络训练两次。一次普通训练，一次使用 Dropout，训练采用梯度下降 60,000 步，学习率 0.002。

| | 普通网络 | Dropout 网络 |
|---|---:|---:|
| 99 个新点的误差（最终） | 0.135 | 0.045 |
| 新点误差（100 步） | 0.026 | 0.055 |
| 训练点误差（最终） | 0.000 | 0.069 |
| 前 8 个神经元的输出权重占比 | 47 % | 33 % |

Dropout 网络在新点上的误差小 3 倍。代价是训练点的记忆没有那么多。

## 页面结构（10 个段落，35 句台词）

1. 开场 · 2. 每一步抛硬币 · 3. 普通网络的过拟合 · 4. 无法依赖邻居 · 5. 小型测试 · 6. 训练后：取平均 · 7. Hinton et al., 2012 · 8. 代码：掩码与 ×2 · 9. 结果：误差小 3 倍 · 10. 小结

所有场景都用 Canvas 绘制。小网络曲线和平均曲线由训练完成的权重直接在页面中计算。

## 文件夹

| 路径 | 内容 |
|---|---|
| `index.html` | 完成版页面（单文件，无外部请求） |
| `data/dropout_run.json` | 实验记录：误差曲线、80 条快照曲线、最终权重、前 60 步掩码 |
| `data/haru_lines.json` | Haru 的台词（用于画面） |
| `data/haru_sprites.json` | Haru 表情 7 张（WebP, 216px） |
| `tools/experiment.py` | 实验复现（numpy，种子 51） |
| `tools/haru_sprites.py` | 从角色包生成表情图 |
| `tools/build_page.py` | `page_template.html` + 数据 → `index.html` |

重新生成（在仓库根目录执行）：

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## 出处

- 实验构思与 16 行代码来自“Machine Learning from Scratch, part 51: dropout”短片。未使用原视频画面和声音，而是用相同种子重新运行代码，并据此重绘场景。
- Dropout 原论文：Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012)。
- Haru 形象：[fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) 角色包。使用的表情为 E07 讲解、E01 开心、E08 指引、E04 惊讶、E09 思考、E12 鼓励、E10 确认。

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="ja"></a>

# ハルの実験室：ニューロンのドロップアウト

**AHNBOAT LAB · ハルの3次元実験室 · EP.01** — ラブタウン2階の実験室の実験台 (12, 0, 12)：https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

実験助手のハルが、ドロップアウトの実験を直接再び回し、数字と図で説明します。

- ページ：https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html
- 研究室ホーム：https://www.ahnboat.xyz/

## 言語

このシリーズは韓国語の原本と、外国語版6つで見られます。

- 選び方：画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移動します。翻訳版のアドレスから入ったときはそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## 何をするのか

学習時、隠れ層のニューロンごとにコインを投げて約半分を消し（p = 0.5）、残ったニューロンには2を掛けます（逆ドロップアウト）。学習が終わるとすべてオンにします。

同じ 1-64-1 tanh ネットワークを、ノイズの混じった sin(3x) の点 12 個で 2 回学習させました。1 回は通常どおり、もう 1 回はドロップアウトを使って学習し、学習は勾配降下法 60,000 ステップ、学習率 0.002 です。

| | 通常のネットワーク | ドロップアウトのネットワーク |
|---|---:|---:|
| 新しい点99個の誤差（最終） | 0.135 | 0.045 |
| 新しい点の誤差（100ステップ） | 0.026 | 0.055 |
| 学習点の誤差（最終） | 0.000 | 0.069 |
| 上位8個のニューロンの出力重みの割合 | 47 % | 33 % |

ドロップアウトのネットワークは、新しい点の誤差が3倍小さいです。その代わり、学習点はあまり丸暗記しません。

## ページ構成（10パート、台詞35個）

1. イントロ · 2. 毎ステップのコイン投げ · 3. 通常のネットワークの過学習 · 4. 隣人に頼れない · 5. 小さなテスト · 6. 学習後：平均 · 7. Hinton et al., 2012 · 8. コード：マスクと×2 · 9. 結果：3倍小さい誤差 · 10. まとめ

場面はすべてキャンバスで描いています。小さなネットワークの曲線と平均の曲線は、学習済みの重みからページ内で直接計算します。

## フォルダ

| パス | 内容 |
|---|---|
| `index.html` | 完成ページ（1ファイル、外部リクエストなし） |
| `data/dropout_run.json` | 実験記録：誤差曲線、スナップショット曲線80本、最終の重み、最初の60ステップのマスク |
| `data/haru_lines.json` | ハルの台詞（画面用） |
| `data/haru_sprites.json` | ハルの表情7枚（WebP、216px） |
| `tools/experiment.py` | 実験の再現（numpy、シード51） |
| `tools/haru_sprites.py` | キャラクターパックから表情の絵を作る |
| `tools/build_page.py` | `page_template.html` + データ → `index.html` |

作り直す（リポジトリの一番上のフォルダで）：

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## 出典

- 実験のアイデアと16行のコード：“Machine Learning from Scratch, part 51: dropout” のリール。元の動画と音声は使わず、コードを同じシードで再び回した結果から場面を新しく描きました。
- ドロップアウトの原論文：Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- ハルの絵：[fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) キャラクターパック。使った表情は E07 説明、E01 喜び、E08 案内、E04 驚き、E09 思考、E12 応援、E10 確認です。

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="uz"></a>

# Haru laboratoriyasi: neyronlar uchun dropout

**AHNBOAT LAB · Haru uch oʻlchamli laboratoriyasi · EP.01** — lab shahar 2-qavat tajriba xonasidagi stol (12, 0, 12): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Tajriba yordamchisi Haru dropout tajribasini oʻzi qaytadan ishga tushirib, raqamlar va rasmlar bilan tushuntiradi.

- Sahifa: https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html
- Laboratoriya uy sahifasi: https://www.ahnboat.xyz/

## Til

Bu seriyani koreys asl nusxasi va 6 ta tarjima tilida koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manziliga kirsangiz, u oʻz holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## Nima qilinadi

Oʻqish paytida har bir yashirin neyron uchun tanga tashlanib, taxminan yarmi oʻchiriladi (p = 0.5), qolganlariga esa 2 koʻpaytiriladi (teskari dropout). Oʻqitish tugagach hammasi yoqiladi.

Xuddi shu 1-64-1 tanh tarmoq shovqinli sin(3x) ning 12 ta nuqtasi bilan ikki marta oʻqitildi. Bir marta oddiy, bir marta dropout bilan; oʻqitish gradiyent tushish boʻyicha 60 000 qadam, oʻrganish tezligi 0.002.

| | Oddiy tarmoq | Dropout tarmoq |
|---|---:|---:|
| 99 ta yangi nuqta xatosi (yakuniy) | 0.135 | 0.045 |
| Yangi nuqta xatosi (100-qadam) | 0.026 | 0.055 |
| Oʻquv nuqtalari xatosi (yakuniy) | 0.000 | 0.069 |
| Yuqori 8 ta neyronning chiqish vazni ulushi | 47 % | 33 % |

Dropout tarmoqning yangi nuqta xatosi 3 marta kichik. Evaziga oʻquv nuqtalarini kamroq yodlaydi.

## Sahifa tuzilishi (10 qism, 35 replika)

1. Kirish · 2. Har qadamda tanga tashlash · 3. Oddiy tarmoqning haddan tashqari moslashishi · 4. Qoʻshnilarga tayanib boʻlmaydi · 5. Kichik sinovlar · 6. Oʻqitishdan keyin: oʻrtacha · 7. Hinton et al., 2012 · 8. Kod: maska va ×2 · 9. Natija: 3 marta kichik xato · 10. Xulosa

Barcha sahnalar kanvasda chiziladi. Kichik tarmoq va oʻrtacha egri chiziqlar oʻrgatilgan vaznlar bilan sahifaning oʻzida hisoblanadi.

## Papka

| Yoʻl | Mazmun |
|---|---|
| `index.html` | Tayyor sahifa (bitta fayl, tashqi soʻrovlarsiz) |
| `data/dropout_run.json` | Tajriba yozuvlari: xato egri chiziqlari, 80 ta oniy egri chiziq, yakuniy vaznlar, birinchi 60 qadam maskalari |
| `data/haru_lines.json` | Harуning replikalari (ekran uchun) |
| `data/haru_sprites.json` | Haru ifodalari 7 ta rasm (WebP, 216px) |
| `tools/experiment.py` | Tajribani takrorlash (numpy, urugʻ 51) |
| `tools/haru_sprites.py` | Xarakter toʻplamidan ifoda rasmlarini yaratish |
| `tools/build_page.py` | `page_template.html` + maʼlumotlar → `index.html` |

Qaytadan yaratish (repozitoriya ildiz papkasidan):

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## Manba

- Tajriba gʻoyasi va 16 qatorli kod: “Machine Learning from Scratch, part 51: dropout” rolik. Asl video va ovoz ishlatilmagan; kod bir xil urugʻ bilan qayta ishga tushirilib, sahnalar yangidan chizilgan.
- Dropout asl maqolasi: Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- Haru rasmi: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) xarakter toʻplami. Ishlatilgan ifodalar: E07 tushuntirish, E01 quvonch, E08 yoʻl-yoʻriq, E04 hayrat, E09 oʻylash, E12 qoʻllab-quvvatlash, E10 tasdiq.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="ru"></a>

# Лаборатория Хару: Дропаут нейронов

**AHNBOAT LAB · 3D-лаборатория ассистента Хару · EP.01** — экспериментальный стол (12, 0, 12) во 2-м этаже лаборатории LabTown: https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Ассистент Хару снова запускает эксперимент с дропаутом и объясняет его через цифры и графики.

- Страница: https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html
- Домашняя страница лаборатории: https://www.ahnboat.xyz/

## Язык

Этот цикл доступен на исходном корейском и на 6 переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, откроется языковая версия. Если вы зашли по адресу перевода, откроется он.
- Чтобы открыть нужный язык сразу, добавьте в конец адреса, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## Что делает

При обучении каждому скрытому нейрону бросается монета: примерно половина выключается (p = 0.5), выжившим умножается на 2 (inverted dropout). После обучения все включаются.

Ту же сеть 1-64-1 tanh обучили дважды на 12 точках sin(3x) с шумом: один раз без дропаута, один раз с дропаутом. Обучение — градиентный спуск, 60 000 шагов, скорость обучения 0.002.

| | Обычная сеть | Сеть с дропаутом |
|---|---:|---:|
| Ошибка на 99 новых точках (итог) | 0.135 | 0.045 |
| Ошибка на новых точках (100 шаг) | 0.026 | 0.055 |
| Ошибка на точках обучения (итог) | 0.000 | 0.069 |
| Доля топ-8 нейронов в выходных весах | 47 % | 33 % |

Ошибка сети с дропаутом на новых точках втрое меньше. Зато на точках обучения она меньше заучивает.

## Структура страницы (10 частей, 35 реплик)

1. Вступление · 2. Бросок монеты на каждом шаге · 3. Переобучение обычной сети · 4. Нельзя опереться на соседей · 5. Маленькие эксперименты · 6. После обучения: среднее · 7. Hinton et al., 2012 · 8. Код: маска и ×2 · 9. Результат: ошибка в 3 раза меньше · 10. Итог

Все сцены рисуются на canvas. Кривые малых сетей и кривая среднего вычисляются на странице прямо по обученным весам.

## Папка

| Путь | Содержание |
|---|---|
| `index.html` | Готовая страница (один файл, без внешних запросов) |
| `data/dropout_run.json` | Журнал эксперимента: кривые ошибок, 80 кривых снимков, итоговые веса, маски первых 60 шагов |
| `data/haru_lines.json` | Реплики Хару (для экрана) |
| `data/haru_sprites.json` | 7 выражений Хару (WebP, 216 px) |
| `tools/experiment.py` | Воспроизведение эксперимента (numpy, seed 51) |
| `tools/haru_sprites.py` | Создание рисунков выражений из набора персонажа |
| `tools/build_page.py` | `page_template.html` + данные → `index.html` |

Пересборка (из корневой папки репозитория):

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## Источник

- Идея эксперимента и 16 строк кода: ролик «Machine Learning from Scratch, part 51: dropout». Исходное видео и звук не использовались — сцена перерисована по результатам повторного запуска кода с тем же seed.
- Оригинальная статья о дропауте: Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- Рисунки Хару: набор персонажа [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/). Использованные выражения: E07 объяснение, E01 радость, E08 пояснение, E04 удивление, E09 раздумье, E12 поддержка, E10 подтверждение.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="vi"></a>

# Phòng thí nghiệm của Haru: Dropout trong neuron

**AHNBOAT LAB · Phòng thí nghiệm 3D của trợ lý Haru · EP.01** — Bàn thí nghiệm (12, 0, 12) ở phòng thí nghiệm tầng 2 của Lab Town: https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Trợ lý thí nghiệm Haru chạy lại thí nghiệm dropout và giải thích bằng số liệu và hình vẽ.

- Trang: https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html
- Trang chủ phòng nghiên cứu: https://www.ahnboat.xyz/

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: dùng ô 🌐 Ngôn ngữ trên thanh menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trong trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tên tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## Làm gì

Khi học, mỗi neuron ẩn tung đồng xu để tắt khoảng một nửa (p = 0,5), và neuron sống sót được nhân với 2 (dropout ngược). Học xong thì bật lại tất cả.

Cùng một mạng tanh 1-64-1 được huấn luyện hai lần trên 12 điểm sin(3x) có lẫn nhiễu. Một lần huấn luyện bình thường, một lần dùng dropout; việc huấn luyện dùng hạ gradient 60,000 bước, tốc độ học 0.002.

| | Mạng thường | Mạng dropout |
|---|---:|---:|
| Lỗi trên 99 điểm mới (cuối) | 0.135 | 0.045 |
| Lỗi điểm mới (100 bước) | 0.026 | 0.055 |
| Lỗi trên điểm học (cuối) | 0.000 | 0.069 |
| Tỷ lệ trọng số đầu ra của 8 neuron hàng đầu | 47 % | 33 % |

Lỗi điểm mới của mạng dropout nhỏ hơn 3 lần. Đổi lại, nó thuộc lòng điểm học ít hơn.

## Cấu trúc trang (10 phần, 35 lời thoại)

1. Mở đầu · 2. Tung đồng xu ở mỗi bước · 3. Quá khớp ở mạng thường · 4. Không thể dựa vào láng giềng · 5. Những bài thi nhỏ · 6. Sau khi học: trung bình · 7. Hinton et al., 2012 · 8. Mã: mặt nạ và ×2 · 9. Kết quả: lỗi nhỏ hơn 3 lần · 10. Tổng kết

Mọi cảnh đều được vẽ bằng canvas. Đường cong mạng nhỏ và đường trung bình được tính trực tiếp trên trang bằng trọng số đã học xong.

## Thư mục

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang hoàn chỉnh (một tệp, không yêu cầu bên ngoài) |
| `data/dropout_run.json` | Bản ghi thí nghiệm: đường cong lỗi, 80 đường cong ảnh chụp, trọng số cuối, mặt nạ 60 bước đầu |
| `data/haru_lines.json` | Lời thoại của Haru (cho màn hình) |
| `data/haru_sprites.json` | 7 biểu cảm của Haru (WebP, 216px) |
| `tools/experiment.py` | Chạy lại thí nghiệm (numpy, hạt giống 51) |
| `tools/haru_sprites.py` | Tạo hình biểu cảm từ bộ nhân vật |
| `tools/build_page.py` | `page_template.html` + dữ liệu → `index.html` |

Dựng lại (từ thư mục gốc của kho):

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## Nguồn

- Ý tưởng thí nghiệm và mã 16 dòng: video “Machine Learning from Scratch, part 51: dropout”. Không dùng video hay âm thanh gốc; cảnh được vẽ lại từ kết quả chạy lại mã với cùng hạt giống.
- Bài báo gốc về dropout: Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- Hình Haru: bộ nhân vật [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/). Các biểu cảm dùng là E07 giải thích, E01 vui, E08 hướng dẫn, E04 ngạc nhiên, E09 suy nghĩ, E12 cổ vũ, E10 xác nhận.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Лаборатория Хару: Дропаут нейронов

**AHNBOAT LAB · 3D-лаборатория ассистента Хару · EP.01** — экспериментальный стол (12, 0, 12) во 2-м этаже лаборатории LabTown: https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Ассистент Хару снова запускает эксперимент с дропаутом и объясняет его через цифры и графики.

- Страница: https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html
- Домашняя страница лаборатории: https://www.ahnboat.xyz/

## Язык

Этот цикл доступен на исходном корейском и на 6 переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, откроется языковая версия. Если вы зашли по адресу перевода, откроется он.
- Чтобы открыть нужный язык сразу, добавьте в конец адреса, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## Что делает

При обучении каждому скрытому нейрону бросается монета: примерно половина выключается (p = 0.5), выжившим умножается на 2 (inverted dropout). После обучения все включаются.

Ту же сеть 1-64-1 tanh обучили дважды на 12 точках sin(3x) с шумом: один раз без дропаута, один раз с дропаутом. Обучение — градиентный спуск, 60 000 шагов, скорость обучения 0.002.

| | Обычная сеть | Сеть с дропаутом |
|---|---:|---:|
| Ошибка на 99 новых точках (итог) | 0.135 | 0.045 |
| Ошибка на новых точках (100 шаг) | 0.026 | 0.055 |
| Ошибка на точках обучения (итог) | 0.000 | 0.069 |
| Доля топ-8 нейронов в выходных весах | 47 % | 33 % |

Ошибка сети с дропаутом на новых точках втрое меньше. Зато на точках обучения она меньше заучивает.

## Структура страницы (10 частей, 35 реплик)

1. Вступление · 2. Бросок монеты на каждом шаге · 3. Переобучение обычной сети · 4. Нельзя опереться на соседей · 5. Маленькие эксперименты · 6. После обучения: среднее · 7. Hinton et al., 2012 · 8. Код: маска и ×2 · 9. Результат: ошибка в 3 раза меньше · 10. Итог

Все сцены рисуются на canvas. Кривые малых сетей и кривая среднего вычисляются на странице прямо по обученным весам.

## Папка

| Путь | Содержание |
|---|---|
| `index.html` | Готовая страница (один файл, без внешних запросов) |
| `data/dropout_run.json` | Журнал эксперимента: кривые ошибок, 80 кривых снимков, итоговые веса, маски первых 60 шагов |
| `data/haru_lines.json` | Реплики Хару (для экрана) |
| `data/haru_sprites.json` | 7 выражений Хару (WebP, 216 px) |
| `tools/experiment.py` | Воспроизведение эксперимента (numpy, seed 51) |
| `tools/haru_sprites.py` | Создание рисунков выражений из набора персонажа |
| `tools/build_page.py` | `page_template.html` + данные → `index.html` |

Пересборка (из корневой папки репозитория):

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## Источник

- Идея эксперимента и 16 строк кода: ролик «Machine Learning from Scratch, part 51: dropout». Исходное видео и звук не использовались — сцена перерисована по результатам повторного запуска кода с тем же seed.
- Оригинальная статья о дропауте: Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- Рисунки Хару: набор персонажа [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/). Использованные выражения: E07 объяснение, E01 радость, E08 пояснение, E04 удивление, E09 раздумье, E12 поддержка, E10 подтверждение.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="en"></a>

# Haru's Lab: Neuron Dropout

**AHNBOAT LAB · Haru's 3D Lab · EP.01** — the experiment bench (12, 0, 12) in the 2nd-floor lab of Lab Town: https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Lab assistant Haru reruns the dropout experiment directly and explains it with numbers and charts.

- Page: https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html
- Lab home: https://www.ahnboat.xyz/

## Language

This series is available in the original Korean and six translated editions.

- How to choose: pick from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is a supported one, it moves you to that language edition. Opening a translated address opens it as-is.
- Append `?lang=en` (and so on) to the address to open that language directly.
- Language edition files use the form `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What it does

During training, a coin is thrown for each hidden neuron to switch off about half (p = 0.5), and survivors are multiplied by 2 (inverted dropout). When training ends, everything is switched on.

The same 1-64-1 tanh network was trained twice on 12 noisy sin(3x) points: once plainly, once with dropout. Training used 60,000 steps of gradient descent with learning rate 0.002.

| | Regular net | Dropout net |
|---|---:|---:|
| Error on 99 new points (final) | 0.135 | 0.045 |
| New-point error (100 steps) | 0.026 | 0.055 |
| Training-point error (final) | 0.000 | 0.069 |
| Share of output weights held by the top 8 neurons | 47 % | 33 % |

The dropout net's new-point error is 3× smaller. In exchange, it memorizes the training points less.

## Page structure (10 parts, 35 lines)

1. Intro · 2. Coin flips every step · 3. Overfitting in the regular net · 4. Cannot rely on neighbors · 5. Small tests · 6. After training: the average · 7. Hinton et al., 2012 · 8. Code: mask and ×2 · 9. Result: 3× smaller error · 10. Summary

All scenes are drawn on canvas. The small-network curves and the average curve are computed on the page directly from the trained weights.

## Folder

| Path | Content |
|---|---|
| `index.html` | Finished page (single file, no external requests) |
| `data/dropout_run.json` | Experiment records: error curves, 80 snapshot curves, final weights, mask for the first 60 steps |
| `data/haru_lines.json` | Haru's lines (for display) |
| `data/haru_sprites.json` | Haru's 7 expression images (WebP, 216px) |
| `tools/experiment.py` | Experiment replication (NumPy, seed 51) |
| `tools/haru_sprites.py` | Making expression images from the character pack |
| `tools/build_page.py` | `page_template.html` + data → `index.html` |

To rebuild (from the top folder of the repository):

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## Sources

- Experiment idea and 16-line code: the "Machine Learning from Scratch, part 51: dropout" reel. The original video and sound were not used; the scenes were redrawn from rerunning the code with the same seed.
- Original dropout paper: Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- Haru illustrations: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Expressions used: E07 explain, E01 joy, E08 guide, E04 surprise, E09 think, E12 cheer, E10 confirm.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="zh"></a>

# Haru 的实验室：神经元的 Dropout

**AHNBOAT LAB · Haru 的 3D 实验室 · EP.01** — Lab Town 二层实验室的实验台 (12, 0, 12)：https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

实验助手 Haru 亲自重新运行 Dropout 实验，并用数字和图像进行讲解。

- 页面：https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html
- 研究室主页：https://www.ahnboat.xyz/

## 语言

本系列提供韩语原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，如果浏览器语言是受支持的语言，会切换到对应语言版本。通过译文地址访问时则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## 做了什么

训练时，每个隐藏神经元抛一次硬币，约一半被关掉（p = 0.5），存活的神经元乘以 2（逆 Dropout）。训练结束后全部开启。

用含噪声的 sin(3x) 12 个点，对同样的 1-64-1 tanh 网络训练两次。一次普通训练，一次使用 Dropout，训练采用梯度下降 60,000 步，学习率 0.002。

| | 普通网络 | Dropout 网络 |
|---|---:|---:|
| 99 个新点的误差（最终） | 0.135 | 0.045 |
| 新点误差（100 步） | 0.026 | 0.055 |
| 训练点误差（最终） | 0.000 | 0.069 |
| 前 8 个神经元的输出权重占比 | 47 % | 33 % |

Dropout 网络在新点上的误差小 3 倍。代价是训练点的记忆没有那么多。

## 页面结构（10 个段落，35 句台词）

1. 开场 · 2. 每一步抛硬币 · 3. 普通网络的过拟合 · 4. 无法依赖邻居 · 5. 小型测试 · 6. 训练后：取平均 · 7. Hinton et al., 2012 · 8. 代码：掩码与 ×2 · 9. 结果：误差小 3 倍 · 10. 小结

所有场景都用 Canvas 绘制。小网络曲线和平均曲线由训练完成的权重直接在页面中计算。

## 文件夹

| 路径 | 内容 |
|---|---|
| `index.html` | 完成版页面（单文件，无外部请求） |
| `data/dropout_run.json` | 实验记录：误差曲线、80 条快照曲线、最终权重、前 60 步掩码 |
| `data/haru_lines.json` | Haru 的台词（用于画面） |
| `data/haru_sprites.json` | Haru 表情 7 张（WebP, 216px） |
| `tools/experiment.py` | 实验复现（numpy，种子 51） |
| `tools/haru_sprites.py` | 从角色包生成表情图 |
| `tools/build_page.py` | `page_template.html` + 数据 → `index.html` |

重新生成（在仓库根目录执行）：

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## 出处

- 实验构思与 16 行代码来自“Machine Learning from Scratch, part 51: dropout”短片。未使用原视频画面和声音，而是用相同种子重新运行代码，并据此重绘场景。
- Dropout 原论文：Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012)。
- Haru 形象：[fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) 角色包。使用的表情为 E07 讲解、E01 开心、E08 指引、E04 惊讶、E09 思考、E12 鼓励、E10 确认。

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="ja"></a>

# ハルの実験室：ニューロンのドロップアウト

**AHNBOAT LAB · ハルの3次元実験室 · EP.01** — ラブタウン2階の実験室の実験台 (12, 0, 12)：https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

実験助手のハルが、ドロップアウトの実験を直接再び回し、数字と図で説明します。

- ページ：https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html
- 研究室ホーム：https://www.ahnboat.xyz/

## 言語

このシリーズは韓国語の原本と、外国語版6つで見られます。

- 選び方：画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移動します。翻訳版のアドレスから入ったときはそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## 何をするのか

学習時、隠れ層のニューロンごとにコインを投げて約半分を消し（p = 0.5）、残ったニューロンには2を掛けます（逆ドロップアウト）。学習が終わるとすべてオンにします。

同じ 1-64-1 tanh ネットワークを、ノイズの混じった sin(3x) の点 12 個で 2 回学習させました。1 回は通常どおり、もう 1 回はドロップアウトを使って学習し、学習は勾配降下法 60,000 ステップ、学習率 0.002 です。

| | 通常のネットワーク | ドロップアウトのネットワーク |
|---|---:|---:|
| 新しい点99個の誤差（最終） | 0.135 | 0.045 |
| 新しい点の誤差（100ステップ） | 0.026 | 0.055 |
| 学習点の誤差（最終） | 0.000 | 0.069 |
| 上位8個のニューロンの出力重みの割合 | 47 % | 33 % |

ドロップアウトのネットワークは、新しい点の誤差が3倍小さいです。その代わり、学習点はあまり丸暗記しません。

## ページ構成（10パート、台詞35個）

1. イントロ · 2. 毎ステップのコイン投げ · 3. 通常のネットワークの過学習 · 4. 隣人に頼れない · 5. 小さなテスト · 6. 学習後：平均 · 7. Hinton et al., 2012 · 8. コード：マスクと×2 · 9. 結果：3倍小さい誤差 · 10. まとめ

場面はすべてキャンバスで描いています。小さなネットワークの曲線と平均の曲線は、学習済みの重みからページ内で直接計算します。

## フォルダ

| パス | 内容 |
|---|---|
| `index.html` | 完成ページ（1ファイル、外部リクエストなし） |
| `data/dropout_run.json` | 実験記録：誤差曲線、スナップショット曲線80本、最終の重み、最初の60ステップのマスク |
| `data/haru_lines.json` | ハルの台詞（画面用） |
| `data/haru_sprites.json` | ハルの表情7枚（WebP、216px） |
| `tools/experiment.py` | 実験の再現（numpy、シード51） |
| `tools/haru_sprites.py` | キャラクターパックから表情の絵を作る |
| `tools/build_page.py` | `page_template.html` + データ → `index.html` |

作り直す（リポジトリの一番上のフォルダで）：

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## 出典

- 実験のアイデアと16行のコード：“Machine Learning from Scratch, part 51: dropout” のリール。元の動画と音声は使わず、コードを同じシードで再び回した結果から場面を新しく描きました。
- ドロップアウトの原論文：Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- ハルの絵：[fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) キャラクターパック。使った表情は E07 説明、E01 喜び、E08 案内、E04 驚き、E09 思考、E12 応援、E10 確認です。

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="uz"></a>

# Haru laboratoriyasi: neyronlar uchun dropout

**AHNBOAT LAB · Haru uch oʻlchamli laboratoriyasi · EP.01** — lab shahar 2-qavat tajriba xonasidagi stol (12, 0, 12): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Tajriba yordamchisi Haru dropout tajribasini oʻzi qaytadan ishga tushirib, raqamlar va rasmlar bilan tushuntiradi.

- Sahifa: https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html
- Laboratoriya uy sahifasi: https://www.ahnboat.xyz/

## Til

Bu seriyani koreys asl nusxasi va 6 ta tarjima tilida koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manziliga kirsangiz, u oʻz holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## Nima qilinadi

Oʻqish paytida har bir yashirin neyron uchun tanga tashlanib, taxminan yarmi oʻchiriladi (p = 0.5), qolganlariga esa 2 koʻpaytiriladi (teskari dropout). Oʻqitish tugagach hammasi yoqiladi.

Xuddi shu 1-64-1 tanh tarmoq shovqinli sin(3x) ning 12 ta nuqtasi bilan ikki marta oʻqitildi. Bir marta oddiy, bir marta dropout bilan; oʻqitish gradiyent tushish boʻyicha 60 000 qadam, oʻrganish tezligi 0.002.

| | Oddiy tarmoq | Dropout tarmoq |
|---|---:|---:|
| 99 ta yangi nuqta xatosi (yakuniy) | 0.135 | 0.045 |
| Yangi nuqta xatosi (100-qadam) | 0.026 | 0.055 |
| Oʻquv nuqtalari xatosi (yakuniy) | 0.000 | 0.069 |
| Yuqori 8 ta neyronning chiqish vazni ulushi | 47 % | 33 % |

Dropout tarmoqning yangi nuqta xatosi 3 marta kichik. Evaziga oʻquv nuqtalarini kamroq yodlaydi.

## Sahifa tuzilishi (10 qism, 35 replika)

1. Kirish · 2. Har qadamda tanga tashlash · 3. Oddiy tarmoqning haddan tashqari moslashishi · 4. Qoʻshnilarga tayanib boʻlmaydi · 5. Kichik sinovlar · 6. Oʻqitishdan keyin: oʻrtacha · 7. Hinton et al., 2012 · 8. Kod: maska va ×2 · 9. Natija: 3 marta kichik xato · 10. Xulosa

Barcha sahnalar kanvasda chiziladi. Kichik tarmoq va oʻrtacha egri chiziqlar oʻrgatilgan vaznlar bilan sahifaning oʻzida hisoblanadi.

## Papka

| Yoʻl | Mazmun |
|---|---|
| `index.html` | Tayyor sahifa (bitta fayl, tashqi soʻrovlarsiz) |
| `data/dropout_run.json` | Tajriba yozuvlari: xato egri chiziqlari, 80 ta oniy egri chiziq, yakuniy vaznlar, birinchi 60 qadam maskalari |
| `data/haru_lines.json` | Harуning replikalari (ekran uchun) |
| `data/haru_sprites.json` | Haru ifodalari 7 ta rasm (WebP, 216px) |
| `tools/experiment.py` | Tajribani takrorlash (numpy, urugʻ 51) |
| `tools/haru_sprites.py` | Xarakter toʻplamidan ifoda rasmlarini yaratish |
| `tools/build_page.py` | `page_template.html` + maʼlumotlar → `index.html` |

Qaytadan yaratish (repozitoriya ildiz papkasidan):

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## Manba

- Tajriba gʻoyasi va 16 qatorli kod: “Machine Learning from Scratch, part 51: dropout” rolik. Asl video va ovoz ishlatilmagan; kod bir xil urugʻ bilan qayta ishga tushirilib, sahnalar yangidan chizilgan.
- Dropout asl maqolasi: Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- Haru rasmi: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) xarakter toʻplami. Ishlatilgan ifodalar: E07 tushuntirish, E01 quvonch, E08 yoʻl-yoʻriq, E04 hayrat, E09 oʻylash, E12 qoʻllab-quvvatlash, E10 tasdiq.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="ru"></a>

# Лаборатория Хару: Дропаут нейронов

**AHNBOAT LAB · 3D-лаборатория ассистента Хару · EP.01** — экспериментальный стол (12, 0, 12) во 2-м этаже лаборатории LabTown: https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Ассистент Хару снова запускает эксперимент с дропаутом и объясняет его через цифры и графики.

- Страница: https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html
- Домашняя страница лаборатории: https://www.ahnboat.xyz/

## Язык

Этот цикл доступен на исходном корейском и на 6 переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, откроется языковая версия. Если вы зашли по адресу перевода, откроется он.
- Чтобы открыть нужный язык сразу, добавьте в конец адреса, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## Что делает

При обучении каждому скрытому нейрону бросается монета: примерно половина выключается (p = 0.5), выжившим умножается на 2 (inverted dropout). После обучения все включаются.

Ту же сеть 1-64-1 tanh обучили дважды на 12 точках sin(3x) с шумом: один раз без дропаута, один раз с дропаутом. Обучение — градиентный спуск, 60 000 шагов, скорость обучения 0.002.

| | Обычная сеть | Сеть с дропаутом |
|---|---:|---:|
| Ошибка на 99 новых точках (итог) | 0.135 | 0.045 |
| Ошибка на новых точках (100 шаг) | 0.026 | 0.055 |
| Ошибка на точках обучения (итог) | 0.000 | 0.069 |
| Доля топ-8 нейронов в выходных весах | 47 % | 33 % |

Ошибка сети с дропаутом на новых точках втрое меньше. Зато на точках обучения она меньше заучивает.

## Структура страницы (10 частей, 35 реплик)

1. Вступление · 2. Бросок монеты на каждом шаге · 3. Переобучение обычной сети · 4. Нельзя опереться на соседей · 5. Маленькие эксперименты · 6. После обучения: среднее · 7. Hinton et al., 2012 · 8. Код: маска и ×2 · 9. Результат: ошибка в 3 раза меньше · 10. Итог

Все сцены рисуются на canvas. Кривые малых сетей и кривая среднего вычисляются на странице прямо по обученным весам.

## Папка

| Путь | Содержание |
|---|---|
| `index.html` | Готовая страница (один файл, без внешних запросов) |
| `data/dropout_run.json` | Журнал эксперимента: кривые ошибок, 80 кривых снимков, итоговые веса, маски первых 60 шагов |
| `data/haru_lines.json` | Реплики Хару (для экрана) |
| `data/haru_sprites.json` | 7 выражений Хару (WebP, 216 px) |
| `tools/experiment.py` | Воспроизведение эксперимента (numpy, seed 51) |
| `tools/haru_sprites.py` | Создание рисунков выражений из набора персонажа |
| `tools/build_page.py` | `page_template.html` + данные → `index.html` |

Пересборка (из корневой папки репозитория):

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## Источник

- Идея эксперимента и 16 строк кода: ролик «Machine Learning from Scratch, part 51: dropout». Исходное видео и звук не использовались — сцена перерисована по результатам повторного запуска кода с тем же seed.
- Оригинальная статья о дропауте: Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- Рисунки Хару: набор персонажа [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/). Использованные выражения: E07 объяснение, E01 радость, E08 пояснение, E04 удивление, E09 раздумье, E12 поддержка, E10 подтверждение.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="vi"></a>

# Phòng thí nghiệm của Haru: Dropout trong neuron

**AHNBOAT LAB · Phòng thí nghiệm 3D của trợ lý Haru · EP.01** — Bàn thí nghiệm (12, 0, 12) ở phòng thí nghiệm tầng 2 của Lab Town: https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Trợ lý thí nghiệm Haru chạy lại thí nghiệm dropout và giải thích bằng số liệu và hình vẽ.

- Trang: https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html
- Trang chủ phòng nghiên cứu: https://www.ahnboat.xyz/

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: dùng ô 🌐 Ngôn ngữ trên thanh menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trong trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tên tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## Làm gì

Khi học, mỗi neuron ẩn tung đồng xu để tắt khoảng một nửa (p = 0,5), và neuron sống sót được nhân với 2 (dropout ngược). Học xong thì bật lại tất cả.

Cùng một mạng tanh 1-64-1 được huấn luyện hai lần trên 12 điểm sin(3x) có lẫn nhiễu. Một lần huấn luyện bình thường, một lần dùng dropout; việc huấn luyện dùng hạ gradient 60,000 bước, tốc độ học 0.002.

| | Mạng thường | Mạng dropout |
|---|---:|---:|
| Lỗi trên 99 điểm mới (cuối) | 0.135 | 0.045 |
| Lỗi điểm mới (100 bước) | 0.026 | 0.055 |
| Lỗi trên điểm học (cuối) | 0.000 | 0.069 |
| Tỷ lệ trọng số đầu ra của 8 neuron hàng đầu | 47 % | 33 % |

Lỗi điểm mới của mạng dropout nhỏ hơn 3 lần. Đổi lại, nó thuộc lòng điểm học ít hơn.

## Cấu trúc trang (10 phần, 35 lời thoại)

1. Mở đầu · 2. Tung đồng xu ở mỗi bước · 3. Quá khớp ở mạng thường · 4. Không thể dựa vào láng giềng · 5. Những bài thi nhỏ · 6. Sau khi học: trung bình · 7. Hinton et al., 2012 · 8. Mã: mặt nạ và ×2 · 9. Kết quả: lỗi nhỏ hơn 3 lần · 10. Tổng kết

Mọi cảnh đều được vẽ bằng canvas. Đường cong mạng nhỏ và đường trung bình được tính trực tiếp trên trang bằng trọng số đã học xong.

## Thư mục

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang hoàn chỉnh (một tệp, không yêu cầu bên ngoài) |
| `data/dropout_run.json` | Bản ghi thí nghiệm: đường cong lỗi, 80 đường cong ảnh chụp, trọng số cuối, mặt nạ 60 bước đầu |
| `data/haru_lines.json` | Lời thoại của Haru (cho màn hình) |
| `data/haru_sprites.json` | 7 biểu cảm của Haru (WebP, 216px) |
| `tools/experiment.py` | Chạy lại thí nghiệm (numpy, hạt giống 51) |
| `tools/haru_sprites.py` | Tạo hình biểu cảm từ bộ nhân vật |
| `tools/build_page.py` | `page_template.html` + dữ liệu → `index.html` |

Dựng lại (từ thư mục gốc của kho):

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## Nguồn

- Ý tưởng thí nghiệm và mã 16 dòng: video “Machine Learning from Scratch, part 51: dropout”. Không dùng video hay âm thanh gốc; cảnh được vẽ lại từ kết quả chạy lại mã với cùng hạt giống.
- Bài báo gốc về dropout: Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- Hình Haru: bộ nhân vật [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/). Các biểu cảm dùng là E07 giải thích, E01 vui, E08 hướng dẫn, E04 ngạc nhiên, E09 suy nghĩ, E12 cổ vũ, E10 xác nhận.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Phòng thí nghiệm của Haru: Dropout trong neuron

**AHNBOAT LAB · Phòng thí nghiệm 3D của trợ lý Haru · EP.01** — Bàn thí nghiệm (12, 0, 12) ở phòng thí nghiệm tầng 2 của Lab Town: https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Trợ lý thí nghiệm Haru chạy lại thí nghiệm dropout và giải thích bằng số liệu và hình vẽ.

- Trang: https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html
- Trang chủ phòng nghiên cứu: https://www.ahnboat.xyz/

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: dùng ô 🌐 Ngôn ngữ trên thanh menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trong trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tên tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## Làm gì

Khi học, mỗi neuron ẩn tung đồng xu để tắt khoảng một nửa (p = 0,5), và neuron sống sót được nhân với 2 (dropout ngược). Học xong thì bật lại tất cả.

Cùng một mạng tanh 1-64-1 được huấn luyện hai lần trên 12 điểm sin(3x) có lẫn nhiễu. Một lần huấn luyện bình thường, một lần dùng dropout; việc huấn luyện dùng hạ gradient 60,000 bước, tốc độ học 0.002.

| | Mạng thường | Mạng dropout |
|---|---:|---:|
| Lỗi trên 99 điểm mới (cuối) | 0.135 | 0.045 |
| Lỗi điểm mới (100 bước) | 0.026 | 0.055 |
| Lỗi trên điểm học (cuối) | 0.000 | 0.069 |
| Tỷ lệ trọng số đầu ra của 8 neuron hàng đầu | 47 % | 33 % |

Lỗi điểm mới của mạng dropout nhỏ hơn 3 lần. Đổi lại, nó thuộc lòng điểm học ít hơn.

## Cấu trúc trang (10 phần, 35 lời thoại)

1. Mở đầu · 2. Tung đồng xu ở mỗi bước · 3. Quá khớp ở mạng thường · 4. Không thể dựa vào láng giềng · 5. Những bài thi nhỏ · 6. Sau khi học: trung bình · 7. Hinton et al., 2012 · 8. Mã: mặt nạ và ×2 · 9. Kết quả: lỗi nhỏ hơn 3 lần · 10. Tổng kết

Mọi cảnh đều được vẽ bằng canvas. Đường cong mạng nhỏ và đường trung bình được tính trực tiếp trên trang bằng trọng số đã học xong.

## Thư mục

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang hoàn chỉnh (một tệp, không yêu cầu bên ngoài) |
| `data/dropout_run.json` | Bản ghi thí nghiệm: đường cong lỗi, 80 đường cong ảnh chụp, trọng số cuối, mặt nạ 60 bước đầu |
| `data/haru_lines.json` | Lời thoại của Haru (cho màn hình) |
| `data/haru_sprites.json` | 7 biểu cảm của Haru (WebP, 216px) |
| `tools/experiment.py` | Chạy lại thí nghiệm (numpy, hạt giống 51) |
| `tools/haru_sprites.py` | Tạo hình biểu cảm từ bộ nhân vật |
| `tools/build_page.py` | `page_template.html` + dữ liệu → `index.html` |

Dựng lại (từ thư mục gốc của kho):

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## Nguồn

- Ý tưởng thí nghiệm và mã 16 dòng: video “Machine Learning from Scratch, part 51: dropout”. Không dùng video hay âm thanh gốc; cảnh được vẽ lại từ kết quả chạy lại mã với cùng hạt giống.
- Bài báo gốc về dropout: Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- Hình Haru: bộ nhân vật [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/). Các biểu cảm dùng là E07 giải thích, E01 vui, E08 hướng dẫn, E04 ngạc nhiên, E09 suy nghĩ, E12 cổ vũ, E10 xác nhận.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="en"></a>

# Haru's Lab: Neuron Dropout

**AHNBOAT LAB · Haru's 3D Lab · EP.01** — the experiment bench (12, 0, 12) in the 2nd-floor lab of Lab Town: https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Lab assistant Haru reruns the dropout experiment directly and explains it with numbers and charts.

- Page: https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html
- Lab home: https://www.ahnboat.xyz/

## Language

This series is available in the original Korean and six translated editions.

- How to choose: pick from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is a supported one, it moves you to that language edition. Opening a translated address opens it as-is.
- Append `?lang=en` (and so on) to the address to open that language directly.
- Language edition files use the form `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What it does

During training, a coin is thrown for each hidden neuron to switch off about half (p = 0.5), and survivors are multiplied by 2 (inverted dropout). When training ends, everything is switched on.

The same 1-64-1 tanh network was trained twice on 12 noisy sin(3x) points: once plainly, once with dropout. Training used 60,000 steps of gradient descent with learning rate 0.002.

| | Regular net | Dropout net |
|---|---:|---:|
| Error on 99 new points (final) | 0.135 | 0.045 |
| New-point error (100 steps) | 0.026 | 0.055 |
| Training-point error (final) | 0.000 | 0.069 |
| Share of output weights held by the top 8 neurons | 47 % | 33 % |

The dropout net's new-point error is 3× smaller. In exchange, it memorizes the training points less.

## Page structure (10 parts, 35 lines)

1. Intro · 2. Coin flips every step · 3. Overfitting in the regular net · 4. Cannot rely on neighbors · 5. Small tests · 6. After training: the average · 7. Hinton et al., 2012 · 8. Code: mask and ×2 · 9. Result: 3× smaller error · 10. Summary

All scenes are drawn on canvas. The small-network curves and the average curve are computed on the page directly from the trained weights.

## Folder

| Path | Content |
|---|---|
| `index.html` | Finished page (single file, no external requests) |
| `data/dropout_run.json` | Experiment records: error curves, 80 snapshot curves, final weights, mask for the first 60 steps |
| `data/haru_lines.json` | Haru's lines (for display) |
| `data/haru_sprites.json` | Haru's 7 expression images (WebP, 216px) |
| `tools/experiment.py` | Experiment replication (NumPy, seed 51) |
| `tools/haru_sprites.py` | Making expression images from the character pack |
| `tools/build_page.py` | `page_template.html` + data → `index.html` |

To rebuild (from the top folder of the repository):

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## Sources

- Experiment idea and 16-line code: the "Machine Learning from Scratch, part 51: dropout" reel. The original video and sound were not used; the scenes were redrawn from rerunning the code with the same seed.
- Original dropout paper: Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- Haru illustrations: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Expressions used: E07 explain, E01 joy, E08 guide, E04 surprise, E09 think, E12 cheer, E10 confirm.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="zh"></a>

# Haru 的实验室：神经元的 Dropout

**AHNBOAT LAB · Haru 的 3D 实验室 · EP.01** — Lab Town 二层实验室的实验台 (12, 0, 12)：https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

实验助手 Haru 亲自重新运行 Dropout 实验，并用数字和图像进行讲解。

- 页面：https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html
- 研究室主页：https://www.ahnboat.xyz/

## 语言

本系列提供韩语原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，如果浏览器语言是受支持的语言，会切换到对应语言版本。通过译文地址访问时则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## 做了什么

训练时，每个隐藏神经元抛一次硬币，约一半被关掉（p = 0.5），存活的神经元乘以 2（逆 Dropout）。训练结束后全部开启。

用含噪声的 sin(3x) 12 个点，对同样的 1-64-1 tanh 网络训练两次。一次普通训练，一次使用 Dropout，训练采用梯度下降 60,000 步，学习率 0.002。

| | 普通网络 | Dropout 网络 |
|---|---:|---:|
| 99 个新点的误差（最终） | 0.135 | 0.045 |
| 新点误差（100 步） | 0.026 | 0.055 |
| 训练点误差（最终） | 0.000 | 0.069 |
| 前 8 个神经元的输出权重占比 | 47 % | 33 % |

Dropout 网络在新点上的误差小 3 倍。代价是训练点的记忆没有那么多。

## 页面结构（10 个段落，35 句台词）

1. 开场 · 2. 每一步抛硬币 · 3. 普通网络的过拟合 · 4. 无法依赖邻居 · 5. 小型测试 · 6. 训练后：取平均 · 7. Hinton et al., 2012 · 8. 代码：掩码与 ×2 · 9. 结果：误差小 3 倍 · 10. 小结

所有场景都用 Canvas 绘制。小网络曲线和平均曲线由训练完成的权重直接在页面中计算。

## 文件夹

| 路径 | 内容 |
|---|---|
| `index.html` | 完成版页面（单文件，无外部请求） |
| `data/dropout_run.json` | 实验记录：误差曲线、80 条快照曲线、最终权重、前 60 步掩码 |
| `data/haru_lines.json` | Haru 的台词（用于画面） |
| `data/haru_sprites.json` | Haru 表情 7 张（WebP, 216px） |
| `tools/experiment.py` | 实验复现（numpy，种子 51） |
| `tools/haru_sprites.py` | 从角色包生成表情图 |
| `tools/build_page.py` | `page_template.html` + 数据 → `index.html` |

重新生成（在仓库根目录执行）：

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## 出处

- 实验构思与 16 行代码来自“Machine Learning from Scratch, part 51: dropout”短片。未使用原视频画面和声音，而是用相同种子重新运行代码，并据此重绘场景。
- Dropout 原论文：Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012)。
- Haru 形象：[fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) 角色包。使用的表情为 E07 讲解、E01 开心、E08 指引、E04 惊讶、E09 思考、E12 鼓励、E10 确认。

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="ja"></a>

# ハルの実験室：ニューロンのドロップアウト

**AHNBOAT LAB · ハルの3次元実験室 · EP.01** — ラブタウン2階の実験室の実験台 (12, 0, 12)：https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

実験助手のハルが、ドロップアウトの実験を直接再び回し、数字と図で説明します。

- ページ：https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html
- 研究室ホーム：https://www.ahnboat.xyz/

## 言語

このシリーズは韓国語の原本と、外国語版6つで見られます。

- 選び方：画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移動します。翻訳版のアドレスから入ったときはそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## 何をするのか

学習時、隠れ層のニューロンごとにコインを投げて約半分を消し（p = 0.5）、残ったニューロンには2を掛けます（逆ドロップアウト）。学習が終わるとすべてオンにします。

同じ 1-64-1 tanh ネットワークを、ノイズの混じった sin(3x) の点 12 個で 2 回学習させました。1 回は通常どおり、もう 1 回はドロップアウトを使って学習し、学習は勾配降下法 60,000 ステップ、学習率 0.002 です。

| | 通常のネットワーク | ドロップアウトのネットワーク |
|---|---:|---:|
| 新しい点99個の誤差（最終） | 0.135 | 0.045 |
| 新しい点の誤差（100ステップ） | 0.026 | 0.055 |
| 学習点の誤差（最終） | 0.000 | 0.069 |
| 上位8個のニューロンの出力重みの割合 | 47 % | 33 % |

ドロップアウトのネットワークは、新しい点の誤差が3倍小さいです。その代わり、学習点はあまり丸暗記しません。

## ページ構成（10パート、台詞35個）

1. イントロ · 2. 毎ステップのコイン投げ · 3. 通常のネットワークの過学習 · 4. 隣人に頼れない · 5. 小さなテスト · 6. 学習後：平均 · 7. Hinton et al., 2012 · 8. コード：マスクと×2 · 9. 結果：3倍小さい誤差 · 10. まとめ

場面はすべてキャンバスで描いています。小さなネットワークの曲線と平均の曲線は、学習済みの重みからページ内で直接計算します。

## フォルダ

| パス | 内容 |
|---|---|
| `index.html` | 完成ページ（1ファイル、外部リクエストなし） |
| `data/dropout_run.json` | 実験記録：誤差曲線、スナップショット曲線80本、最終の重み、最初の60ステップのマスク |
| `data/haru_lines.json` | ハルの台詞（画面用） |
| `data/haru_sprites.json` | ハルの表情7枚（WebP、216px） |
| `tools/experiment.py` | 実験の再現（numpy、シード51） |
| `tools/haru_sprites.py` | キャラクターパックから表情の絵を作る |
| `tools/build_page.py` | `page_template.html` + データ → `index.html` |

作り直す（リポジトリの一番上のフォルダで）：

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## 出典

- 実験のアイデアと16行のコード：“Machine Learning from Scratch, part 51: dropout” のリール。元の動画と音声は使わず、コードを同じシードで再び回した結果から場面を新しく描きました。
- ドロップアウトの原論文：Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- ハルの絵：[fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) キャラクターパック。使った表情は E07 説明、E01 喜び、E08 案内、E04 驚き、E09 思考、E12 応援、E10 確認です。

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="uz"></a>

# Haru laboratoriyasi: neyronlar uchun dropout

**AHNBOAT LAB · Haru uch oʻlchamli laboratoriyasi · EP.01** — lab shahar 2-qavat tajriba xonasidagi stol (12, 0, 12): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Tajriba yordamchisi Haru dropout tajribasini oʻzi qaytadan ishga tushirib, raqamlar va rasmlar bilan tushuntiradi.

- Sahifa: https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html
- Laboratoriya uy sahifasi: https://www.ahnboat.xyz/

## Til

Bu seriyani koreys asl nusxasi va 6 ta tarjima tilida koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manziliga kirsangiz, u oʻz holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## Nima qilinadi

Oʻqish paytida har bir yashirin neyron uchun tanga tashlanib, taxminan yarmi oʻchiriladi (p = 0.5), qolganlariga esa 2 koʻpaytiriladi (teskari dropout). Oʻqitish tugagach hammasi yoqiladi.

Xuddi shu 1-64-1 tanh tarmoq shovqinli sin(3x) ning 12 ta nuqtasi bilan ikki marta oʻqitildi. Bir marta oddiy, bir marta dropout bilan; oʻqitish gradiyent tushish boʻyicha 60 000 qadam, oʻrganish tezligi 0.002.

| | Oddiy tarmoq | Dropout tarmoq |
|---|---:|---:|
| 99 ta yangi nuqta xatosi (yakuniy) | 0.135 | 0.045 |
| Yangi nuqta xatosi (100-qadam) | 0.026 | 0.055 |
| Oʻquv nuqtalari xatosi (yakuniy) | 0.000 | 0.069 |
| Yuqori 8 ta neyronning chiqish vazni ulushi | 47 % | 33 % |

Dropout tarmoqning yangi nuqta xatosi 3 marta kichik. Evaziga oʻquv nuqtalarini kamroq yodlaydi.

## Sahifa tuzilishi (10 qism, 35 replika)

1. Kirish · 2. Har qadamda tanga tashlash · 3. Oddiy tarmoqning haddan tashqari moslashishi · 4. Qoʻshnilarga tayanib boʻlmaydi · 5. Kichik sinovlar · 6. Oʻqitishdan keyin: oʻrtacha · 7. Hinton et al., 2012 · 8. Kod: maska va ×2 · 9. Natija: 3 marta kichik xato · 10. Xulosa

Barcha sahnalar kanvasda chiziladi. Kichik tarmoq va oʻrtacha egri chiziqlar oʻrgatilgan vaznlar bilan sahifaning oʻzida hisoblanadi.

## Papka

| Yoʻl | Mazmun |
|---|---|
| `index.html` | Tayyor sahifa (bitta fayl, tashqi soʻrovlarsiz) |
| `data/dropout_run.json` | Tajriba yozuvlari: xato egri chiziqlari, 80 ta oniy egri chiziq, yakuniy vaznlar, birinchi 60 qadam maskalari |
| `data/haru_lines.json` | Harуning replikalari (ekran uchun) |
| `data/haru_sprites.json` | Haru ifodalari 7 ta rasm (WebP, 216px) |
| `tools/experiment.py` | Tajribani takrorlash (numpy, urugʻ 51) |
| `tools/haru_sprites.py` | Xarakter toʻplamidan ifoda rasmlarini yaratish |
| `tools/build_page.py` | `page_template.html` + maʼlumotlar → `index.html` |

Qaytadan yaratish (repozitoriya ildiz papkasidan):

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## Manba

- Tajriba gʻoyasi va 16 qatorli kod: “Machine Learning from Scratch, part 51: dropout” rolik. Asl video va ovoz ishlatilmagan; kod bir xil urugʻ bilan qayta ishga tushirilib, sahnalar yangidan chizilgan.
- Dropout asl maqolasi: Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- Haru rasmi: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) xarakter toʻplami. Ishlatilgan ifodalar: E07 tushuntirish, E01 quvonch, E08 yoʻl-yoʻriq, E04 hayrat, E09 oʻylash, E12 qoʻllab-quvvatlash, E10 tasdiq.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="ru"></a>

# Лаборатория Хару: Дропаут нейронов

**AHNBOAT LAB · 3D-лаборатория ассистента Хару · EP.01** — экспериментальный стол (12, 0, 12) во 2-м этаже лаборатории LabTown: https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Ассистент Хару снова запускает эксперимент с дропаутом и объясняет его через цифры и графики.

- Страница: https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html
- Домашняя страница лаборатории: https://www.ahnboat.xyz/

## Язык

Этот цикл доступен на исходном корейском и на 6 переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, откроется языковая версия. Если вы зашли по адресу перевода, откроется он.
- Чтобы открыть нужный язык сразу, добавьте в конец адреса, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## Что делает

При обучении каждому скрытому нейрону бросается монета: примерно половина выключается (p = 0.5), выжившим умножается на 2 (inverted dropout). После обучения все включаются.

Ту же сеть 1-64-1 tanh обучили дважды на 12 точках sin(3x) с шумом: один раз без дропаута, один раз с дропаутом. Обучение — градиентный спуск, 60 000 шагов, скорость обучения 0.002.

| | Обычная сеть | Сеть с дропаутом |
|---|---:|---:|
| Ошибка на 99 новых точках (итог) | 0.135 | 0.045 |
| Ошибка на новых точках (100 шаг) | 0.026 | 0.055 |
| Ошибка на точках обучения (итог) | 0.000 | 0.069 |
| Доля топ-8 нейронов в выходных весах | 47 % | 33 % |

Ошибка сети с дропаутом на новых точках втрое меньше. Зато на точках обучения она меньше заучивает.

## Структура страницы (10 частей, 35 реплик)

1. Вступление · 2. Бросок монеты на каждом шаге · 3. Переобучение обычной сети · 4. Нельзя опереться на соседей · 5. Маленькие эксперименты · 6. После обучения: среднее · 7. Hinton et al., 2012 · 8. Код: маска и ×2 · 9. Результат: ошибка в 3 раза меньше · 10. Итог

Все сцены рисуются на canvas. Кривые малых сетей и кривая среднего вычисляются на странице прямо по обученным весам.

## Папка

| Путь | Содержание |
|---|---|
| `index.html` | Готовая страница (один файл, без внешних запросов) |
| `data/dropout_run.json` | Журнал эксперимента: кривые ошибок, 80 кривых снимков, итоговые веса, маски первых 60 шагов |
| `data/haru_lines.json` | Реплики Хару (для экрана) |
| `data/haru_sprites.json` | 7 выражений Хару (WebP, 216 px) |
| `tools/experiment.py` | Воспроизведение эксперимента (numpy, seed 51) |
| `tools/haru_sprites.py` | Создание рисунков выражений из набора персонажа |
| `tools/build_page.py` | `page_template.html` + данные → `index.html` |

Пересборка (из корневой папки репозитория):

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## Источник

- Идея эксперимента и 16 строк кода: ролик «Machine Learning from Scratch, part 51: dropout». Исходное видео и звук не использовались — сцена перерисована по результатам повторного запуска кода с тем же seed.
- Оригинальная статья о дропауте: Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- Рисунки Хару: набор персонажа [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/). Использованные выражения: E07 объяснение, E01 радость, E08 пояснение, E04 удивление, E09 раздумье, E12 поддержка, E10 подтверждение.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="vi"></a>

# Phòng thí nghiệm của Haru: Dropout trong neuron

**AHNBOAT LAB · Phòng thí nghiệm 3D của trợ lý Haru · EP.01** — Bàn thí nghiệm (12, 0, 12) ở phòng thí nghiệm tầng 2 của Lab Town: https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Trợ lý thí nghiệm Haru chạy lại thí nghiệm dropout và giải thích bằng số liệu và hình vẽ.

- Trang: https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html
- Trang chủ phòng nghiên cứu: https://www.ahnboat.xyz/

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: dùng ô 🌐 Ngôn ngữ trên thanh menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trong trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tên tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Dropout-neural-network-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## Làm gì

Khi học, mỗi neuron ẩn tung đồng xu để tắt khoảng một nửa (p = 0,5), và neuron sống sót được nhân với 2 (dropout ngược). Học xong thì bật lại tất cả.

Cùng một mạng tanh 1-64-1 được huấn luyện hai lần trên 12 điểm sin(3x) có lẫn nhiễu. Một lần huấn luyện bình thường, một lần dùng dropout; việc huấn luyện dùng hạ gradient 60,000 bước, tốc độ học 0.002.

| | Mạng thường | Mạng dropout |
|---|---:|---:|
| Lỗi trên 99 điểm mới (cuối) | 0.135 | 0.045 |
| Lỗi điểm mới (100 bước) | 0.026 | 0.055 |
| Lỗi trên điểm học (cuối) | 0.000 | 0.069 |
| Tỷ lệ trọng số đầu ra của 8 neuron hàng đầu | 47 % | 33 % |

Lỗi điểm mới của mạng dropout nhỏ hơn 3 lần. Đổi lại, nó thuộc lòng điểm học ít hơn.

## Cấu trúc trang (10 phần, 35 lời thoại)

1. Mở đầu · 2. Tung đồng xu ở mỗi bước · 3. Quá khớp ở mạng thường · 4. Không thể dựa vào láng giềng · 5. Những bài thi nhỏ · 6. Sau khi học: trung bình · 7. Hinton et al., 2012 · 8. Mã: mặt nạ và ×2 · 9. Kết quả: lỗi nhỏ hơn 3 lần · 10. Tổng kết

Mọi cảnh đều được vẽ bằng canvas. Đường cong mạng nhỏ và đường trung bình được tính trực tiếp trên trang bằng trọng số đã học xong.

## Thư mục

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang hoàn chỉnh (một tệp, không yêu cầu bên ngoài) |
| `data/dropout_run.json` | Bản ghi thí nghiệm: đường cong lỗi, 80 đường cong ảnh chụp, trọng số cuối, mặt nạ 60 bước đầu |
| `data/haru_lines.json` | Lời thoại của Haru (cho màn hình) |
| `data/haru_sprites.json` | 7 biểu cảm của Haru (WebP, 216px) |
| `tools/experiment.py` | Chạy lại thí nghiệm (numpy, hạt giống 51) |
| `tools/haru_sprites.py` | Tạo hình biểu cảm từ bộ nhân vật |
| `tools/build_page.py` | `page_template.html` + dữ liệu → `index.html` |

Dựng lại (từ thư mục gốc của kho):

```bash
python3 tools/experiment.py
python3 tools/haru_sprites.py   # ../fruitfly-lab-expressions 가 있을 때만
python3 tools/build_page.py
```

## Nguồn

- Ý tưởng thí nghiệm và mã 16 dòng: video “Machine Learning from Scratch, part 51: dropout”. Không dùng video hay âm thanh gốc; cảnh được vẽ lại từ kết quả chạy lại mã với cùng hạt giống.
- Bài báo gốc về dropout: Hinton et al., *Improving neural networks by preventing co-adaptation of feature detectors*, arXiv:1207.0580 (2012).
- Hình Haru: bộ nhân vật [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/). Các biểu cảm dùng là E07 giải thích, E01 vui, E08 hướng dẫn, E04 ngạc nhiên, E09 suy nghĩ, E12 cổ vũ, E10 xác nhận.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0
