# ETS364-AutoIGRR

> **License:** [GPL-3.0](https://github.com/dimiryat/ETS364-AutoIGRR/blob/master/LICENSE) · **Platform:** Teradyne (Eagle) ETS-364 ATE · **Supported Sites:** 2 / 3 / 4 / 8 · **Language:** C/C++ (Header-Only)

**Language / 語言切換：** [English](#english) | [繁體中文](#繁體中文)

---

## English

### Overview

**ETS364-AutoIGRR** is a lightweight, header-only C/C++ utility library ([`AutoIGRR_Lib.h`](file:///home/antigravity/ETS364-AutoIGRR/AutoIGRR_Lib.h)) for the **Teradyne (Eagle) ETS-364** Automated Test Equipment (ATE) platform. It automates **IGRR** multi-site datalog collection by cycling through predefined active/inactive test-site combinations and automatically switching datalog filenames for each combination.

Instead of manually enabling/disabling test sites and renaming datalog files between runs during multi-site evaluation, test engineers can include a single header file and hook three helper functions into the native ETS-364 test lifecycle callbacks (`OnTestInit`, `OnSot`, and `OnTestCompletion`).

### Key Features

- **Header-Only Integration**: Drop [`AutoIGRR_Lib.h`](file:///home/antigravity/ETS364-AutoIGRR/AutoIGRR_Lib.h) directly into your ETS-364 test program with no external dependencies.
- **Interactive Run Configuration**: Prompts the operator at test initialization (`PopupIntegerDialog`) for:
  - **Repeat count** (`Repeat (times)`) — number of test executions per active-site combination.
  - **Inter-run wait time** (`Wait time(ms)`) — delay inserted after each test completion (`lwait`).
- **Automated Site-Combination Cycling**: Calls `msSetSites()` to automatically step through every predefined active-site map for the configured `NUM_SITES`.
- **Automatic Datalog File Naming**: Calls `LogSetFileName()` to save each site combination into its own `.log` file (`IGRR_<pattern>.log`), then switches to `Junk.log` and halts testing (`'Q'`) upon completion.
- **Multi-Site Coverage**: Built-in support for **2-site, 3-site, 4-site, and 8-site** test programs via compile-time `NUM_SITES` selection.

### Repository Structure

```text
ETS364-AutoIGRR/
├── AutoIGRR_Lib.h   # Header-only library containing site maps, log names, and callback hooks
├── README.md        # Bilingual documentation (English / Traditional Chinese)
├── LICENSE          # GNU General Public License v3.0
└── .gitignore       # C/C++ build artifact ignore rules
```

### Supported Site Configurations & Log Naming

The library selects its site-combination table at compile time based on the `NUM_SITES` macro defined in the ETS-364 test program.

| `NUM_SITES` | Combinations | Combination Strategy | Example Filenames |
| :---: | :---: | :--- | :--- |
| `2` | **3** | All $2^2 - 1$ non-empty active-site combinations | `IGRR_na.log`, `IGRR_an.log`, `IGRR_aa.log` |
| `3` | **7** | All $2^3 - 1$ non-empty active-site combinations | `IGRR_ann.log` ... `IGRR_aaa.log` |
| `4` | **15** | All $2^4 - 1$ non-empty active-site combinations | `IGRR_nnna.log` ... `IGRR_aaaa.log` |
| `8` | **23** | 15 symmetric dual-quad combinations (Sites 0–3 mirrored on Sites 4–7) + 8 single-site combinations | `IGRR_annnannn.log` ... `IGRR_aaaaaaaa.log`, `IGRR_annnnnnn.log` ... `IGRR_nnnnnnna.log` |

**Filename Convention (`IGRR_<pattern>.log`):**
- Each character in `<pattern>` maps left-to-right to **Site 0** through **Site N-1**:
  - `a` = **Active** (`1`)
  - `n` = **Non-active / Inactive** (`0`)
- After all combinations finish, the library calls `LogSetFileName("Junk.log", TRUE)` before stopping the test loop.

<details>
<summary>View full site-combination tables and log filenames (2 / 3 / 4 / 8 sites)</summary>

#### `NUM_SITES == 2` (3 combinations)
| Index | Site Active Map | Log Filename |
| :---: | :---: | :--- |
| 0 | `{0, 1}` | `IGRR_na.log` |
| 1 | `{1, 0}` | `IGRR_an.log` |
| 2 | `{1, 1}` | `IGRR_aa.log` |

#### `NUM_SITES == 3` (7 combinations)
| Index | Site Active Map | Log Filename |
| :---: | :---: | :--- |
| 0 | `{1, 0, 0}` | `IGRR_ann.log` |
| 1 | `{0, 1, 0}` | `IGRR_nan.log` |
| 2 | `{1, 1, 0}` | `IGRR_aan.log` |
| 3 | `{0, 0, 1}` | `IGRR_nna.log` |
| 4 | `{1, 0, 1}` | `IGRR_ana.log` |
| 5 | `{0, 1, 1}` | `IGRR_naa.log` |
| 6 | `{1, 1, 1}` | `IGRR_aaa.log` |

#### `NUM_SITES == 4` (15 combinations)
| Index | Site Active Map | Log Filename |
| :---: | :---: | :--- |
| 0 | `{0, 0, 0, 1}` | `IGRR_nnna.log` |
| 1 | `{0, 0, 1, 0}` | `IGRR_nnan.log` |
| 2 | `{0, 0, 1, 1}` | `IGRR_nnaa.log` |
| 3 | `{0, 1, 0, 0}` | `IGRR_nann.log` |
| 4 | `{0, 1, 0, 1}` | `IGRR_nana.log` |
| 5 | `{0, 1, 1, 0}` | `IGRR_naan.log` |
| 6 | `{0, 1, 1, 1}` | `IGRR_naaa.log` |
| 7 | `{1, 0, 0, 0}` | `IGRR_annn.log` |
| 8 | `{1, 0, 0, 1}` | `IGRR_anna.log` |
| 9 | `{1, 0, 1, 0}` | `IGRR_anan.log` |
| 10 | `{1, 0, 1, 1}` | `IGRR_anaa.log` |
| 11 | `{1, 1, 0, 0}` | `IGRR_aann.log` |
| 12 | `{1, 1, 0, 1}` | `IGRR_aana.log` |
| 13 | `{1, 1, 1, 0}` | `IGRR_aaan.log` |
| 14 | `{1, 1, 1, 1}` | `IGRR_aaaa.log` |

#### `NUM_SITES == 8` (23 combinations)
| Index | Site Active Map | Log Filename |
| :---: | :---: | :--- |
| 0 | `{1, 0, 0, 0, 1, 0, 0, 0}` | `IGRR_annnannn.log` |
| 1 | `{0, 1, 0, 0, 0, 1, 0, 0}` | `IGRR_nannnann.log` |
| 2 | `{1, 1, 0, 0, 1, 1, 0, 0}` | `IGRR_aannaann.log` |
| 3 | `{0, 0, 1, 0, 0, 0, 1, 0}` | `IGRR_nnannnan.log` |
| 4 | `{1, 0, 1, 0, 1, 0, 1, 0}` | `IGRR_anananan.log` |
| 5 | `{0, 1, 1, 0, 0, 1, 1, 0}` | `IGRR_naannaan.log` |
| 6 | `{1, 1, 1, 0, 1, 1, 1, 0}` | `IGRR_aaanaaan.log` |
| 7 | `{0, 0, 0, 1, 0, 0, 0, 1}` | `IGRR_nnnannna.log` |
| 8 | `{1, 0, 0, 1, 1, 0, 0, 1}` | `IGRR_annaanna.log` |
| 9 | `{0, 1, 0, 1, 0, 1, 0, 1}` | `IGRR_nananana.log` |
| 10 | `{1, 1, 0, 1, 1, 1, 0, 1}` | `IGRR_aanaaana.log` |
| 11 | `{0, 0, 1, 1, 0, 0, 1, 1}` | `IGRR_nnaannaa.log` |
| 12 | `{1, 0, 1, 1, 1, 0, 1, 1}` | `IGRR_anaaanaa.log` |
| 13 | `{0, 1, 1, 1, 0, 1, 1, 1}` | `IGRR_naaanaaa.log` |
| 14 | `{1, 1, 1, 1, 1, 1, 1, 1}` | `IGRR_aaaaaaaa.log` |
| 15 | `{1, 0, 0, 0, 0, 0, 0, 0}` | `IGRR_annnnnnn.log` |
| 16 | `{0, 1, 0, 0, 0, 0, 0, 0}` | `IGRR_nannnnnn.log` |
| 17 | `{0, 0, 1, 0, 0, 0, 0, 0}` | `IGRR_nnannnnn.log` |
| 18 | `{0, 0, 0, 1, 0, 0, 0, 0}` | `IGRR_nnnannnn.log` |
| 19 | `{0, 0, 0, 0, 1, 0, 0, 0}` | `IGRR_nnnnannn.log` |
| 20 | `{0, 0, 0, 0, 0, 1, 0, 0}` | `IGRR_nnnnnann.log` |
| 21 | `{0, 0, 0, 0, 0, 0, 1, 0}` | `IGRR_nnnnnnan.log` |
| 22 | `{0, 0, 0, 0, 0, 0, 0, 1}` | `IGRR_nnnnnnna.log` |

</details>

### How It Works

```mermaid
flowchart TD
    A["OnTestInit() -> AutoIGRR_OnTestInit()"] --> B["PopupIntegerDialog: Input Repeat count & Wait time (ms)"]
    B --> C["Activate FirstCombination via msSetSites() & set initial log file"]
    C --> D["OnSot() -> AutoIGRR_OnSot(SotValue)"]
    D --> E{"Repeat_Counter == 0?"}
    E -->|No| F["Return 'T' (Trigger Test)"]
    E -->|Yes| G["Increment CurrentSiteActive"]
    G --> H{"CurrentSiteActive <= LastCombination?"}
    H -->|Yes| I["Reset Repeat_Counter, update msSetSites() & LogSetFileName()"]
    I --> F
    H -->|No| J["Set Repeat_Counter = -1, switch log to Junk.log, return 'Q' (Quit)"]
    F --> K["Execute ETS-364 Test Flow"]
    K --> L["OnTestCompletion() -> AutoIGRR_OnTestCompletion()"]
    L --> M["Decrement Repeat_Counter & lwait(Wait_time ms)"]
    M --> D
```

### Quick Start & Integration

1. **Include the header**
   Copy [`AutoIGRR_Lib.h`](file:///home/antigravity/ETS364-AutoIGRR/AutoIGRR_Lib.h) into your ETS-364 test program project and `#include` it **after** `NUM_SITES` (`2`, `3`, `4`, or `8`) is defined.

2. **Remove existing `msSetSites()` calls**
   Remove or comment out all other `msSetSites()` calls in your test program so they do not override the active site map controlled by `AutoIGRR_Lib.h`.

3. **Hook the three library functions into ETS-364 native callbacks**
   Place `AutoIGRR_OnTestInit()` and `AutoIGRR_OnTestCompletion()` before the `return` statement of their respective native ETS functions, and pass `SotValue` through `return AutoIGRR_OnSot(SotValue);` inside `OnSot()`:

   ```cpp
   // Ensure NUM_SITES (2, 3, 4, or 8) is defined before including AutoIGRR_Lib.h
   #include "AutoIGRR_Lib.h"

   BOOL OnTestInit(void)
   {
       // ... existing initialization code (without msSetSites) ...
       AutoIGRR_OnTestInit();
       return TRUE;
   }

   int OnSot(int SotValue)
   {
       // ... existing SOT code (without msSetSites) ...
       return AutoIGRR_OnSot(SotValue);
   }

   BOOL OnTestCompletion(void)
   {
       // ... existing cleanup code ...
       AutoIGRR_OnTestCompletion();
       return TRUE;
   }
   ```

4. **Run the test program**
   When the dialog `"Please setup your repeat number"` appears, enter:
   - **`Repeat (times)`**: Positive integer (`>= 1`) specifying how many times to run each site combination.
   - **`Wait time(ms)`**: Delay in milliseconds between consecutive runs (`0` for no extra delay).

### API Reference

| Function | Signature | Description |
| :--- | :--- | :--- |
| **`AutoIGRR_OnTestInit`** | `int AutoIGRR_OnTestInit(void)` | Prompts for repeat count and wait time via `PopupIntegerDialog()`, initializes the first site combination (`FirstCombination`) with `msSetSites()`, and sets the first log filename with `LogSetFileName()`. |
| **`AutoIGRR_OnSot`** | `int AutoIGRR_OnSot(int SotValue)` | Manages transitions between site combinations when `AutoIGRR_Repeat_Counter == 0`. Returns `'T'` to continue testing, or switches the log file to `"Junk.log"` and returns `'Q'` once all combinations finish. |
| **`AutoIGRR_OnTestCompletion`** | `int AutoIGRR_OnTestCompletion(void)` | Decrements `AutoIGRR_Repeat_Counter` and delays for `AutoIGRR_Wait_time` milliseconds via `lwait(AutoIGRR_Wait_time ms)`. |

**Key Global Variables:**
- `AutoIGRR_Repeat_Counter` / `AutoIGRR_Repeat_Counter_original`: Current remaining repetitions and configured repetitions per combination.
- `AutoIGRR_Wait_time`: Delay duration in milliseconds between runs.
- `AutoIGRR_validSiteMap[NUM_SITES]`: Site-enable array passed to `msSetSites()`.
- `AutoIGRR_CurrentSiteActive`: Index of the currently active combination.
- `AutoIGRR_SiteActiveMap` & `AutoIGRR_LogFielName`: Predefined site-combination matrices and corresponding datalog filenames (note the exact identifier spelling `AutoIGRR_LogFielName` in [`AutoIGRR_Lib.h`](file:///home/antigravity/ETS364-AutoIGRR/AutoIGRR_Lib.h)).

### Important Notes & Limitations

- **Single Translation Unit**: Because `AutoIGRR_Lib.h` defines global variables and non-inline functions directly in the header, `#include` it in only one `.cpp` source file to avoid duplicate-symbol linker errors.
- **Repeat Count Input**: Enter a positive integer (`>= 1`) for `Repeat (times)`. Entering `0` skips `FirstCombination` and terminates early.
- **Re-running Without Reloading**: `AutoIGRR_CurrentSiteActive` is initialized to `0` at file scope and is not reset inside `AutoIGRR_OnTestInit()`. Reload the test program (or reset `AutoIGRR_CurrentSiteActive = 0;`) before starting a second full IGRR sweep.
- **Custom Site Counts**: To support another site count (e.g., 16 sites), add a matching `#if (NUM_SITES==...)` block defining `FirstCombination`, `LastCombination`, `AutoIGRR_SiteActiveMap`, and `AutoIGRR_LogFielName`.

### Author & License

- **Author**: Dennis Lin ([@dimiryat](https://github.com/dimiryat))
- **License**: Licensed under the [GNU General Public License v3.0 (GPL-3.0)](https://github.com/dimiryat/ETS364-AutoIGRR/blob/master/LICENSE).

---

## 繁體中文

### 專案簡介

**ETS364-AutoIGRR** 是一個專為 **Teradyne (Eagle) ETS-364** 自動測試設備（ATE）平台設計的輕量級單一標頭檔（Header-Only）C/C++ 函式庫（[`AutoIGRR_Lib.h`](file:///home/antigravity/ETS364-AutoIGRR/AutoIGRR_Lib.h)），用於自動化執行多 Site（Multi-Site）的 **IGRR** Datalog 資料蒐集流程。

在多 Site IC 測試驗證過程中，工程師往往需要手動切換不同 Site 的啟用／停用組合，並逐一修改 Datalog 檔名再重複測試。透過本函式庫，只需引入單一標頭檔並將三個函式掛載至 ETS-364 原生的測試生命週期回呼函式（`OnTestInit`、`OnSot`、`OnTestCompletion`），即可全自動完成所有預設 Site 組合的重複測試與分檔記錄。

### 主要功能

- **單一標頭檔即插即用**：僅需將 [`AutoIGRR_Lib.h`](file:///home/antigravity/ETS364-AutoIGRR/AutoIGRR_Lib.h) 加入 ETS-364 測試程式，無須額外相依套件。
- **互動式執行參數設定**：於測試初始化階段透過 `PopupIntegerDialog` 彈出視窗，讓使用者設定：
  - **重複次數**（`Repeat (times)`）：每組 Site 組合要重複測試的次數。
  - **等待時間**（`Wait time(ms)`）：每次測試結束後透過 `lwait` 等待的毫秒數。
- **自動輪詢 Site 啟用組合**：自動呼叫 `msSetSites()`，依序套用對應 `NUM_SITES` 的所有預設 Site 啟用狀態表。
- **自動切換 Datalog 檔名**：自動呼叫 `LogSetFileName()`，將每一組 Site 組合的測試結果儲存至對應的 `IGRR_<pattern>.log` 檔案；所有組合完成後會切換為 `Junk.log` 並自動結束測試迴圈（回傳 `'Q'`）。
- **支援多種 Site 數量**：透過編譯時期巨集 `NUM_SITES`，內建支援 **2、3、4、8 Site** 測試程式。

### 專案結構

```text
ETS364-AutoIGRR/
├── AutoIGRR_Lib.h   # 核心標頭檔函式庫（包含 Site 組合表、Log 檔名表與生命週期掛載函式）
├── README.md        # 中／英雙語說明文件
├── LICENSE          # GNU General Public License v3.0 授權條款
└── .gitignore       # C/C++ 編譯產物忽略清單
```

### 支援的 Site 配置與 Log 命名規則

函式庫會依據 ETS-364 測試程式中定義的 `NUM_SITES` 巨集，在編譯時期自動選用對應的 Site 組合表：

| `NUM_SITES` | 組合總數 | 組合設計方式 | 產出檔名範例 |
| :---: | :---: | :--- | :--- |
| `2` | **3** | 全部 $2^2 - 1$ 種非空 Site 啟用組合 | `IGRR_na.log`、`IGRR_an.log`、`IGRR_aa.log` |
| `3` | **7** | 全部 $2^3 - 1$ 種非空 Site 啟用組合 | `IGRR_ann.log` ～ `IGRR_aaa.log` |
| `4` | **15** | 全部 $2^4 - 1$ 種非空 Site 啟用組合 | `IGRR_nnna.log` ～ `IGRR_aaaa.log` |
| `8` | **23** | 15 組雙四合一對稱組合（Site 0–3 與 Site 4–7 鏡像對應）+ 8 組單一 Site 獨立啟用組合 | `IGRR_annnannn.log` ～ `IGRR_aaaaaaaa.log`、`IGRR_annnnnnn.log` ～ `IGRR_nnnnnnna.log` |

**檔名命名規則（`IGRR_<pattern>.log`）：**
- `<pattern>` 由左至右依序對應 **Site 0** 至 **Site N-1**：
  - `a` = **Active**（啟用，`1`）
  - `n` = **Non-active**（停用，`0`）
- 當所有組合皆執行完畢後，函式庫會呼叫 `LogSetFileName("Junk.log", TRUE)`，避免後續雜訊寫入最後一份有效資料檔，並回傳 `'Q'` 停止測試。

<details>
<summary>展開查看完整的 Site 組合表與對應 Log 檔名（2 / 3 / 4 / 8 Sites）</summary>

#### `NUM_SITES == 2`（共 3 組）
| 索引 | Site 啟用狀態表 | Log 檔名 |
| :---: | :---: | :--- |
| 0 | `{0, 1}` | `IGRR_na.log` |
| 1 | `{1, 0}` | `IGRR_an.log` |
| 2 | `{1, 1}` | `IGRR_aa.log` |

#### `NUM_SITES == 3`（共 7 組）
| 索引 | Site 啟用狀態表 | Log 檔名 |
| :---: | :---: | :--- |
| 0 | `{1, 0, 0}` | `IGRR_ann.log` |
| 1 | `{0, 1, 0}` | `IGRR_nan.log` |
| 2 | `{1, 1, 0}` | `IGRR_aan.log` |
| 3 | `{0, 0, 1}` | `IGRR_nna.log` |
| 4 | `{1, 0, 1}` | `IGRR_ana.log` |
| 5 | `{0, 1, 1}` | `IGRR_naa.log` |
| 6 | `{1, 1, 1}` | `IGRR_aaa.log` |

#### `NUM_SITES == 4`（共 15 組）
| 索引 | Site 啟用狀態表 | Log 檔名 |
| :---: | :---: | :--- |
| 0 | `{0, 0, 0, 1}` | `IGRR_nnna.log` |
| 1 | `{0, 0, 1, 0}` | `IGRR_nnan.log` |
| 2 | `{0, 0, 1, 1}` | `IGRR_nnaa.log` |
| 3 | `{0, 1, 0, 0}` | `IGRR_nann.log` |
| 4 | `{0, 1, 0, 1}` | `IGRR_nana.log` |
| 5 | `{0, 1, 1, 0}` | `IGRR_naan.log` |
| 6 | `{0, 1, 1, 1}` | `IGRR_naaa.log` |
| 7 | `{1, 0, 0, 0}` | `IGRR_annn.log` |
| 8 | `{1, 0, 0, 1}` | `IGRR_anna.log` |
| 9 | `{1, 0, 1, 0}` | `IGRR_anan.log` |
| 10 | `{1, 0, 1, 1}` | `IGRR_anaa.log` |
| 11 | `{1, 1, 0, 0}` | `IGRR_aann.log` |
| 12 | `{1, 1, 0, 1}` | `IGRR_aana.log` |
| 13 | `{1, 1, 1, 0}` | `IGRR_aaan.log` |
| 14 | `{1, 1, 1, 1}` | `IGRR_aaaa.log` |

#### `NUM_SITES == 8`（共 23 組）
| 索引 | Site 啟用狀態表 | Log 檔名 |
| :---: | :---: | :--- |
| 0 | `{1, 0, 0, 0, 1, 0, 0, 0}` | `IGRR_annnannn.log` |
| 1 | `{0, 1, 0, 0, 0, 1, 0, 0}` | `IGRR_nannnann.log` |
| 2 | `{1, 1, 0, 0, 1, 1, 0, 0}` | `IGRR_aannaann.log` |
| 3 | `{0, 0, 1, 0, 0, 0, 1, 0}` | `IGRR_nnannnan.log` |
| 4 | `{1, 0, 1, 0, 1, 0, 1, 0}` | `IGRR_anananan.log` |
| 5 | `{0, 1, 1, 0, 0, 1, 1, 0}` | `IGRR_naannaan.log` |
| 6 | `{1, 1, 1, 0, 1, 1, 1, 0}` | `IGRR_aaanaaan.log` |
| 7 | `{0, 0, 0, 1, 0, 0, 0, 1}` | `IGRR_nnnannna.log` |
| 8 | `{1, 0, 0, 1, 1, 0, 0, 1}` | `IGRR_annaanna.log` |
| 9 | `{0, 1, 0, 1, 0, 1, 0, 1}` | `IGRR_nananana.log` |
| 10 | `{1, 1, 0, 1, 1, 1, 0, 1}` | `IGRR_aanaaana.log` |
| 11 | `{0, 0, 1, 1, 0, 0, 1, 1}` | `IGRR_nnaannaa.log` |
| 12 | `{1, 0, 1, 1, 1, 0, 1, 1}` | `IGRR_anaaanaa.log` |
| 13 | `{0, 1, 1, 1, 0, 1, 1, 1}` | `IGRR_naaanaaa.log` |
| 14 | `{1, 1, 1, 1, 1, 1, 1, 1}` | `IGRR_aaaaaaaa.log` |
| 15 | `{1, 0, 0, 0, 0, 0, 0, 0}` | `IGRR_annnnnnn.log` |
| 16 | `{0, 1, 0, 0, 0, 0, 0, 0}` | `IGRR_nannnnnn.log` |
| 17 | `{0, 0, 1, 0, 0, 0, 0, 0}` | `IGRR_nnannnnn.log` |
| 18 | `{0, 0, 0, 1, 0, 0, 0, 0}` | `IGRR_nnnannnn.log` |
| 19 | `{0, 0, 0, 0, 1, 0, 0, 0}` | `IGRR_nnnnannn.log` |
| 20 | `{0, 0, 0, 0, 0, 1, 0, 0}` | `IGRR_nnnnnann.log` |
| 21 | `{0, 0, 0, 0, 0, 0, 1, 0}` | `IGRR_nnnnnnan.log` |
| 22 | `{0, 0, 0, 0, 0, 0, 0, 1}` | `IGRR_nnnnnnna.log` |

</details>

### 運作流程

```mermaid
flowchart TD
    A["OnTestInit() -> AutoIGRR_OnTestInit()"] --> B["彈出視窗輸入重複次數與等待時間 (ms)"]
    B --> C["透過 msSetSites() 啟用第一組 Site 並設定初始 Log 檔名"]
    C --> D["OnSot() -> AutoIGRR_OnSot(SotValue)"]
    D --> E{"Repeat_Counter == 0?"}
    E -->|否| F["回傳 'T'（觸發測試）"]
    E -->|是| G["切換至下一組 (CurrentSiteActive++)"]
    G --> H{"CurrentSiteActive <= LastCombination?"}
    H -->|是| I["重設 Repeat_Counter，更新 msSetSites() 與 LogSetFileName()"]
    I --> F
    H -->|否| J["設 Repeat_Counter = -1，切換 Log 為 Junk.log，回傳 'Q'（結束測試）"]
    F --> K["執行 ETS-364 主測試流程"]
    K --> L["OnTestCompletion() -> AutoIGRR_OnTestCompletion()"]
    L --> M["遞減 Repeat_Counter 並執行 lwait(Wait_time ms)"]
    M --> D
```

### 快速開始與整合方式

1. **引入標頭檔**
   將 [`AutoIGRR_Lib.h`](file:///home/antigravity/ETS364-AutoIGRR/AutoIGRR_Lib.h) 複製到您的 ETS-364 測試程式專案目錄中，並於定義 `NUM_SITES`（`2`、`3`、`4` 或 `8`）**之後**使用 `#include "AutoIGRR_Lib.h"` 引入。

2. **移除原有的 `msSetSites()` 呼叫**
   請移除或註解測試程式中所有其他的 `msSetSites()` 呼叫，避免覆蓋本函式庫所控制的 Site 啟用設定。

3. **掛載至 ETS-364 原生回呼函式**
   將 `AutoIGRR_OnTestInit()` 與 `AutoIGRR_OnTestCompletion()` 放置於對應原生函式的 `return` 敘述之前；在 `OnSot()` 中則直接回傳 `AutoIGRR_OnSot(SotValue)`：

   ```cpp
   // 請確保在引入 AutoIGRR_Lib.h 前已定義 NUM_SITES（2、3、4 或 8）
   #include "AutoIGRR_Lib.h"

   BOOL OnTestInit(void)
   {
       // ... 原有的初始化程式碼（請勿包含 msSetSites）...
       AutoIGRR_OnTestInit();
       return TRUE;
   }

   int OnSot(int SotValue)
   {
       // ... 原有的 SOT 程式碼（請勿包含 msSetSites）...
       return AutoIGRR_OnSot(SotValue);
   }

   BOOL OnTestCompletion(void)
   {
       // ... 原有的測試結束清理程式碼 ...
       AutoIGRR_OnTestCompletion();
       return TRUE;
   }
   ```

4. **執行測試程式**
   程式啟動後將彈出 `"Please setup your repeat number"` 對話視窗，請輸入：
   - **`Repeat (times)`**：正整數（`>= 1`），指定每組 Site 組合要重複執行的測試次數。
   - **`Wait time(ms)`**：每次測試完成後的等待時間（單位為毫秒，若不需延遲可填 `0`）。

### API 說明

| 函式名稱 | 函式簽章 | 說明 |
| :--- | :--- | :--- |
| **`AutoIGRR_OnTestInit`** | `int AutoIGRR_OnTestInit(void)` | 透過 `PopupIntegerDialog()` 詢問重複次數與等待時間，套用第一組 Site 組合（`FirstCombination`）並以 `LogSetFileName()` 設定初始 Log 檔名。 |
| **`AutoIGRR_OnSot`** | `int AutoIGRR_OnSot(int SotValue)` | 當 `AutoIGRR_Repeat_Counter == 0` 時自動切換至下一組 Site 組合與 Log 檔名；尚未完成時回傳 `'T'` 繼續測試，全部完成後切換 Log 檔名為 `"Junk.log"` 並回傳 `'Q'` 結束測試。 |
| **`AutoIGRR_OnTestCompletion`** | `int AutoIGRR_OnTestCompletion(void)` | 將 `AutoIGRR_Repeat_Counter` 減 1，並透過 `lwait(AutoIGRR_Wait_time ms)` 等待指定毫秒數。 |

**主要全域變數：**
- `AutoIGRR_Repeat_Counter` / `AutoIGRR_Repeat_Counter_original`：目前組合剩餘重複次數與使用者設定的原始重複次數。
- `AutoIGRR_Wait_time`：每次測試結束後的延遲時間（毫秒）。
- `AutoIGRR_validSiteMap[NUM_SITES]`：傳入 `msSetSites()` 的 Site 啟用陣列。
- `AutoIGRR_CurrentSiteActive`：目前執行中的 Site 組合索引值。
- `AutoIGRR_SiteActiveMap` 與 `AutoIGRR_LogFielName`：預設的 Site 啟用對照表與對應 Log 檔名陣列（請注意原始程式碼中變數名稱拼寫為 `AutoIGRR_LogFielName`）。

### 注意事項與限制

- **僅限單一原始檔引入**：由於 `AutoIGRR_Lib.h` 直接在標頭檔中定義全域變數與非 inline 函式，請只於單一 `.cpp` 檔案中 `#include`，避免連結階段發生重複符號（duplicate symbol）錯誤。
- **重複次數須大於等於 1**：對話框中的 `Repeat (times)` 請輸入正整數（`>= 1`）；若輸入 `0` 會跳過第一組組合並提早結束測試。
- **重複執行前須重置狀態**：`AutoIGRR_CurrentSiteActive` 僅於全域宣告時初始化為 `0`，並未於 `AutoIGRR_OnTestInit()` 中重置；若不重新載入測試程式而要再次執行完整 IGRR 流程，請手動將 `AutoIGRR_CurrentSiteActive` 重設為 `0` 或重新載入程式。
- **擴充其他 Site 數量**：若需支援其他 Site 數（例如 16 Site），可仿照現有區段新增對應的 `#if (NUM_SITES==...)` 條件編譯區塊，定義 `FirstCombination`、`LastCombination`、`AutoIGRR_SiteActiveMap` 與 `AutoIGRR_LogFielName`。

### 作者與授權

- **作者**：Dennis Lin（[@dimiryat](https://github.com/dimiryat)）
- **授權條款**：本專案採用 [GNU General Public License v3.0 (GPL-3.0)](https://github.com/dimiryat/ETS364-AutoIGRR/blob/master/LICENSE) 授權。
