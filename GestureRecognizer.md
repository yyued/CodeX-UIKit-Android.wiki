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
Touch Down 时记录初始位置，Touch Move 时记录 move 位置，一旦 move 超出 x-22,x22,y-22,y22 矩阵时，标记为 Failed。
Touch Up 时记录终止位置，与 Touch Down 时记录的位置比较，如果在 x-22,x22,y-22,y22 矩阵内，标记为 Ended，否则标记为 Failed。
### 事件发送
Touch Up & Ended 时触发 Action，发送 Ended 事件。