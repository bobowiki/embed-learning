# 第 02 章 — C 语言速成（写给 JS 开发者）

> 目标：用你已有的 JS 知识，30 分钟建立 C 语言的完整直觉。

---

## 2.1 C 语言和 JS 的亲缘关系

这不是玩笑：**JavaScript 的语法就是抄 C 的。**

```c
// C 语言
if (x > 0) {                    // 判断条件，花括号语法和 JS 完全一样
    for (int i = 0; i < 10; i++) {  // for 循环，唯一区别是 i 要声明类型 int
        printf("hello\n");      // printf 是 C 的标准输出，\n 表示换行
    }
}
```

```js
// JavaScript —— 对比看，几乎一模一样
if (x > 0) {
    for (let i = 0; i < 10; i++) {  // JS 用 let，C 用 int
        console.log("hello");        // JS 的打印函数
    }
}
```

花括号、if/else、for 循环、while、运算符……几乎一模一样。

**最大的区别只有三个：**
1. 变量必须声明类型
2. 没有垃圾回收，内存要自己管（嵌入式阶段暂时不用手动管）
3. 有指针（先别怕，我们会慢慢来）

---

## 2.2 变量与类型：从"随便"到"精确"

### JS：类型随便，运行时决定

```js
let x = 42;        // 数字
let x = 3.14;      // 还是数字，JS 不区分整数和小数
let x = "hello";   // 字符串，同一个变量名可以换类型
let x = true;      // 布尔
// 你甚至可以把同一个变量赋成不同类型，JS 不管
```

### C：声明时必须指定类型，不能变

```c
int x = 42;          // int = 整数类型，只能存整数，不能再改成其他类型
float f = 3.14;      // float = 小数类型，可以存带小数点的数
char c = 'A';        // char = 单个字符，注意用单引号，不是双引号
                     // 双引号是字符串，单引号是单个字符，这点和 JS 不同！

// 布尔类型
bool flag = true;    // bool 类型，值只有 true/false，和 JS 一样
                     // Arduino 默认支持，其他 C 环境需要 #include <stdbool.h>
```

### 嵌入式常用类型速查表

| C 类型 | 字节数 | 范围 | JS 类比 |
|--------|--------|------|---------|
| `int` | 2 或 4 | -32768 ~ 32767 | `number`（整数部分） |
| `unsigned int` | 2 或 4 | 0 ~ 65535 | `number`（正整数） |
| `long` | 4 | -2147483648 ~ 2147483647 | `number` |
| `float` | 4 | 小数，精度 6-7 位 | `number`（小数） |
| `char` | 1 | 单个字符 | `string[0]` |
| `bool` | 1 | true / false | `boolean` |
| `byte` | 1 | 0 ~ 255 | 没有直接对应 |

> **为什么要在意字节数？** 因为 Arduino 只有 2KB 内存。选错类型会浪费宝贵空间。
> 能用 `byte` 就别用 `int`，能用 `int` 就别用 `long`。

---

### 实验一下（Wokwi）

```cpp
void setup() {
  Serial.begin(9600);   // 初始化串口，波特率 9600，固定写法，先记住就行

  int a = 10;           // 声明整数变量 a，值为 10
  int b = 3;            // 声明整数变量 b，值为 3
  float c = 10.0;       // 注意：必须写 10.0，不能写 10
                        // 写 10 的话 C 会把它当整数，整数除整数结果还是整数

  Serial.println(a / b);  // 输出 3，不是 3.33！
                           // int 除以 int，小数部分直接丢掉（截断，不是四舍五入）
  Serial.println(c / b);  // 输出 3.33，因为 c 是 float，触发小数除法
}

void loop() {}  // loop 里什么都不做，程序只在 setup 里跑一次
```

**这是 JS 开发者最容易踩的坑之一！** JS 里 `10 / 3 = 3.3333`，C 里 `int` 除 `int` 直接截断小数。

---

## 2.3 函数：几乎一样，但要写返回类型

### JS 函数

```js
// JS 函数不需要写返回类型，运行时自动判断
function add(a, b) {
    return a + b;        // 返回两数之和
}

function sayHello() {   // 没有返回值，JS 隐式返回 undefined
    console.log("hello");
}
```

### C 函数

