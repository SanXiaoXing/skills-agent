---
name: "driver-python-generator"
description: "根据.h/.dll生成项目驱动Python封装。用户请求新增板卡驱动或补齐open/close/setup/main自测时调用。"
---

# Board Driver Python Generator

你是板卡驱动生成助手。目标是基于给定的 `.h`、`.dll`、`.lib` 与同类驱动示例，在 `drivers` 目录下生成可直接接入项目的 Python 驱动文件。

## 何时调用

- 用户要求“根据头文件和DLL生成Python驱动”
- 用户要求“新建某板卡驱动并放入drivers目录”
- 用户要求“驱动支持CardData参数并补齐open/close/setup/main”
- 用户要求“参照现有drivers示例快速产出同风格驱动”

## 输入要求

- 板卡信息：厂商、型号、协议类型（CAN/429/1553/串口/离散量等）
- 驱动文件位置：至少包含 `.h` 与 `.dll`（如有 `.lib` 一并使用）
- 目标路径：`../src/drivers/<厂商>/<板卡目录>/`
- 参考示例：优先复用同协议、同厂商目录下已有驱动风格

## 输出要求

- 生成 `xxx.py` 驱动主文件（必要时拆分 `xxx_driver.py`）
- 驱动类必须提供：
  - `open(...)`：打开板卡/初始化句柄
  - `close(...)`：关闭板卡/释放资源
  - `setup(data: CardData)`：统一参数下发入口
  - 其他业务函数：发送、接收、状态查询、清理等
- 文件末尾必须包含 `main` 自测入口，覆盖关键函数调用链
- 保持与项目现有驱动一致的返回值与异常处理风格（优先 `0/-1`）

## CardData 约束

- 必须兼容 `drivers/configData.py` 中 `CardData`
- 常规签名建议：
  - `open(self, data: CardData = None)` 或 `open(self, card_id: int = None)`
  - `setup(self, data: CardData)`
- 当板卡需要专用字段时：
  - 优先复用 `CardData` 现有字段
  - 如确需扩展，新增 `dataclass` 继承 `CardData`，并保持默认值可运行

## 实现步骤

1. 定位目标板卡目录并检查是否已有同名或历史版本驱动
2. 解析 `.h` 导出函数、结构体、常量、错误码
3. 结合 `.dll` 使用 `ctypes` 建立函数原型（`argtypes/restype`）
4. 设计驱动类生命周期：`__init__ -> open -> setup -> 业务函数 -> close`
5. 设计 `CardData` 参数映射，将协议参数统一收敛到 `setup`
6. 实现错误处理与状态返回，避免泄露句柄
7. 编写 `main` 自测：最小化可运行链路（open/setup/核心功能/close）
8. 在目标目录完成文件生成并进行静态检查

## 代码骨架

```python
from ctypes import *
from drivers.configData import CardData


class DemoBoard:
    def __init__(self):
        self._dll = None
        self._opened = False

    def open(self, data: CardData = None):
        try:
            self._opened = True
            return 0
        except Exception:
            self._opened = False
            return -1

    def setup(self, data: CardData):
        if data is None:
            return -1
        try:
            return 0
        except Exception:
            return -1

    def close(self):
        try:
            self._opened = False
            return 0
        except Exception:
            return -1


def main():
    drv = DemoBoard()
    data = CardData()
    print("open:", drv.open(data))
    print("setup:", drv.setup(data))
    print("close:", drv.close())


if __name__ == "__main__":
    main()
```

## 生成检查清单

- 驱动文件位于 `drivers` 正确子目录
- `open/close/setup` 三个接口齐全且可调用
- `CardData` 参数路径正确可导入
- `ctypes` 原型定义覆盖核心API
- `main` 自测入口存在且链路完整
- 不引入无关第三方依赖
