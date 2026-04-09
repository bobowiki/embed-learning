# 第 03 章 — 认识你的第一块板子：Arduino Uno

> 目标：看懂 Arduino Uno 的每个引脚，搭建第一个真实电路，点亮你的第一颗 LED。

---

## 3.1 Arduino Uno 引脚全图

下图是 Arduino Uno 的完整引脚图（来源：Wikimedia Commons），先整体看一遍，后面会逐区讲解：

![Arduino Uno Pinout](https://upload.wikimedia.org/wikipedia/commons/c/c9/Pinout_of_ARDUINO_Board_and_ATMega328PU.svg)

### 引脚分区速查

| 区域 | 引脚 | 作用 |
|------|------|------|
| 数字引脚 | D0 ~ D13 | 输出高/低电平，读取高/低电平 |
| PWM 引脚 | D3, D5, D6, D9, D10, D11（有 ~ 符号） | 可模拟模拟输出（呼吸灯用这个）|
| 模拟输入引脚 | A0 ~ A5 | 读取 0~5V 之间的连续电压值 |
| 5V | — | 对外提供 5V 电源 |
| 3.3V | — | 对外提供 3.3V 电源 |
| GND | — | 接地（负极），有多个，任选一个 |
| D13 | — | 板载 LED 就连在这里 |

> **类比理解：**
> - 数字引脚 = 开关，只有开（HIGH/5V）和关（LOW/0V）
> - 模拟引脚 = 调光旋钮，可以读 0 到 1023 之间的值
> - GND = 电路的"公共地"，所有元件都要接回来

---

## 3.2 面包板：不用焊接的"插线板"

面包板是初学者的最佳伙伴，不需要焊接，直接插上元件即可连线。

### 面包板内部结构

下图展示了面包板的内部连接方式：

![面包板内部连接](https://www.electronicshub.org/wp-content/uploads/2013/06/Bread-Board-Diagram-2.jpg)

### 连接规律图

![面包板连接规律](https://www.electronicshub.org/wp-content/uploads/2013/06/Breadboard-Connections.png)

**两条关键规则：**
- **上下两排（红/蓝线）**：横向整排相通 → 用来接电源（5V）和地（GND）
- **中间区域**：每列纵向 5 个孔相通，左右被中间沟壑隔断

**实际操作：** 把两个元件插在同一列 = 把它们电气相连。就像把两根导线插进同一个插线板插孔。

---

## 3.3 三分钟电学：欧姆定律

你不需要成为电气工程师，但这三个概念要知道：

| 概念 | 单位 | 水管类比 |
|------|------|---------|
| 电压（V） | 伏特 | 水压，驱动电流流动的"力" |
| 电流（I） | 毫安（mA） | 水流量，单位时间流过的电量 |
| 电阻（R） | 欧姆（Ω） | 水管粗细，阻碍电流流动 |

**欧姆定律：`V = I × R`**

### 为什么 LED 必须串联电阻？

下图是 LED + 电阻的标准电路图：

![LED 电阻电路图](https://www.build-electronic-circuits.com/wp-content/uploads/2023/01/led-resistor-circuit-500x421.png)

- LED 正常工作电流约 **20mA**，工作电压约 **2V**
- Arduino 提供 **5V**
- 多余电压 = 5 - 2 = **3V** 需要电阻来"消耗"
- 所需电阻 = 3V ÷ 0.02A = **150Ω**
- 实际用 **220Ω** 更安全（电流更小，LED 稍暗但不会烧坏）

---

## 3.4 认识常用元件

### LED（发光二极管）

LED 有方向性，接反了不亮（但不会烧）。识别正负极：

![LED 正负极识别](https://cdn.sparkfun.com/assets/0/c/5/d/a/518d2d78ce395f2675000000.png)

- **长腿 = 正极（阳极/Anode）** → 接电源方向
- **短腿 = 负极（阴极/Cathode）** → 接 GND 方向
- 记忆口诀：**长正短负**

### 电阻

- 电阻**没有方向**，正反接都一样
- **220Ω 色环**：红 - 红 - 棕 - 金（4色环）
- 入门时建议直接用万用表量，或买有标签的电阻包

### 按钮（轻触开关）

按钮 4 个引脚，左侧 2 脚连通，右侧 2 脚连通，按下时左右导通：
```
  ┌──┐
 1│  │2   ← 1 和 2 内部连通
  └──┘
 3│  │4   ← 3 和 4 内部连通
  └──┘
按下时 1-3 / 2-4 导通
```

---

## 3.5 第一个电路：外接 LED 闪烁

### 电路原理图

![Arduino LED 电路图](https://www.build-electronic-circuits.com/wp-content/uploads/2024/03/Arduino-Blink-LED-schematic.png)

D13 引脚 → 220Ω 电阻 → LED 正极 → LED 负极 → GND

### 实物面包板接线图

![Arduino LED 面包板接线](https://cdn-learn.adafruit.com/assets/assets/000/002/169/medium800/learn_arduino_fritzing.jpg?1396780115)

> 图中红线接电源/信号，黑/蓝线接 GND，电阻串在 LED 前面。

### 接线步骤

```
1. 跳线：Arduino D13 → 面包板某列（如第10列）
2. 电阻：一端插第10列，另一端插第15列
3. LED 长腿（正极）插第15列
4. LED 短腿（负极）插第16列
5. 跳线：第16列 → 面包板 GND 轨（蓝色横排）
6. 跳线：面包板 GND 轨 → Arduino GND 引脚
```

### 代码（`src/main.cpp`）

```cpp
#include <Arduino.h>  // PlatformIO 必须引入，包含 pinMode/digitalWrite 等所有 Arduino 函数

#define LED_PIN 13    // 用宏定义引脚号，方便后续统一修改，不用每处都改

void setup() {
  // setup() 只在上电或复位时执行一次，相当于页面的 DOMContentLoaded
  pinMode(LED_PIN, OUTPUT);        // 把 D13 引脚设为输出模式，这样才能往外输出电压
  // Serial.begin() 初始化串口通信：
  // 串口通信 = 芯片通过 USB 线把数据一位一位地发给电脑，就像嵌入式的 console.log
  // 9600 是波特率，表示每秒传输 9600 个 bit（比特/位）
  // 类比：双方打电话要用同一种语言，这里就是约定"说话速度"，
  //       电脑端的串口监视器也要设成 9600，否则收到的都是乱码
  Serial.begin(9600);
  Serial.println("LED blink started!");  // 上电后打印一条提示，确认程序已经跑起来
}

void loop() {
  // loop() 会在 setup() 结束后无限循环，相当于 while(true)
  digitalWrite(LED_PIN, HIGH);  // D13 输出 5V（高电平）→ 电流流过 → LED 点亮
  Serial.println("ON");         // 串口打印当前状态，方便调试
  delay(1000);                  // 阻塞等待 1000ms（1秒），期间芯片啥也不干

  digitalWrite(LED_PIN, LOW);   // D13 输出 0V（低电平）→ 无电流 → LED 熄灭
  Serial.println("OFF");        // 串口打印当前状态
  delay(1000);                  // 再等 1 秒，然后回到 loop() 顶部继续循环
}
```

### Wokwi 仿真配置（`diagram.json`）

把 `diagram.json` 改成这个，包含 LED 和电阻的完整电路：

```json
{
  "version": 1,
  "author": "embed-learn",
  "editor": "wokwi",
  "parts": [
    { "type": "wokwi-arduino-uno", "id": "uno", "top": 0, "left": 0 },
    { "type": "wokwi-led", "id": "led1", "top": 80, "left": 300, "attrs": { "color": "red" } },
    { "type": "wokwi-resistor", "id": "r1", "top": 80, "left": 200, "attrs": { "value": "220" } }
  ],
  "connections": [
    ["uno:13",  "r1:1",    "green", []],
    ["r1:2",    "led1:A",  "green", []],
    ["led1:K",  "uno:GND.2", "black", []]
  ]
}
```

编译后运行仿真，你会看到红色 LED 每秒闪一次！

---

## 3.6 理解 `pinMode` 的三种模式

```cpp
pinMode(pin, OUTPUT);        // 输出模式：你控制引脚电压
pinMode(pin, INPUT);         // 输入模式：读取外部电压
pinMode(pin, INPUT_PULLUP);  // 输入上拉：引脚默认 HIGH，按钮按下变 LOW
```

**为什么需要 INPUT_PULLUP？**

按钮没按下时，引脚悬空会读到随机电压（0 或 1 随机跳变，叫做"浮空"）。
`INPUT_PULLUP` 让芯片内部接一个上拉电阻到 5V，引脚默认稳定读 HIGH，按下接 GND 后变 LOW。

```cpp
// 按钮一端接引脚2，另一端接 GND
pinMode(2, INPUT_PULLUP);
int val = digitalRead(2);  // 平时 HIGH，按下变 LOW
```

---

## 3.7 动手挑战

### 挑战 1（简单）：SOS 摩斯密码

用 LED 闪出 SOS 信号（· · · — — — · · ·）：
- 短闪（·）= 亮 200ms，灭 200ms
- 长闪（—）= 亮 600ms，灭 200ms
- 字母间隔 = 暗 400ms
- 循环间隔 = 暗 1500ms

<details>
<summary>参考答案</summary>

```cpp
#include <Arduino.h>

#define LED_PIN 13

void dot()  { digitalWrite(LED_PIN, HIGH); delay(200); digitalWrite(LED_PIN, LOW); delay(200); }
void dash() { digitalWrite(LED_PIN, HIGH); delay(600); digitalWrite(LED_PIN, LOW); delay(200); }
void gap()  { delay(400); }

void setup() { pinMode(LED_PIN, OUTPUT); }

void loop() {
  dot(); dot(); dot(); gap();   // S
  dash(); dash(); dash(); gap(); // O
  dot(); dot(); dot();           // S
  delay(1500);
}
```

</details>

---

### 挑战 2（中等）：呼吸灯

LED 像呼吸一样慢慢变亮再慢慢变暗。引脚换成 **D9**（支持 PWM，有 ~ 符号）。

```cpp
// 提示：analogWrite(pin, 0~255)
// 0 = 完全熄灭，255 = 完全点亮
```

<details>
<summary>参考答案</summary>

```cpp
#include <Arduino.h>

#define LED_PIN 9

void setup() { pinMode(LED_PIN, OUTPUT); }

void loop() {
  for (int i = 0; i <= 255; i++) { analogWrite(LED_PIN, i); delay(8); }
  for (int i = 255; i >= 0; i--) { analogWrite(LED_PIN, i); delay(8); }
}
```

Wokwi 里把 `diagram.json` 的连接改成 `"uno:9"` 就能看到呼吸效果！

</details>

---

## 避坑指南

**坑 1：LED 接反了**
长腿接正极（D13 方向），短腿接 GND。接反了不亮，不会烧，调换方向即可。

**坑 2：忘了接限流电阻**
直接把 LED 接到 5V 和 GND，几秒内可能烧毁 LED。220Ω 电阻是必须的！

**坑 3：面包板沟壑两侧以为是连通的**
中间沟壑是断开的，左右区域相互隔离。元件要插在同一侧的同一列才相通。

**坑 4：PWM 引脚用错**
`analogWrite()` 只能用在有 `~` 标记的引脚（D3/D5/D6/D9/D10/D11）。
用在 D13 上会只得到 HIGH 或 LOW，没有渐变效果。

---

## 本章小结

- Arduino Uno 有 14 个数字引脚、6 个模拟引脚，D13 内置 LED
- 面包板：横向电源轨相通，中间区域纵向 5 孔相通
- LED：长腿正极，短腿负极；必须串联 220Ω 限流电阻
- `pinMode` → `digitalWrite` → `digitalRead` 是控制引脚的三件套
- PWM 引脚（有~）可用 `analogWrite(pin, 0~255)` 控制亮度

---

## 下一章预告

**第 04 章 — 第一个完整项目：LED 交通灯**

你已经能让 LED 闪了，下一章我们做一个真实的项目：
- 3 个 LED 模拟红黄绿交通灯
- 加入按钮触发"行人过街模式"
- 串口实时显示当前灯的状态
- 第一次体会到"硬件程序"的完整感

---

> 告诉我 **"我想学第 04 章"** 继续 →

---

*图片来源：[Wikimedia Commons](https://commons.wikimedia.org) · [SparkFun Learn](https://learn.sparkfun.com) · [ElectronicsHub](https://www.electronicshub.org) · [Build Electronic Circuits](https://www.build-electronic-circuits.com) · [Adafruit Learn](https://learn.adafruit.com)*