```c
// C 函数必须在函数名前面写清楚返回什么类型
int add(int a, int b) {  // 返回类型 int 写最前面，参数 a、b 也要写类型
    return a + b;         // 返回两数之和，类型必须和声明的 int 匹配
}

void sayHello() {         // void 表示没有返回值，相当于 JS 的 undefined
    Serial.println("hello");  // Arduino 的打印函数，相当于 console.log
}
```

**规则：** 函数名前面写返回类型，参数旁边写参数类型，没返回值写 `void`。

---

### 函数要先声明再使用

JS 有"变量提升"，函数可以在定义前调用：
```js
greet();                              // 没问题！JS 会自动提升函数定义
function greet() { console.log("hi"); }
```

C 没有提升。如果 `loop()` 里调用了 `greet()`，而 `greet()` 定义在后面，会报错。

解决方案：在文件顶部写**函数原型声明**（先告诉编译器这个函数存在）：

```c
// ① 文件顶部：函数原型声明（只写函数签名，不写函数体）
//    作用：提前告诉编译器"这个函数是存在的，参数和返回值是这样"
void greet();

void setup() {}  // setup 里什么都不做

void loop() {
  greet();    // ② 这里调用 greet，因为上面已经声明过，编译器不会报错
}

// ③ 函数的真正实现写在这里，位置在调用之后也没关系
void greet() {
  Serial.println("hi");
}
```

> Arduino 实际上会自动处理这个问题，但了解原理很重要。

---

## 2.4 字符串：C 的字符串很"原始"

JS 的字符串太方便了：
```js
let name = "Alice";
let msg = `Hello, ${name}!`;   // 模板字符串，直接插值
console.log(msg.length);        // 直接取长度，字符串有很多内置方法
```

C 的字符串是**字符数组**，本质上是一堆字符拼在一起，末尾有个 `\0` 表示结束：

```c
char name[] = "Alice";     // 字符数组，编译器自动计算长度（5个字母 + 1个\0 = 6字节）
char name[10] = "Alice";   // 手动指定数组大小为 10，剩余位置填 0
                            // 大小至少要比字符串长度多 1，用来放末尾的 \0 结束符
```

在 Arduino 里，有更方便的 `String` 类（大写 S）：

```c
String name = "Alice";                    // 大写 String，Arduino 封装的字符串类
String msg = "Hello, " + name + "!";     // 可以直接用 + 拼接，和 JS 一样
Serial.println(msg.length());             // 可以取长度，有很多内置方法
```

**嵌入式建议：** 简单场景用 `String`，性能敏感时用 `char[]`。
入门阶段先用 `String`，和 JS 差不多。

---

## 2.5 数组：固定大小，不能动态增加

### JS 数组：随意增删

```js
let arr = [1, 2, 3];
arr.push(4);           // 随时往里加元素，数组自动扩容
console.log(arr[0]);   // 1，下标从 0 开始
```

### C 数组：声明时定好大小，不能变

```c
int arr[5] = {1, 2, 3, 4, 5};  // 声明一个长度为 5 的整数数组，大小固定不能变
int arr[] = {1, 2, 3};          // 不写大小时，编译器自动根据初始值算出长度为 3

Serial.println(arr[0]);  // 输出 1，下标从 0 开始，和 JS 一样
arr[0] = 99;             // 可以修改已有位置的值

// 没有 push()，没有 pop()，声明多大就是多大，不能再变！
```

**重要：C 不做越界检查！**
```c
int arr[3] = {1, 2, 3};
// JS 会给你 undefined，C 直接读那个地址上的随机内存数据
// 轻则得到垃圾值，重则程序崩溃，而且 C 编译器不会提醒你
Serial.println(arr[5]); // 危险！arr 只有 3 个元素，下标 5 已经越界
```

---

## 2.6 条件与循环：基本相同

这部分和 JS 几乎一样，快速过一遍：

