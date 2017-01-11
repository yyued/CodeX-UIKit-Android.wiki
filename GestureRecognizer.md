# Base

状态标记有以下六种

* Possible = 0
* Began = 1
* Changed = 2
* Ended = 3
* Cancelled = 4,
* Failed = 5,

1. 所有 GestureRecognizer 初始状态均为 Possible。
2. 某一 GestureRecognizer 被标记为 Failed 后，该 GestureRecognizer 在该次事件循环中会被踢出循环链。
3. 某一 GestureRecognizer 被标记为 Began 后，其余 GestureRecognizer 均被标记为 Failed。
4. 一旦 GestureRecognizer 被标记为 Ended 后，事件循环结束，所有 GestureRecognizer 重新被标记为 Possible。

## Tap

### 识别规则
* Touch Down 时记录初始位置。
* Touch Move 时记录 move 位置，一旦 move 超出 x-22,x+22,y-22,y+22 矩阵时，标记为 Failed。
* Touch Up 时记录终止位置，与 Touch Down 时记录的位置比较，如果在 x-22,x+22,y-22,y+22 矩阵内，标记为 Ended，否则标记为 Failed。
* 要求多次点击时，两次识别完成之间不得大于 0.3s 有效。

### 事件发送
* Touch Up & Ended 时触发 Action，发送 Ended 事件。

## LongPress

### 识别规则 
* 只能识别一次点击
* Touch Down 时记录位置，设置计时器（计时终点为 minimumPressDuration, default is 0.5s）。
* Touch Move 时记录 move 位置，一旦 move 超出 x-f,x+f,y-f,y+f 矩阵时，标记为 Failed。(f = allowableMovement, default is 10.)
* 除非除记为 Failed，当计时器结束时，标记为 Began。

### 后续事件
* Touch Move 时标记为 Changed。
* Touch Up 时标记为 Ended。

### 事件发送
* 发送 Began / Changed / Ended 三种事件。

## Pan

### 识别规则 
* Touch Down 时记录位置
* Touch Move 时记录 move 位置，一旦 move 超出 x-22,x+22,y-22,y+22 矩阵时，标记为 Began。

### 后续事件
* Touch Move 时标记为 Changed。
* Touch Up 时标记为 Ended。

### 事件发送
* 发送 Began / Changed / Ended 三种事件。

### 附加属性
* velocity (Point/Second)

## Swipe

### 识别规则
* Touch Down 时记录位置
* Touch Move 时记录 move 位置以及时间，计算 （位置 / 时间），与标准值对比，大于标准值时，标记为 Ended。
* 标准值参考 Direction, Up = Y (-44.0 / 1.0) Direction; Up = Y (+44.0 / 1.0); Direction, Left = X (-44.0 / 1.0);  Direction, Right = X (+44.0 / 1.0)。
* 当同时存在 Pan 手势时，优先识别 Pan。

### 事件发送
* 发送 Ended 事件

## Pinch

### 识别规则
* Touch Down 时记录位置，如果手指数目不等于 2 时，标记为 Failed。
* Touch Move 时记录 move 位置，一旦任一手指 move 超出 x-22,x+22,y-22,y+22 矩阵时，标记为 Began。

### 后续事件
* Touch Move 时标记为 Changed。
* Touch Up 时标记为 Ended。

### 事件发送
* 发送 Began / Changed / Ended 三种事件。

### 附加属性
* scale (Point/Screen.frame)

## Rotate

### 识别规则
* Touch Down 时记录位置，如果手指数目不等于 2 时，标记为 Failed。
* Touch Move 时记录 move 位置，一旦任一手指 move 沿标准圆路径移动时，标记为 Began。

### 后续事件
* Touch Move 时标记为 Changed。
* Touch Up 时标记为 Ended。

### 事件发送
* 发送 Began / Changed / Ended 三种事件。

### 附加属性
* rotate (Radius/Second)