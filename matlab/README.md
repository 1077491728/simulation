# Matlab Simulink 仿真项目

> **⚠️ 个人学习项目** - 本仓库为个人学习电力电子过程中的 Matlab/Simulink 仿真文件，仿真结果仅供参考，不保证准确性和可靠性。

Matlab/Simulink 电力电子仿真项目集合，涵盖 VSG、PFC、整流器、逆变器等常见电力电子电路仿真。

## 关于本库

### 📚 项目定位

**电力电子 Matlab/Simulink 仿真学习库**

这是我个人学习电力电子过程中整理的仿真文件，包含各类电力电子电路的 Simulink 仿真模型。

### 🎯 适用人群

- 电力电子学习者
- Matlab/Simulink 仿真入门者
- 电气工程专业学生

### 📊 库统计

- **仿真文件**：13个
  - 🔸 VSG（虚拟同步机）仿真
  - 🔸 PFC（功率因数校正）仿真
  - 🔸 PWM 整流器仿真
  - 🔸 DC-AC 逆变器仿真
  - 🔸 Vienna 整流器仿真
  - 🔸 PLL（锁相环）仿真
- **仿真平台**：Matlab/Simulink

### ⚠️ 免责声明

- 本库仿真文件为个人学习整理
- **仿真结果仅供参考，不保证准确性和可靠性**
- **不保证适用于任何实际工程应用**
- **不保证仿真参数的合理性**
- 使用本库内容造成的任何问题，作者不承担责任
- 仅供学习参考，请勿用于生产环境

### 📮 联系方式

- GitHub Issue：https://github.com/1077491728/matlab-simulations/issues

## 仿真文件列表

### VSG（虚拟同步机）

| 文件 | 说明 | 备注 |
|------|------|------|
| AC_VSG.slx | AC 侧 VSG 仿真 | 学习用 |
| AC_AC_VSG.slx | AC-AC VSG 仿真 | 学习用 |

### PFC（功率因数校正）

| 文件 | 说明 | 备注 |
|------|------|------|
| PFC.slx | PFC 仿真 | 学习用 |
| pfcboost.slx | PFC Boost 仿真 | 学习用 |

### 整流器

| 文件 | 说明 | 备注 |
|------|------|------|
| CSR1.slx | 电流型整流器仿真 | 学习用 |
| DualPWMRECT.slx | 双 PWM 整流器仿真 | 学习用 |
| PWMRECT1ph.slx | 单相 PWM 整流器仿真 | 学习用 |
| PWM_AC_DC2022A.slx | PWM AC-DC 整流器仿真 | 学习用 |
| Vienna1ph.slx | 单相 Vienna 整流器仿真 | 学习用 |

### 其他

| 文件 | 说明 | 备注 |
|------|------|------|
| dcac.slx | DC-AC 逆变器仿真 | 学习用 |
| pll.slx | 锁相环 PLL 仿真 | 学习用 |
| chaodianRM.slx | 超级电容仿真 | 学习用 |

## 目录结构

```
matlab-simulations/
├── # VSG 仿真
├── AC_VSG.slx              # AC 侧 VSG
├── AC_AC_VSG.slx           # AC-AC VSG
│
├── # PFC 仿真
├── PFC.slx                 # PFC
├── pfcboost.slx            # PFC Boost
│
├── # 整流器仿真
├── CSR1.slx                # 电流型整流器
├── DualPWMRECT.slx         # 双 PWM 整流器
├── PWMRECT1ph.slx          # 单相 PWM 整流器
├── PWM_AC_DC2022A.slx      # PWM AC-DC
├── Vienna1ph.slx           # Vienna 整流器
│
├── # 其他仿真
├── dcac.slx                # DC-AC 逆变器
├── pll.slx                 # 锁相环
├── chaodianRM.slx          # 超级电容
│
├── .gitignore
└── README.md
```

## 使用要求

- **仿真软件**：Matlab/Simulink
- **建议版本**：Matlab R2021b 或更高（部分文件有版本标注）

## ⚠️ 重要提示

> **本仓库为个人学习整理的仿真文件，仿真结果仅供参考。**
>
> - 仿真文件来源于个人学习积累
> - 参数设置可能不合理，未经充分验证
> - **不保证仿真结果的准确性**
> - **不保证适用于实际工程**
> - 使用前请务必自行验证和调试
> - 如遇问题请自行解决，作者不承担任何责任

---

**最后更新**：2025-12-07
**仿真文件**：13个
**仿真平台**：Matlab/Simulink