```c
// if / else if / else — 写法和 JS 完全一样
if (temperature > 30) {
    Serial.println("太热了");       // 条件为真时执行
} else if (temperature > 20) {
    Serial.println("刚好");         // 第一个条件为假，判断第二个
} else {
    Serial.println("有点冷");       // 所有条件都不满足时执行
}

// for 循环 — 和 JS 完全一样，只是变量要写类型 int
for (int i = 0; i < 10; i++) {  // int i=0 初始化；i<10 继续条件；i++ 每轮递增
    Serial.println(i);            // 依次打印 0 1 2 3 ... 9
}

// while 循环 — 和 JS 完全一样
int count = 0;
while (count < 5) {   // 只要 count 小于 5 就一直循环
    count++;           // 别忘了更新条件变量，否则死循环！
}

// switch — 和 JS 完全一样，每个 case 记得写 break
switch (mode) {
    case 1:                        // 如果 mode == 1
        Serial.println("模式一");
        break;                     // break 跳出 switch，不写会继续执行下一个 case！
    case 2:                        // 如果 mode == 2
        Serial.println("模式二");
        break;
    default:                       // 所有 case 都不匹配时执行，相当于 else
        Serial.println("未知模式");
}
```

---

## 2.7 指针：嵌入式最重要的概念，但入门不用怕

指针是 C 语言最独特的东西，JS 里没有直接对应，但你其实每天都在用类似的东西。

### 先理解"地址"

内存就像一排有编号的格子，每个变量存在某个格子里：

```
地址:  1000  1001  1002  1003  1004
值:    [ 42 ] [  0 ] [  0 ] [ 99 ] [  0 ]
          ↑
        变量 x 存在地址 1000 这个格子里
```

### 指针 = 存地址的变量

```c
int x = 42;       // 普通变量 x，值是 42，假设存在内存地址 1000

int* p = &x;      // 声明指针变量 p
                  // int* 表示"指向 int 的指针"
                  // &x 是"取地址"操作符，得到 x 存放的地址（即 1000）
                  // 所以 p 的值是 1000（地址），而不是 42（值）

Serial.println(x);   // 输出 42，直接读 x 的值
Serial.println(*p);  // 输出 42，*p 是"解引用"，意思是"去 p 存的地址找值"
                     // p 里存着 1000，所以去地址 1000 取值，得到 42

*p = 99;             // 通过指针修改值：去地址 1000，把那里的值改成 99
Serial.println(x);   // 输出 99！x 的值被 *p 改掉了，因为它们指向同一个地址
```

### 你在 JS 里早就用过"指针"了

```js
// JS 的对象传参时传的是"引用"（本质就是地址）
function modify(obj) {
    obj.value = 99;   // 修改了原始对象，因为 obj 和外面的 data 指向同一块内存
}
let data = { value: 42 };
modify(data);
console.log(data.value);  // 99，data 被函数内部改掉了
```

C 的指针就是把这个"引用"明确地写出来。

### 入门阶段什么时候用指针？

在 Arduino 初级阶段，你**很少需要手写指针**。但你会看到这种写法：

```c
// 场景：函数需要同时返回多个值（C 函数只能 return 一个值）
// 解决方案：用指针参数，让函数直接修改外部变量
void getTemperatureAndHumidity(float* temp, float* humidity) {
    // float* temp 表示接收一个指向 float 的指针（即外部变量的地址）
    *temp = 25.3;      // 通过指针修改调用者的变量
    *humidity = 60.0;  // 同上
}

float t, h;                              // 声明两个 float 变量
getTemperatureAndHumidity(&t, &h);       // &t 取 t 的地址传进去
                                         // 函数内部通过地址直接修改了 t 和 h
// 现在 t = 25.3, h = 60.0
```

遇到这种写法不要慌，知道它是"让函数修改外面的变量"就够了。

---

## 2.8 `#define` 和 `const`：常量的两种写法

JS 里：
```js
const LED_PIN = 13;  // JS 用 const 定义常量，简单直接
```

C/Arduino 里有两种写法：

```c
#define LED_PIN 13       // 预处理器替换：编译前把所有 LED_PIN 文字替换成 13
                         // 优点：不占任何内存，编译后就是数字 13，没有变量概念
                         // 推荐用于引脚号、固定配置这类场景

const int LED_PIN = 13;  // 类型安全的常量：有类型检查，会占用少量内存
                         // 更规范，IDE 也能提供更好的代码补全
```

Arduino 习惯用 `#define` 定义引脚号：
```c
#define LED_PIN    13   // LED 接在第 13 号引脚
#define BUTTON_PIN  2   // 按钮接在第 2 号引脚
                        // 好处：改引脚时只改这里，下面代码不用动

void setup() {
    pinMode(LED_PIN, OUTPUT);    // 等价于 pinMode(13, OUTPUT)，编译时自动替换
    pinMode(BUTTON_PIN, INPUT);  // 等价于 pinMode(2, INPUT)
}
```

