# 实战：基于 QMT 的最小策略模板

> 适用对象：有开发经验的高级程序员
> 目标：从零开始，基于 QMT Python API 搭建一个可实盘运行的最小策略

---

## 目录

1. [前置准备](#1-前置准备)
2. [策略架构概览](#2-策略架构概览)
3. [完整策略实现：双均线交叉](#3-完整策略实现双均线交叉)
4. [策略回测框架](#4-策略回测框架)
5. [接入实盘](#5-接入实盘)
6. [策略配置化](#6-策略配置化)
7. [常见问题](#7-常见问题)

---

## 1. 前置准备

### 1.1 什么是 QMT

QMT（Quantitative Market Trading）是迅投科技开发的量化交易终端，国内约 70+ 家券商支持。

**QMT 的两种使用方式**：

| 模式 | 说明 | 策略存放 | 适合人群 |
|------|------|---------|---------|
| **QMT 客户端** | 迅投提供的 GUI 终端，内置 Python 编辑器 | 本地 | 快速上手调试 |
| **MiniQMT** | 独立 Python 库，可在任何 Python IDE 中运行 | 本地 | 开发者，自由度高 |

推荐使用 **MiniQMT 模式**，因为你可以使用自己熟悉的 IDE（PyCharm、VS Code），并且可以利用完整的 Python 生态。

### 1.2 环境准备

```bash
# 安装 QMT Python 库（由券商提供 QMT 安装包）
# 在 QMT 安装目录下的 bin/x64/ 中找到 Python 环境
# 或使用 MiniQMT 独立 SDK

# 查看 QMT Python API 文档
# http://qmt.ptradeapi.com/
```

### 1.3 QMT Python API 核心对象

```python
from xtquant import xtdata        # 数据接口
from xtquant import xttrader      # 交易接口
from xtquant.xttype import StockAccount  # 账户类型
```

| 模块 | 功能 | 关键函数 |
|------|------|---------|
| `xtdata` | 获取行情数据 | `get_market_data()`, `get_local_data()`, `subscribe_quote()` |
| `xttrader` | 交易接口 | `order_stock()`, `cancel_order()`, `query_position()` |
| `StockAccount` | 账户信息 | 账户类型（普通/信用） |

---

## 2. 策略架构概览

### 2.1 最小策略的代码结构

```
my_quant_strategy/
├── config.yaml              # 策略配置
├── main.py                  # 入口
├── strategy.py              # 策略逻辑
├── data_provider.py         # 数据获取
├── trade_manager.py         # 交易管理
└── utils.py                 # 工具函数
```

### 2.2 策略运行循环

```python
# 策略主循环（伪代码）
def main():
    # 1. 初始化
    config = load_config('config.yaml')
    account = StockAccount(config['account_id'])
    trader = XtQuantTrader(account)
    trader.start()

    # 2. 主循环
    while True:
        # 获取最新行情
        data = get_market_data(stock_list)

        # 计算信号
        signal = generate_signal(data)

        # 执行交易
        if signal is not None:
            execute_trade(trader, signal)

        # 等待下一次执行
        time.sleep(config['interval_seconds'])
```

---

## 3. 完整策略实现：双均线交叉

这是一个可直接运行的模板，替换掉券商 API 部分即可在你的环境中测试。

### 3.1 config.yaml

```yaml
# config.yaml
strategy:
  name: "ma_cross"
  version: "1.0.0"
  interval: 60         # 运行间隔（秒）

  params:
    fast_ma: 5          # 快线周期
    slow_ma: 20         # 慢线周期
    position_pct: 0.5   # 每次开仓比例（总资金的 50%）

  universe:
    - "000300.SH"       # 沪深 300 ETF
    - "510050.SH"       # 上证 50 ETF

  risk:
    max_daily_loss: 0.02       # 单日最大亏损 2%
    max_position_ratio: 0.2    # 单品种最大仓位 20%

  broker:
    type: "simulation"         # simulation / qmt / xtp
    account_id: "your_account"

  logging:
    level: "INFO"
    file: "logs/strategy.log"
```

### 3.2 strategy.py — 策略逻辑

```python
"""
strategy.py — 双均线交叉策略

逻辑：
- 计算 fast_ma 和 slow_ma
- 当 fast_ma 上穿 slow_ma 时买入
- 当 fast_ma 下穿 slow_ma 时卖出
- 每次操作按 position_pct 比例调整仓位
"""

import pandas as pd
import numpy as np
from dataclasses import dataclass
from typing import Optional


@dataclass
class Signal:
    """交易信号"""
    stock: str
    action: str        # 'buy' / 'sell' / 'hold'
    price: float
    volume: int
    reason: str = ''


class MACrossStrategy:
    """双均线交叉策略"""

    def __init__(self, config: dict):
        self.fast_ma = config['params']['fast_ma']
        self.slow_ma = config['params']['slow_ma']
        self.position_pct = config['params']['position_pct']
        self.universe = config['universe']

        # 上一个 bar 的状态，用于判断交叉
        self._prev_fast = None
        self._prev_slow = None

    def calculate_ma(self, close_series: pd.Series, period: int) -> float:
        """计算移动平均线"""
        if len(close_series) < period:
            return close_series.iloc[-1]
        return close_series.tail(period).mean()

    def generate_signal(self, data: pd.DataFrame,
                       current_position: dict) -> Optional[Signal]:
        """
        根据行情数据生成交易信号

        Args:
            data: DataFrame with 'close' column
            current_position: {stock_code: volume}

        Returns:
            Signal or None
        """
        close = data['close']

        # 计算均线
        fast = self.calculate_ma(close, self.fast_ma)
        slow = self.calculate_ma(close, self.slow_ma)

        if self._prev_fast is None or self._prev_slow is None:
            # 初始化，首次运行不产生信号
            self._prev_fast = fast
            self._prev_slow = slow
            return None

        signal = None
        stock_code = self.universe[0] if self.universe else None

        if stock_code:
            # 判断金叉死叉
            prev_cross = self._prev_fast >= self._prev_slow
            curr_cross = fast >= slow

            if prev_cross is False and curr_cross is True:
                # 金叉：买入
                signal = Signal(
                    stock=stock_code,
                    action='buy',
                    price=close.iloc[-1],
                    volume=0,  # volume 在 trade_manager 中计算
                    reason=f"MA金叉: fast={fast:.2f}, slow={slow:.2f}"
                )

            elif prev_cross is True and curr_cross is False:
                # 死叉：卖出
                signal = Signal(
                    stock=stock_code,
                    action='sell',
                    price=close.iloc[-1],
                    volume=0,
                    reason=f"MA死叉: fast={fast:.2f}, slow={slow:.2f}"
                )

        # 更新状态
        self._prev_fast = fast
        self._prev_slow = slow

        return signal
```

### 3.3 data_provider.py — 数据获取

```python
"""
data_provider.py — 数据获取层

支持两种模式：
1. 模拟模式（从本地 CSV/Parquet 加载）
2. 实盘模式（从 QMT xtdata 获取）
"""

import pandas as pd
import numpy as np
from abc import ABC, abstractmethod
from typing import Optional


class DataProvider(ABC):
    """数据提供者基类"""

    @abstractmethod
    def get_bars(self, stock_code: str, count: int,
                 period: str = '1d') -> pd.DataFrame:
        """获取 K 线数据"""
        pass

    @abstractmethod
    def get_realtime_price(self, stock_code: str) -> float:
        """获取实时价格"""
        pass


class SimulationDataProvider(DataProvider):
    """模拟数据源（用于回测和调试）"""

    def __init__(self, data_path: str):
        # 加载本地数据
        self.cache = {}

    def get_bars(self, stock_code: str, count: int,
                 period: str = '1d') -> pd.DataFrame:
        """从本地文件加载数据"""
        # 模拟：生成随机价格数据用于测试
        np.random.seed(42)
        dates = pd.date_range(end=pd.Timestamp.now(),
                              periods=count, freq='D')
        prices = 100 + np.cumsum(np.random.randn(count)) * 2
        return pd.DataFrame({
            'close': prices,
            'open': prices * 0.99,
            'high': prices * 1.02,
            'low': prices * 0.99,
            'volume': np.random.randint(1000, 10000, count),
        }, index=dates)

    def get_realtime_price(self, stock_code: str) -> float:
        return 100.0  # mock 价格


class QMTDataProvider(DataProvider):
    """QMT 实盘数据源"""

    def __init__(self, account):
        from xtquant import xtdata
        self.xtdata = xtdata
        # 连接行情服务器
        self.xtdata.connect()

    def get_bars(self, stock_code: str, count: int,
                 period: str = '1d') -> pd.DataFrame:
        """
        从 QMT 获取历史 K 线

        period: '1d' / '1m' / '5m' 等
        """
        fields = ['open', 'high', 'low', 'close', 'volume', 'amount']
        data = self.xtdata.get_local_data(
            fields=fields,
            stock_code=[stock_code],
            period=period,
            count=count,
        )
        if stock_code in data:
            df = pd.DataFrame(data[stock_code])
            df['close'] = df['close'].astype(float)
            return df
        return pd.DataFrame()

    def get_realtime_price(self, stock_code: str) -> float:
        """获取实时价格"""
        quote = self.xtdata.get_full_tick([stock_code])
        if stock_code in quote:
            return quote[stock_code]['lastPrice']
        return 0.0
```

### 3.4 trade_manager.py — 交易管理

```python
"""
trade_manager.py — 交易执行层

负责：仓位管理、订单执行、风控检查、交易记录
"""

import pandas as pd
from datetime import datetime
from typing import Optional


class Position:
    """持仓信息"""
    def __init__(self, stock: str, volume: int = 0,
                 cost_price: float = 0.0):
        self.stock = stock
        self.volume = volume        # 持仓数量
        self.cost_price = cost_price  # 持仓成本
        self.current_price = 0.0

    @property
    def market_value(self):
        return self.volume * self.current_price

    @property
    def pnl(self):
        return (self.current_price - self.cost_price) * self.volume

    @property
    def pnl_pct(self):
        if self.cost_price == 0:
            return 0
        return (self.current_price / self.cost_price - 1)


class TradeManager:
    """交易管理器"""

    def __init__(self, config: dict, broker=None):
        self.config = config
        self.broker = broker                    # 券商接口
        self.positions: dict[str, Position] = {}  # 持仓
        self.trades = []                          # 成交记录
        self.initial_capital = config.get('initial_capital', 100000)
        self.current_capital = self.initial_capital

    def execute_signal(self, signal) -> bool:
        """
        执行交易信号

        Args:
            signal: Signal 对象

        Returns:
            是否成功执行
        """
        if signal.action == 'hold':
            return False

        # 1. 计算交易量
        if signal.action == 'buy':
            # 用总资金的 position_pct 买入
            amount = self.current_capital * self.config['params']['position_pct']
            volume = int(amount / signal.price / 100) * 100  # 按 100 股取整
            signal.volume = volume

        elif signal.action == 'sell':
            # 卖出全部持仓
            pos = self.positions.get(signal.stock)
            if pos and pos.volume > 0:
                signal.volume = pos.volume
            else:
                return False  # 没有持仓可卖

        # 2. 风控检查
        if not self._risk_check(signal):
            return False

        # 3. 执行交易
        if self.broker:
            try:
                # 调用券商 API
                self.broker.order_stock(
                    signal.stock,
                    signal.action,
                    signal.price,
                    signal.volume,
                )
            except Exception as e:
                print(f"交易失败: {e}")
                return False

        # 4. 更新持仓
        self._update_position(signal)

        # 5. 记录成交
        self._record_trade(signal)

        print(f"[{datetime.now()}] {signal.reason}")
        print(f"  执行: {signal.action} {signal.stock} "
              f"{signal.volume}股 @ {signal.price:.2f}")

        return True

    def _risk_check(self, signal) -> bool:
        """风控检查"""
        # 买入时检查资金是否充足
        if signal.action == 'buy':
            cost = signal.price * signal.volume
            if cost > self.current_capital:
                print(f"风控拒绝: 资金不足 ({cost:.0f} > {self.current_capital:.0f})")
                return False

        # 检查单品种集中度
        pos = self.positions.get(signal.stock)
        if signal.action == 'buy' and pos:
            new_value = signal.price * signal.volume
            total = self.current_capital + sum(
                p.market_value for p in self.positions.values()
            )
            if total > 0:
                ratio = (pos.market_value + new_value) / total
                max_ratio = self.config['risk']['max_position_ratio']
                if ratio > max_ratio:
                    print(f"风控拒绝: 集中度过高 ({ratio:.1%} > {max_ratio:.0%})")
                    return False

        return True

    def _update_position(self, signal):
        """更新持仓"""
        if signal.stock not in self.positions:
            self.positions[signal.stock] = Position(signal.stock)

        pos = self.positions[signal.stock]
        if signal.action == 'buy':
            # 更新持仓均价
            total_cost = pos.cost_price * pos.volume + signal.price * signal.volume
            pos.volume += signal.volume
            pos.cost_price = total_cost / pos.volume if pos.volume > 0 else 0
            self.current_capital -= signal.price * signal.volume

        elif signal.action == 'sell':
            self.current_capital += signal.price * signal.volume
            pos.volume -= signal.volume

    def _record_trade(self, signal):
        """记录交易"""
        trade = {
            'time': datetime.now(),
            'stock': signal.stock,
            'action': signal.action,
            'price': signal.price,
            'volume': signal.volume,
            'reason': signal.reason,
        }
        self.trades.append(trade)

    def get_total_assets(self) -> float:
        """总资产 = 资金 + 持仓市值"""
        position_value = sum(p.market_value for p in self.positions.values())
        return self.current_capital + position_value

    def get_daily_pnl(self) -> float:
        """当日盈亏"""
        total_pnl = sum(p.pnl for p in self.positions.values())
        return total_pnl

    def get_summary(self) -> dict:
        """获取账户概要"""
        return {
            'total_assets': self.get_total_assets(),
            'cash': self.current_capital,
            'position_value': sum(p.market_value for p in self.positions.values()),
            'total_pnl': sum(p.pnl for p in self.positions.values()),
            'trade_count': len(self.trades),
            'positions': {s: {
                'volume': p.volume,
                'cost': p.cost_price,
                'price': p.current_price,
                'pnl_pct': p.pnl_pct,
            } for s, p in self.positions.items()},
        }
```

### 3.5 main.py — 入口

```python
"""
main.py — 策略入口

用法：
    python main.py                  # 模拟模式（无需券商）
    python main.py --mode real      # 实盘模式（需要 QMT）
"""

import time
import yaml
import argparse
import logging
from datetime import datetime

from strategy import MACrossStrategy
from data_provider import SimulationDataProvider, QMTDataProvider
from trade_manager import TradeManager


def load_config(path: str = 'config.yaml') -> dict:
    """加载 YAML 配置文件"""
    with open(path, 'r', encoding='utf-8') as f:
        return yaml.safe_load(f)


def setup_logging(config: dict):
    """配置日志"""
    log_config = config.get('logging', {})
    level = getattr(logging, log_config.get('level', 'INFO'))
    log_file = log_config.get('file', 'logs/strategy.log')

    logging.basicConfig(
        level=level,
        format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
        handlers=[
            logging.FileHandler(log_file),
            logging.StreamHandler(),
        ]
    )


def run_once(strategy, data_provider, trade_manager, config):
    """单次运行循环"""
    for stock_code in config['universe']:
        # 1. 获取数据
        bars = data_provider.get_bars(
            stock_code,
            count=config['params']['slow_ma'] + 10,
            period='1d',
        )
        if bars.empty:
            continue

        # 2. 获取当前持仓
        current_pos = {}
        pos = trade_manager.positions.get(stock_code)
        if pos:
            current_pos[stock_code] = pos.volume

        # 3. 生成信号
        signal = strategy.generate_signal(bars, current_pos)

        # 4. 执行交易
        if signal is not None:
            trade_manager.execute_signal(signal)

    # 5. 更新持仓价格
    for stock_code in config['universe']:
        price = data_provider.get_realtime_price(stock_code)
        if stock_code in trade_manager.positions:
            trade_manager.positions[stock_code].current_price = price


def main():
    parser = argparse.ArgumentParser(description='双均线量化策略')
    parser.add_argument('--mode', choices=['sim', 'real'],
                       default='sim', help='运行模式')
    parser.add_argument('--config', default='config.yaml',
                       help='配置文件路径')
    args = parser.parse_args()

    # 加载配置
    config = load_config(args.config)
    setup_logging(config)

    logger = logging.getLogger(__name__)
    logger.info(f"策略启动: {config['strategy']['name']} v{config['strategy']['version']}")
    logger.info(f"运行模式: {args.mode}")

    # 初始化数据源
    if args.mode == 'real':
        # TODO: 初始化 QMT 连接
        data_provider = SimulationDataProvider('data/')
    else:
        data_provider = SimulationDataProvider('data/')

    # 初始化策略
    strategy = MACrossStrategy(config)

    # 初始化交易管理器
    trade_manager = TradeManager(config)

    # 主循环
    interval = config['strategy'].get('interval', 60)
    logger.info(f"策略运行间隔: {interval} 秒")

    try:
        while True:
            run_once(strategy, data_provider, trade_manager, config)

            # 打印每日摘要
            summary = trade_manager.get_summary()
            logger.info(f"总资产: {summary['total_assets']:.2f} | "
                       f"现金: {summary['cash']:.2f} | "
                       f"交易次数: {summary['trade_count']}")

            time.sleep(interval)

    except KeyboardInterrupt:
        logger.info("策略停止")
        # 输出最终报告
        summary = trade_manager.get_summary()
        print(f"\n=== 策略运行报告 ===")
        print(f"总资产: {summary['total_assets']:.2f}")
        print(f"总交易次数: {summary['trade_count']}")
        for stock, pos_info in summary['positions'].items():
            print(f"  {stock}: {pos_info['volume']}股, "
                 f"收益: {pos_info['pnl_pct']:.2%}")
        print(f"===================")


if __name__ == '__main__':
    main()
```

---

## 4. 策略回测框架

### 4.1 在数据源上做回测

只需将 `data_provider` 替换为历史数据源，即可将同一个策略用于回测：

```python
"""
backtest.py — 使用与实盘完全相同的 strategy 做回测
"""

import pandas as pd
from strategy import MACrossStrategy
from trade_manager import TradeManager


def run_backtest(config: dict, historical_data: pd.DataFrame):
    """
    回测：将历史数据逐日喂给策略

    Args:
        config: 策略配置
        historical_data: 历史数据，index=date, columns=[close, open, ...]

    Returns:
        trade_manager: 包含交易记录和最终资产
    """
    strategy = MACrossStrategy(config)
    trade_manager = TradeManager(config)

    for date, row in historical_data.iterrows():
        # 用当天数据模拟
        bars = historical_data.loc[:date].tail(config['params']['slow_ma'] + 10)

        # 生成信号
        signal = strategy.generate_signal(bars, {})
        if signal is not None:
            trade_manager.execute_signal(signal)

        # 更新持仓价格
        for stock in config['universe']:
            if stock in trade_manager.positions:
                trade_manager.positions[stock].current_price = row['close']

    return trade_manager


if __name__ == '__main__':
    import yaml

    with open('config.yaml') as f:
        config = yaml.safe_load(f)

    # 加载历史数据（这里应替换为真实数据）
    dates = pd.date_range('2024-01-01', '2026-07-10', freq='D')
    np.random.seed(42)
    prices = 100 + np.cumsum(np.random.randn(len(dates))) * 2
    data = pd.DataFrame({
        'close': prices,
        'open': prices * 0.99,
        'high': prices * 1.02,
        'low': prices * 0.99,
    }, index=dates)

    result = run_backtest(config, data)
    print(result.get_summary())
```

### 4.2 运行

```bash
# 模拟模式
python main.py --mode sim

# 回测模式
python backtest.py
```

---

## 5. 接入实盘

### 5.1 QMT 实盘接入流程

```
1. 联系券商客户经理开通 QMT 权限
   └─ 准备：身份证 + 银行卡 + 证券账户
   └─ 门槛：10-100 万（因券商而异）
   └─ 佣金：谈量化专用佣金（万 0.854）

2. 下载 QMT 客户端并安装
   └─ 登录验证账户权限是否开通

3. 获取 API 凭证
   └─ account_id（资金账号）
   └─ 不需要密码（QMT 客户端登录后，API 自动识别）

4. 运行策略
   └─ 方式 A：在 QMT 客户端内置 Python 编辑器中运行
   └─ 方式 B：使用 MiniQMT 独立运行（推荐）
```

### 5.2 QMT 实盘代码示例

```python
from xtquant.xttrader import XtQuantTrader
from xtquant.xttype import StockAccount
from xtquant import xtdata

# 初始化
account = StockAccount('your_account_id')
trader = XtQuantTrader('path/to/qmt', session_id=12345)
trader.start()

# 订阅数据
xtdata.subscribe_quote(['000300.SH'], period='1d')

# 下单
order_id = trader.order_stock(
    account,
    '000300.SH',      # 股票代码
    0,                # 0=买入, 1=卖出
    1000,             # 数量
    4000.0,           # 价格
    'limit',          # 订单类型
    0,                # 策略 ID
    'my_strategy'     # 策略名称
)
print(f"订单已提交: {order_id}")

# 查询持仓
positions = trader.query_stock_positions(account)
for pos in positions:
    print(f"{pos.stock_code}: {pos.volume} 股，成本 {pos.open_price}")

# 清理
trader.stop()
```

---

## 6. 策略配置化

### 6.1 用 YAML 管理所有策略

```yaml
# config/ active_strategies.yaml

strategies:
  ma_cross_etf:
    module: "strategies.ma_cross"
    class: "MACrossStrategy"
    active: true
    config:
      universe: ["510050.SH", "510300.SH"]
      params:
        fast_ma: 10
        slow_ma: 30
        position_pct: 0.3
      risk:
        max_daily_loss: 0.02

  reversal_stock:
    module: "strategies.reversal"
    class: "ReversalStrategy"
    active: false  # 模拟中，未上线
    config:
      universe: []
      params:
        lookback: 20
```

### 6.2 策略启动器

```python
# run.py — 根据配置文件启动所有策略
import yaml
import importlib


def load_strategy(config_path):
    with open(config_path) as f:
        all_strategies = yaml.safe_load(f)['strategies']

    for name, spec in all_strategies.items():
        if not spec.get('active', False):
            print(f"跳过 {name}（未激活）")
            continue

        module = importlib.import_module(spec['module'])
        cls = getattr(module, spec['class'])
        strategy = cls(spec['config'])
        print(f"启动策略: {name}")

        # TODO: 每个策略在独立进程中运行
        # from multiprocessing import Process
        # p = Process(target=run_loop, args=(strategy,))
        # p.start()
```

---

## 7. 常见问题

### 7.1 QMT 相关

**Q: QMT 客户端和 MiniQMT 有什么区别？**

A: QMT 客户端是带 GUI 的终端，可以在内置编辑器中编写策略。MiniQMT 是独立的 Python SDK，可以在任何 IDE 中调用，自由度更高。推荐开发能力强的用户使用 MiniQMT。

**Q: 需要多少资金才能开通 QMT？**

A: 国金证券 10 万起，华泰/国泰君安等 50-100 万起。资金放在账户里可以用来交易，不是收费。

**Q: QMT 支持哪些券商？**

A: 约 70+ 家，包括国金、华泰、中信、国泰君安、银河、招商、广发等。

### 7.2 策略开发相关

**Q: 可以在 macOS/Linux 上使用 QMT 吗？**

A: QMT 客户端只支持 Windows。但 MiniQMT 的 Python SDK 可以在 macOS/Linux 上运行（需要复制 SDK 文件）。或者可以购买一台 Windows 云服务器专门运行策略。

**Q: 如何从历史回测切换到实盘？**

A: 只需要将 `DataProvider` 从 `SimulationDataProvider` 切换到 `QMTDataProvider`，策略代码完全不需要改动。这是本模板的设计原则。

**Q: 策略运行需要 7×24 开机吗？**

A: 如果使用 PTrade（策略在券商服务器运行），不需要。如果使用 QMT 本地模式，需要一台 7×24 运行的电脑/云服务器。

### 7.3 最小启动清单

- [ ] 联系券商客户经理开通 QMT 权限
- [ ] 谈好量化专用佣金（万 0.854）
- [ ] 安装 QMT 客户端
- [ ] 在模拟交易中运行策略（至少 1 个月）
- [ ] 确认策略在模拟盘中稳定
- [ ] 切换到实盘，初始资金不超过总资金的 5%
- [ ] 设置告警（钉钉/Telegram）
- [ ] 持续监控并迭代

---

> **下一篇**：返回 [量化交易入门研究.md](../量化交易入门研究.md)
