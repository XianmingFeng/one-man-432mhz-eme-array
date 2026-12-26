# Printing Instructions

[English](#english) | [中文 (Chinese)](#中文-chinese) | [Deutsche (German)](#deutsche-german) | [日本語 (Japanese)](#日本語-japanese)

---

## English

This directory contains three types of drilling jigs:
1.  **Driven Element Jig:** `driven_element_drill_jig_upper.step` & `driven_element_drill_jig_lower.step`
2.  **Parasitic Element Jig:** `element_drill_jig.step`
3.  **Square Tube Jigs** (Yagi booms and H-frame)

Please use the specific settings for each part.

### 1. Driven Element Jig
* **Parts:**
    * `driven_element_drill_jig_upper.step`
    * `driven_element_drill_jig_lower.step`
* **Purpose:** These two parts are used as a pair to clamp the bent driven element. They are held together tightly in a bench vise for drilling.
* **Note:** The parts will be under significant pressure from the vise.

#### Recommended Print Settings

| Parameter           | Value       |
|:--------------------|:------------|
| **Material**        | PETG        |
| **Nozzle Diameter** | 0.4mm       |
| **Layer Height**    | 0.2mm       |
| **Wall Thickness**  | 4 Layers    |
| **Top Layers**      | 3 Layers    |
| **Bottom Layers**   | 3 Layers    |
| **Infill Density**  | 25%         |
| **Infill Pattern**  | Cross Hatch |

#### Orientation & Supports
* **Orientation:** Place the large flat side down on the print bed. The slanted/angled side should face upwards.
* **Supports:** **Not required.**

---

### 2. Parasitic Element Jig
* **Part:**
    * `element_drill_jig.step`
* **Purpose:** Used for drilling all other parasitic elements (reflectors and directors).
* **Note:** This jig is designed to be used with a drill bushing to protect the print from wear, as it will be used many times.

#### Recommended Print Settings

| Parameter           | Value       |
|:--------------------|:------------|
| **Material**        | PETG        |
| **Nozzle Diameter** | 0.4mm       |
| **Layer Height**    | 0.2mm       |
| **Wall Thickness**  | 4 Layers    |
| **Top Layers**      | 4 Layers    |
| **Bottom Layers**   | 4 Layers    |
| **Infill Density**  | 25%         |
| **Infill Pattern**  | Cross Hatch |

#### Orientation & Supports
* **Orientation:** Place the slotted face down on the print bed. The countersink hole for the drill bushing should face upwards.
* **Supports:** **Not required.**

---

### 3. Square Tube Jigs

<img src="../../../images/drilling_jigs.png" width="400">

* **Parts:**
    * `hinge_drill_jig_17_5.step` Boom, element mounting face and opposite face (P17.5)
    * `hinge_drill_jig_10.step` Side holes at the front ends of the rear and middle boom sections (P10)
    * `hinge_drill_jig_13_5.step` Side holes at the rear ends of the middle and front boom sections (P13.5)
    * `mast_drill_jig_hinge.step` Vertical mast, hinge end
    * `mast_drill_jig_pin.step` Vertical mast, pin end
    * `spreader_drill_jig.step` Horizontal spreader, both ends
* **Note:** Each STEP file contains the upper and lower halves of one jig. Use four M3x24mm socket head screws and four M3 hex nuts per jig.
* **Steel drill bushings:** Use 4.2x10x15mm for the booms, 5.2x12x15mm for the H-frame hinges and 6x12x15mm for the mast pin holes (ID x OD x length).

#### Recommended Print Settings

| Parameter           | Value       |
|:--------------------|:------------|
| **Material**        | PETG        |
| **Nozzle Diameter** | 0.4mm       |
| **Layer Height**    | 0.2mm       |
| **Wall Thickness**  | 4 Layers    |
| **Top Layers**      | 5 Layers    |
| **Bottom Layers**   | 5 Layers    |
| **Infill Density**  | 30%         |
| **Infill Pattern**  | Gyroid      |

#### Orientation & Supports
* **Orientation:** Print both halves with the marked faces on the print bed and the bushing holes parallel to the Z-axis.
* **Supports:** **Not required.**

---
---

## 中文 (Chinese)

此文件夹包含三种类型的钻孔夹具：
1.  **激励振子夹具:** `driven_element_drill_jig_upper.step` & `driven_element_drill_jig_lower.step`
2.  **无源振子夹具:** `element_drill_jig.step`
3.  **方管钻孔夹具** (八木主梁和 H 型框架)

请对不同零件使用对应的特定设置。

### 1. 激励振子钻孔夹具
* **零件:**
    * `driven_element_drill_jig_upper.step`
    * `driven_element_drill_jig_lower.step`
* **用途:** 这两个零件（上、下）配对使用，用于夹住弯曲成型的激励振子。使用时，它们会被老虎钳夹紧以进行钻孔。
* **注意:** 零件会承受来自老虎钳的较大压力。

#### 推荐打印参数

| 参数       | 数值                 |
|:---------|:-------------------|
| **材料**   | PETG               |
| **喷嘴直径** | 0.4mm              |
| **层高**   | 0.2mm              |
| **壁厚**   | 4 层                |
| **顶部层数** | 3 层                |
| **底部层数** | 3 层                |
| **填充密度** | 25%                |
| **填充图案** | 交叉层叠 (Cross Hatch) |

#### 打印方向与支撑
* **打印方向:** 将大平面朝下放置在打印床上，斜面朝上。
* **支撑:** **无须开启支撑。**

---

### 2. 无源振子钻孔夹具
* **零件:**
    * `element_drill_jig.step`
* **用途:** 用于钻孔所有其他的无源振子（反射器和引向器）。
* **注意:** 由于使用次数非常多，此夹具设计用于安装一个钻套，以保护打印件免受磨损。

#### 推荐打印参数

| 参数       | 数值                 |
|:---------|:-------------------|
| **材料**   | PETG               |
| **喷嘴直径** | 0.4mm              |
| **层高**   | 0.2mm              |
| **壁厚**   | 4 层                |
| **顶部层数** | 4 层                |
| **底部层数** | 4 层                |
| **填充密度** | 25%                |
| **填充图案** | 交叉层叠 (Cross Hatch) |

#### 打印方向与支撑
* **打印方向:** 将开缝面朝下放置在打印床上，用于安装钻套的沉孔朝上。
* **支撑:** **无须开启支撑。**

---

### 3. 方管钻孔夹具

<img src="../../../images/drilling_jigs.png" width="400">

* **零件:**
    * `hinge_drill_jig_17_5.step` 主梁振子安装面及其对面 (P17.5)
    * `hinge_drill_jig_10.step` 主梁后段和中段前端的侧孔 (P10)
    * `hinge_drill_jig_13_5.step` 主梁中段和前段后端的侧孔 (P13.5)
    * `mast_drill_jig_hinge.step` 垂直梁铰链端
    * `mast_drill_jig_pin.step` 垂直梁销孔端
    * `spreader_drill_jig.step` 水平梁两端
* **注意:** 每个 STEP 文件包含一套夹具的上、下两件。每套使用 4 颗 M3x24mm 杯头内六角螺钉和 4 颗 M3 六角螺母。
* **钢钻套:** 八木主梁使用 4.2x10x15mm，H 型架铰链孔使用 5.2x12x15mm，垂直梁销孔使用 6x12x15mm（内径 x 外径 x 高度）。

#### 推荐打印参数

| 参数       | 数值                 |
|:---------|:-------------------|
| **材料**   | PETG               |
| **喷嘴直径** | 0.4mm              |
| **层高**   | 0.2mm              |
| **壁厚**   | 4 层                |
| **顶部层数** | 5 层                |
| **底部层数** | 5 层                |
| **填充密度** | 30%                |
| **填充图案** | 螺旋体 (Gyroid)      |

#### 打印方向与支撑
* **打印方向:** 将上、下两件的刻字面朝下放置在打印床上，钻套孔的轴线与打印机的 Z 轴平行。
* **支撑:** **无须开启支撑。**

---
---

## Deutsche (German)

Dieses Verzeichnis enthält drei Arten von Bohrlehren:
1.  **Bohrlehre für Erregerelement:** `driven_element_drill_jig_upper.step` & `driven_element_drill_jig_lower.step`
2.  **Bohrlehre für Parasitärelemente:** `element_drill_jig.step`
3.  **Bohrlehren für Vierkantrohre** (Yagi-Booms und H-Rahmen)

Bitte verwenden Sie die spezifischen Einstellungen für jedes Bauteil.

### 1. Bohrlehre für Erregerelement
* **Bauteile:**
    * `driven_element_drill_jig_upper.step`
    * `driven_element_drill_jig_lower.step`
* **Zweck:** Diese beiden Teile (oben und unten) werden als Paar verwendet, um das gebogene Erregerelement einzuklemmen. Sie werden zum Bohren fest in einen Schraubstock gespannt.
* **Hinweis:** Die Teile stehen unter erheblichem Druck durch den Schraubstock.

#### Empfohlene Druckeinstellungen

| Parameter            | Wert        |
|:---------------------|:------------|
| **Material**         | PETG        |
| **Düsendurchmesser** | 0.4mm       |
| **Schichthöhe**      | 0.2mm       |
| **Wandstärke**       | 4 Schichten |
| **Obere Schichten**  | 3 Schichten |
| **Untere Schichten** | 3 Schichten |
| **Fülldichte**       | 25%         |
| **Füllmuster**       | Cross Hatch |

#### Ausrichtung & Stützstrukturen
* **Ausrichtung:** Legen Sie die große, flache Seite nach unten auf das Druckbett. Die abgeschrägte Seite sollte nach oben zeigen.
* **Stützstrukturen:** **Nicht erforderlich.**

---

### 2. Bohrlehre für Parasitärelemente
* **Bauteil:**
    * `element_drill_jig.step`
* **Zweck:** Wird zum Bohren aller anderen parasitären Elemente (Reflektoren und Direktoren) verwendet.
* **Hinweis:** Diese Lehre ist für die Verwendung mit einer Bohrbuchse ausgelegt, um den Druck vor Verschleiß zu schützen, da sie sehr oft verwendet wird.

#### Empfohlene Druckeinstellungen

| Parameter            | Wert        |
|:---------------------|:------------|
| **Material**         | PETG        |
| **Düsendurchmesser** | 0.4mm       |
| **Schichthöhe**      | 0.2mm       |
| **Wandstärke**       | 4 Schichten |
| **Obere Schichten**  | 4 Schichten |
| **Untere Schichten** | 4 Schichten |
| **Fülldichte**       | 25%         |
| **Füllmuster**       | Cross Hatch |

#### Ausrichtung & Stützstrukturen
* **Ausrichtung:** Legen Sie die geschlitzte Seite nach unten auf das Druckbett. Die Senkbohrung für die Bohrbuchse sollte nach oben zeigen.
* **Stützstrukturen:** **Nicht erforderlich.**

---

### 3. Bohrlehren für Vierkantrohre

<img src="../../../images/drilling_jigs.png" width="400">

* **Bauteile:**
    * `hinge_drill_jig_17_5.step` Boom, Elementseite und Gegenseite (P17.5)
    * `hinge_drill_jig_10.step` Seitliche Bohrungen am vorderen Ende des hinteren und des mittleren Boom-Abschnitts (P10)
    * `hinge_drill_jig_13_5.step` Seitliche Bohrungen am hinteren Ende des mittleren und des vorderen Boom-Abschnitts (P13.5)
    * `mast_drill_jig_hinge.step` Vertikaler Mast, Scharnierende
    * `mast_drill_jig_pin.step` Vertikaler Mast, Sicherungsstift
    * `spreader_drill_jig.step` Horizontale Traverse, beide Enden
* **Hinweis:** Jede STEP-Datei enthält das Ober- und Unterteil einer Bohrlehre. Pro Lehre werden vier Innensechskantschrauben M3x24mm und vier Sechskantmuttern M3 benötigt.
* **Stahlbohrbuchsen:** Verwenden Sie 4,2x10x15mm für die Booms, 5,2x12x15mm für die Scharniere des H-Rahmens und 6x12x15mm für die Sicherungsstifte der Masten (Innen-Ø x Außen-Ø x Länge).

#### Empfohlene Druckeinstellungen

| Parameter            | Wert        |
|:---------------------|:------------|
| **Material**         | PETG        |
| **Düsendurchmesser** | 0.4mm       |
| **Schichthöhe**      | 0.2mm       |
| **Wandstärke**       | 4 Schichten |
| **Obere Schichten**  | 5 Schichten |
| **Untere Schichten** | 5 Schichten |
| **Fülldichte**       | 30%         |
| **Füllmuster**       | Gyroid      |

#### Ausrichtung & Stützstrukturen
* **Ausrichtung:** Legen Sie beide Teile mit der Beschriftung nach unten auf das Druckbett. Die Achsen der Buchsenbohrungen verlaufen parallel zur Z-Achse.
* **Stützstrukturen:** **Nicht erforderlich.**

---
---

## 日本語 (Japanese)

このディレクトリには3種類のドリルジグ（穿孔治具）が含まれています。
1.  **給電素子用ドリルジグ:** `driven_element_drill_jig_upper.step` & `driven_element_drill_jig_lower.step`
2.  **無給電素子用ドリルジグ:** `element_drill_jig.step`
3.  **角パイプ用ドリルジグ** (八木ブームとHフレーム)

各パーツに適した設定を使用してください。

### 1. 給電素子用ドリルジグ
* **パーツ:**
    * `driven_element_drill_jig_upper.step`
    * `driven_element_drill_jig_lower.step`
* **目的:** これら2つ（上部と下部）のパーツは、曲げ加工済みの給電素子を挟み込むためにペアで使用されます。穿孔する際、万力（バイス）で強く固定されます。
* **注意:** これらのパーツは万力によって大きな圧力を受けます。

#### 推奨印刷設定

| パラメータ      | 値                    |
|:-----------|:---------------------|
| **素材**     | PETG                 |
| **ノズル径**   | 0.4mm                |
| **積層ピッチ**  | 0.2mm                |
| **壁の厚さ**   | 4 層                  |
| **上部レイヤー** | 3 層                  |
| **底部レイヤー** | 3 層                  |
| **充填密度**   | 25%                  |
| **充填パターン** | クロスハッチ (Cross Hatch) |

#### 配置とサポート
* **配置:** 大きな平らな面をプリントベッド側（下）に向け、傾斜している面を上に向けてください。
* **サポート:** **不要です。**

---

### 2. 無給電素子用ドリルジグ
* **パーツ:**
    * `element_drill_jig.step`
* **目的:** 他のすべての無給電素子（反射器および導波器）の穿孔に使用します。
* **注意:** このジグは非常に多く使用されるため、ドリルブッシュ（ドリルガイド）を装着して印刷部品を摩耗から保護するように設計されています。

#### 推奨印刷設定

| パラメータ      | 値                    |
|:-----------|:---------------------|
| **素材**     | PETG                 |
| **ノズル径**   | 0.4mm                |
| **積層ピッチ**  | 0.2mm                |
| **壁の厚さ**   | 4 層                  |
| **上部レイヤー** | 4 層                  |
| **底部レイヤー** | 4 層                  |
| **充填密度**   | 25%                  |
| **充填パターン** | クロスハッチ (Cross Hatch) |

#### 配置とサポート
* **配置:** スリット（開口部）のある面をプリントベッド側（下）に向け、ドリルブッシュ用の皿穴（沈み穴）が上を向くように配置してください。
* **サポート:** **不要です。**

---

### 3. 角パイプ用ドリルジグ

<img src="../../../images/drilling_jigs.png" width="400">

* **パーツ:**
    * `hinge_drill_jig_17_5.step` ブームのエレメント取付面とその反対面 (P17.5)
    * `hinge_drill_jig_10.step` ブーム後部と中央部の前端側面 (P10)
    * `hinge_drill_jig_13_5.step` ブーム中央部と前部の後端側面 (P13.5)
    * `mast_drill_jig_hinge.step` 垂直マストのヒンジ側
    * `mast_drill_jig_pin.step` 垂直マストのピン側
    * `spreader_drill_jig.step` 水平スプレッダーの両端
* **注意:** 各STEPファイルには治具1組分の上部と下部が含まれています。1組につきM3x24mmの六角穴付きボルト4本とM3六角ナット4個を使用します。
* **鋼製ドリルブッシュ:** 八木ブームには4.2x10x15mm、Hフレームのヒンジ穴には5.2x12x15mm、垂直マストのピン穴には6x12x15mmを使用します（内径 x 外径 x 長さ）。

#### 推奨印刷設定

| パラメータ      | 値                    |
|:-----------|:---------------------|
| **素材**     | PETG                 |
| **ノズル径**   | 0.4mm                |
| **積層ピッチ**  | 0.2mm                |
| **壁の厚さ**   | 4 層                  |
| **上部レイヤー** | 5 層                  |
| **底部レイヤー** | 5 層                  |
| **充填密度**   | 30%                  |
| **充填パターン** | ジャイロイド (Gyroid)    |

#### 配置とサポート
* **配置:** 上下とも刻印面を下にしてプリントベッドに置き、ブッシュ穴の軸をプリンターのZ軸と平行にしてください。
* **サポート:** **不要です。**