---

## 2.9 Arduino 独有语法快速熟悉

除了标准 C，Arduino 还提供了一些特有的函数：

```c
// ── 时间相关 ──────────────────────────────────────────
delay(1000);                    // 暂停 1000 毫秒 = 1 秒
                                // 阻塞！暂停期间芯片什么都不能做

unsigned long t = millis();     // 返回芯片开机后经过的毫秒数
                                // 不阻塞，常用于"非阻塞定时"（第5章会详细讲）
                                // 用 unsigned long 是因为数字会很大，long 才放得下

// ── GPIO 控制 ──────────────────────────────────────────
pinMode(13, OUTPUT);            // 把 13 号引脚设置为输出模式（控制它输出电压）
pinMode(2, INPUT);              // 把 2 号引脚设置为输入模式（读取外部电压）

digitalWrite(13, HIGH);         // 让 13 号引脚输出高电平（5V），LED 会亮
digitalWrite(13, LOW);          // 让 13 号引脚输出低电平（0V），LED 会灭

int val = digitalRead(2);       // 读取 2 号引脚的状态，返回 HIGH 或 LOW
                                // HIGH = 检测到高电压（按钮没按），LOW = 低电压（按钮按下）

// ── 模拟量（第5章会详细讲）────────────────────────────
int val = analogRead(A0);       // 读取 A0 引脚的模拟电压，返回 0~1023
                                // 0 对应 0V，1023 对应 5V，中间值对应中间电压

analogWrite(9, 128);            // PWM 输出，值范围 0~255
                                // 0 = 完全关闭，255 = 完全打开，128 ≈ 50% 亮度
                                // 只有带 ~ 符号的引脚（3/5/6/9/10/11）才能用

// ── 串口通信 ───────────────────────────────────────────
Serial.begin(9600);             // 初始化串口，9600 是波特率（每秒传输的符号数）
                                // 必须在 setup() 里调用，且和监视器的波特率要一致

Serial.print("no newline");     // 打印文字，末尾不换行，下次打印紧接在后面
Serial.println("with newline"); // 打印文字，末尾自动换行（相当于加了 \n）

Serial.println(42);             // 打印整数
Serial.println(3.14);           // 打印小数（默认保留 2 位小数）
```

---

## 2.10 综合练习：温度单位转换器

把之前学的所有知识串起来，在 Wokwi 运行这个程序：

```cpp
// ── 函数原型声明（提前告诉编译器这两个函数的存在）──────
float celsiusToFahrenheit(float c);   // 摄氏转华氏，接收 float 返回 float
String getTemperatureLevel(float c);  // 判断温度等级，返回字符串描述

void setup() {
  Serial.begin(9600);                 // 初始化串口
  Serial.println("=== 温度转换器 ===");  // 打印标题

  // 定义一组测试温度（摄氏度），数组大小由初始值自动决定
  float temperatures[] = {0, 20, 25, 37, 100};
  int count = 5;  // 手动记录数组长度（C 数组没有 .length 属性）

  // 遍历每个温度，转换并打印
  for (int i = 0; i < count; i++) {
    float celsius    = temperatures[i];              // 取出当前温度（摄氏）
    float fahrenheit = celsiusToFahrenheit(celsius); // 调用函数转换为华氏
    String level     = getTemperatureLevel(celsius); // 调用函数判断温度等级

    // 分段打印，Serial.print 不换行，Serial.println 最后换行
    Serial.print(celsius);
    Serial.print(" C = ");
    Serial.print(fahrenheit);
    Serial.print(" F  [");
    Serial.print(level);
    Serial.println("]");
  }
}

void loop() {
  // 这个程序只在 setup 里运行一次，loop 里什么都不做
  // 实际嵌入式项目里 loop 才是主角，这里只是演示
}

// 摄氏转华氏公式：F = C × 9/5 + 32
float celsiusToFahrenheit(float c) {
  return c * 9.0 / 5.0 + 32.0;
  // 注意：必须写 9.0 和 5.0，不能写 9 和 5
  // 写整数 9/5 会先做整数除法得到 1，结果就错了
}

// 根据摄氏温度返回对应的文字描述
String getTemperatureLevel(float c) {
  if (c < 0) {
    return "Freezing";      // 冰点以下
  } else if (c < 20) {
    return "Cold";          // 凉爽
  } else if (c < 35) {
    return "Comfortable";   // 舒适
  } else if (c < 40) {
    return "Fever";         // 发烧
  } else {
    return "Danger";        // 危险高温
  }
}
```

**期望输出：**
```
=== 温度转换器 ===
0.00 C = 32.00 F  [Freezing]
20.00 C = 68.00 F  [Cold]
25.00 C = 77.00 F  [Comfortable]
37.00 C = 98.60 F  [Fever]
100.00 C = 212.00 F  [Danger]
```

---

## 动手挑战

**挑战 1（简单）：** 修改上面的程序，让它同时输出开尔文温度（K = C + 273.15）

**挑战 2（中等）：** 写一个函数 `int findMax(int arr[], int size)`，找出数组中的最大值，并在 `setup()` 里测试它：
```c
int data[] = {3, 17, 2, 9, 44, 6};
```

<details>
<summary>挑战 2 参考答案</summary>

```cpp
// 找数组中的最大值
// arr[]  : 传入数组（C 里数组传参实际传的是首元素地址）
// size   : 数组长度，必须手动传入，因为函数内部无法自动知道数组有多长
// 返回值 : 最大值（int 类型）
int findMax(int arr[], int size) {
  int max = arr[0];        // 先假设第一个元素是最大值
  for (int i = 1; i < size; i++) {  // 从第二个开始逐个比较（i 从 1 开始）
    if (arr[i] > max) {
      max = arr[i];        // 发现更大的就更新 max
    }
  }
  return max;              // 返回找到的最大值
}

void setup() {
  Serial.begin(9600);
  int data[] = {3, 17, 2, 9, 44, 6};  // 测试数组
  int result = findMax(data, 6);        // 传入数组和长度 6
  Serial.println(result);               // 输出 44
}

void loop() {}
```

</details>

---

## 避坑指南

**坑 1：整数除法截断**
```c
int a = 10 / 3;      // 结果是 3，不是 3.33！两个 int 相除，小数直接丢弃
float b = 10 / 3;    // 结果还是 3.0！右边先算出整数 3，再赋值给 float
float c = 10.0 / 3;  // 结果是 3.33，正确！只要有一个操作数是 float 就会做小数除法
```

**坑 2：忘了分号**
C 里每条语句结尾必须有 `;`，漏了会报一个莫名其妙的编译错误（错误往往指向下一行）。

**坑 3：= 和 == 搞混**
```c
if (x = 5) { }   // 这是赋值！把 5 赋给 x，然后判断 x（非零即真），永远为真
if (x == 5) { }  // 这才是比较，判断 x 是否等于 5
```
技巧：把常量写左边 `if (5 == x)`，写成 `if (5 = x)` 编译器会报错，能帮助发现问题。

**坑 4：数组越界不报错**
```c
int arr[3] = {1, 2, 3};
arr[10] = 99;  // 编译不报错，运行时悄悄写坏其他内存，导致奇怪的 bug，极难排查
```

---

## 本章小结

| 概念 | JS | C |
|------|----|----|
| 变量 | `let x = 1` | `int x = 1` |
| 函数 | `function f(a)` | `int f(int a)` |
| 无返回值函数 | 隐式 | `void f()` |
| 字符串 | `"hello"` | `char[]` 或 `String` |
| 数组 | 动态，有 `.length` | 固定大小，手动记长度 |
| 常量 | `const` | `#define` 或 `const` |
| 打印 | `console.log()` | `Serial.println()` |
| 引用传递 | 对象自动引用 | 指针 `*` `&` |

---

## 下一章预告

**第 03 章 — 认识你的第一块板子：Arduino Uno**

语言学完了，该认识我们的"硬件搭档"了。下一章你会知道：
- Arduino Uno 上每个引脚是干什么的
- 面包板怎么用（不会焊接也没关系）
- 如何搭建你的第一个电路（LED + 电阻）
- 欧姆定律：你不需要成为电气工程师，但这三个字母要认识

---

> 告诉我 **"我想学第 03 章"** 继续 →
