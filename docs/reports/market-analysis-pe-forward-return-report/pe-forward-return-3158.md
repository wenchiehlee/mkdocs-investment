---
title: "3158 嘉實 - 本益比與未來報酬率分析 (互動式)"
authors:
  - Stock Analysis System
date: "2027-01-02"
categories:
  - 市場分析
  - 估值分析
tags:
  - 台股
  - 本益比
  - 未來報酬
  - 互動式圖表
  - 資訊服務業
description: "3158 嘉實 (資訊服務業) 本益比與未來報酬率關係分析 - 互動式多期間版本"
---

# 3158 嘉實 - 本益比與未來報酬率分析

!!! info "報告資訊"
    - **股票代號**: 3158
    - **公司名稱**: 嘉實
    - **產業別**: 資訊服務業
    - **報告類型**: 互動式多期間分析
    - **可選期間**: 3個月, 6個月, 1年
    - **報告生成時間**: 2027-01-02 08:22:29 CST

## 📈 互動式圖表

使用下拉選單切換不同投資期間的回測結果。選擇「全部期間」可同時顯示所有期間的數據進行比較。

```vegalite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": "3158 嘉實 - 本益比與未來報酬率分析",
  "data": {
    "values": [
      {
        "horizon": "0.25y",
        "horizon_label": "3個月",
        "start_date": "2025-11-15",
        "pe_ratio": 97.1,
        "forward_return": -23.33,
        "start_price": 99.3,
        "start_year": 2025
      },
      {
        "horizon": "0.25y",
        "horizon_label": "3個月",
        "start_date": "2025-12-16",
        "pe_ratio": 90.0,
        "forward_return": -7.24,
        "start_price": 92.7,
        "start_year": 2025
      },
      {
        "horizon": "0.25y",
        "horizon_label": "3個月",
        "start_date": "2026-01-16",
        "pe_ratio": 88.4,
        "forward_return": -13.87,
        "start_price": 89.8,
        "start_year": 2026
      },
      {
        "horizon": "0.25y",
        "horizon_label": "3個月",
        "start_date": "2026-02-14",
        "pe_ratio": 88.0,
        "forward_return": -19.16,
        "start_price": 90.1,
        "start_year": 2026
      },
      {
        "horizon": "0.25y",
        "horizon_label": "3個月",
        "start_date": "2026-03-16",
        "pe_ratio": 86.8,
        "forward_return": -8.31,
        "start_price": 91.0,
        "start_year": 2026
      },
      {
        "horizon": "0.25y",
        "horizon_label": "3個月",
        "start_date": "2026-04-15",
        "pe_ratio": 89.0,
        "forward_return": -3.98,
        "start_price": 89.3,
        "start_year": 2026
      },
      {
        "horizon": "0.25y",
        "horizon_label": "3個月",
        "start_date": "2026-05-16",
        "pe_ratio": 85.1,
        "forward_return": 22.59,
        "start_price": 85.5,
        "start_year": 2026
      },
      {
        "horizon": "0.25y",
        "horizon_label": "3個月",
        "start_date": "2026-06-15",
        "pe_ratio": 82.5,
        "forward_return": 41.82,
        "start_price": 83.7,
        "start_year": 2026
      },
      {
        "horizon": "0.25y",
        "horizon_label": "3個月",
        "start_date": "2026-07-16",
        "pe_ratio": 81.1,
        "forward_return": 10.57,
        "start_price": 81.9,
        "start_year": 2026
      },
      {
        "horizon": "0.25y",
        "horizon_label": "3個月",
        "start_date": "2026-08-16",
        "pe_ratio": 81.7,
        "forward_return": 49.02,
        "start_price": 83.5,
        "start_year": 2026
      },
      {
        "horizon": "0.25y",
        "horizon_label": "3個月",
        "start_date": "2026-09-15",
        "pe_ratio": 83.3,
        "forward_return": 59.68,
        "start_price": 84.9,
        "start_year": 2026
      },
      {
        "horizon": "0.5y",
        "horizon_label": "6個月",
        "start_date": "2025-11-15",
        "pe_ratio": 97.1,
        "forward_return": -26.06,
        "start_price": 99.3,
        "start_year": 2025
      },
      {
        "horizon": "0.5y",
        "horizon_label": "6個月",
        "start_date": "2025-12-16",
        "pe_ratio": 90.0,
        "forward_return": -7.86,
        "start_price": 92.7,
        "start_year": 2025
      },
      {
        "horizon": "0.5y",
        "horizon_label": "6個月",
        "start_date": "2026-01-16",
        "pe_ratio": 88.4,
        "forward_return": -3.12,
        "start_price": 89.8,
        "start_year": 2026
      },
      {
        "horizon": "0.5y",
        "horizon_label": "6個月",
        "start_date": "2026-02-14",
        "pe_ratio": 88.0,
        "forward_return": -0.22,
        "start_price": 90.1,
        "start_year": 2026
      },
      {
        "horizon": "0.5y",
        "horizon_label": "6個月",
        "start_date": "2026-03-16",
        "pe_ratio": 86.8,
        "forward_return": -0.94,
        "start_price": 91.0,
        "start_year": 2026
      },
      {
        "horizon": "0.5y",
        "horizon_label": "6個月",
        "start_date": "2026-04-15",
        "pe_ratio": 89.0,
        "forward_return": 2.7,
        "start_price": 89.3,
        "start_year": 2026
      },
      {
        "horizon": "0.5y",
        "horizon_label": "6個月",
        "start_date": "2026-05-16",
        "pe_ratio": 85.1,
        "forward_return": 34.92,
        "start_price": 85.5,
        "start_year": 2026
      },
      {
        "horizon": "0.5y",
        "horizon_label": "6個月",
        "start_date": "2026-06-15",
        "pe_ratio": 82.5,
        "forward_return": 48.1,
        "start_price": 83.7,
        "start_year": 2026
      },
      {
        "horizon": "1y",
        "horizon_label": "1年",
        "start_date": "2025-11-15",
        "pe_ratio": 97.1,
        "forward_return": -8.87,
        "start_price": 99.3,
        "start_year": 2025
      },
      {
        "horizon": "1y",
        "horizon_label": "1年",
        "start_date": "2025-12-16",
        "pe_ratio": 90.0,
        "forward_return": 9.93,
        "start_price": 92.7,
        "start_year": 2025
      }
    ]
  },
  "params": [
    {
      "name": "horizon_select",
      "value": "0.25y",
      "bind": {
        "input": "select",
        "options": [
          "All",
          "0.25y",
          "0.5y",
          "1y"
        ],
        "labels": [
          "全部期間",
          "3個月",
          "6個月",
          "1年"
        ],
        "name": "投資期間: "
      }
    }
  ],
  "transform": [
    {
      "filter": "horizon_select === 'All' || datum.horizon === horizon_select"
    },
    {
      "calculate": "horizon_select === 'All' ? datum.horizon_label : toString(datum.start_year)",
      "as": "color_field"
    }
  ],
  "vconcat": [
    {
      "title": "報酬率時間軸",
      "width": 600,
      "height": 200,
      "layer": [
        {
          "mark": {
            "type": "line",
            "opacity": 0.6,
            "strokeWidth": 1.5
          },
          "encoding": {
            "x": {
              "field": "start_date",
              "type": "temporal",
              "title": "買入日期"
            },
            "y": {
              "field": "forward_return",
              "type": "quantitative",
              "title": "年化報酬率 (%)"
            },
            "color": {
              "field": "color_field",
              "type": "nominal",
              "title": "分類",
              "scale": {
                "scheme": "turbo"
              }
            }
          }
        },
        {
          "mark": {
            "type": "circle",
            "size": 40
          },
          "encoding": {
            "x": {
              "field": "start_date",
              "type": "temporal"
            },
            "y": {
              "field": "forward_return",
              "type": "quantitative"
            },
            "color": {
              "field": "color_field",
              "type": "nominal",
              "title": "分類",
              "scale": {
                "scheme": "turbo"
              }
            },
            "tooltip": [
              {
                "field": "start_date",
                "type": "temporal",
                "title": "買入日期"
              },
              {
                "field": "horizon_label",
                "type": "nominal",
                "title": "投資期間"
              },
              {
                "field": "forward_return",
                "type": "quantitative",
                "title": "年化報酬率",
                "format": "+.1f"
              },
              {
                "field": "pe_ratio",
                "type": "quantitative",
                "title": "本益比",
                "format": ".1f"
              }
            ]
          }
        }
      ]
    },
    {
      "title": "本益比 vs 未來報酬率",
      "width": 600,
      "height": 350,
      "mark": {
        "type": "circle",
        "opacity": 0.7,
        "size": 60
      },
      "encoding": {
        "x": {
          "field": "pe_ratio",
          "type": "quantitative",
          "title": "本益比 (P/E)",
          "scale": {
            "zero": false
          }
        },
        "y": {
          "field": "forward_return",
          "type": "quantitative",
          "title": "年化報酬率 (%)"
        },
        "color": {
          "field": "color_field",
          "type": "nominal",
          "title": "分類",
          "scale": {
            "scheme": "turbo"
          }
        },
        "tooltip": [
          {
            "field": "start_date",
            "type": "temporal",
            "title": "買入日期"
          },
          {
            "field": "horizon_label",
            "type": "nominal",
            "title": "投資期間"
          },
          {
            "field": "pe_ratio",
            "type": "quantitative",
            "title": "本益比",
            "format": ".1f"
          },
          {
            "field": "forward_return",
            "type": "quantitative",
            "title": "年化報酬率",
            "format": "+.1f"
          },
          {
            "field": "start_price",
            "type": "quantitative",
            "title": "買入價格",
            "format": ".1f"
          }
        ]
      }
    }
  ]
}
```


## 🌊 本益比河流帶

股價與歷史本益比百分位（10%、25%、50%、75%、90%）對應的價位區間。綠色區域為低估值區，黃色為合理區，紅色為高估值區。

!!! note "本益比河流帶水位: 81.1倍、81.8倍、84.2倍、88.3倍、89.7倍"

```vegalite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": "3158 嘉實 - 本益比河流帶",
  "data": {
    "values": [
      {
        "date": "2025-11-15",
        "price": 99.3,
        "pe": 97.1,
        "pe_10": 82.94,
        "pe_25": 83.68,
        "pe_50": 86.11,
        "pe_75": 90.3,
        "pe_90": 91.73
      },
      {
        "date": "2025-12-16",
        "price": 92.7,
        "pe": 90.0,
        "pe_10": 83.53,
        "pe_25": 84.28,
        "pe_50": 86.73,
        "pe_75": 90.95,
        "pe_90": 92.39
      },
      {
        "date": "2026-01-16",
        "price": 89.8,
        "pe": 88.4,
        "pe_10": 82.38,
        "pe_25": 83.12,
        "pe_50": 85.53,
        "pe_75": 89.7,
        "pe_90": 91.12
      },
      {
        "date": "2026-02-14",
        "price": 90.1,
        "pe": 88.0,
        "pe_10": 83.04,
        "pe_25": 83.78,
        "pe_50": 86.21,
        "pe_75": 90.41,
        "pe_90": 91.84
      },
      {
        "date": "2026-03-16",
        "price": 91.0,
        "pe": 86.8,
        "pe_10": 85.02,
        "pe_25": 85.78,
        "pe_50": 88.27,
        "pe_75": 92.57,
        "pe_90": 94.04
      },
      {
        "date": "2026-04-15",
        "price": 89.3,
        "pe": 89.0,
        "pe_10": 81.37,
        "pe_25": 82.1,
        "pe_50": 84.48,
        "pe_75": 88.6,
        "pe_90": 90.0
      },
      {
        "date": "2026-05-16",
        "price": 85.5,
        "pe": 85.1,
        "pe_10": 81.48,
        "pe_25": 82.21,
        "pe_50": 84.6,
        "pe_75": 88.72,
        "pe_90": 90.12
      },
      {
        "date": "2026-06-15",
        "price": 83.7,
        "pe": 82.5,
        "pe_10": 82.28,
        "pe_25": 83.02,
        "pe_50": 85.42,
        "pe_75": 89.58,
        "pe_90": 91.0
      },
      {
        "date": "2026-07-16",
        "price": 81.9,
        "pe": 81.1,
        "pe_10": 81.9,
        "pe_25": 82.63,
        "pe_50": 85.03,
        "pe_75": 89.17,
        "pe_90": 90.58
      },
      {
        "date": "2026-08-16",
        "price": 83.5,
        "pe": 81.7,
        "pe_10": 82.89,
        "pe_25": 83.63,
        "pe_50": 86.06,
        "pe_75": 90.25,
        "pe_90": 91.68
      },
      {
        "date": "2026-09-15",
        "price": 84.9,
        "pe": 83.3,
        "pe_10": 82.66,
        "pe_25": 83.4,
        "pe_50": 85.82,
        "pe_75": 90.0,
        "pe_90": 91.42
      },
      {
        "date": "2026-10-16",
        "price": 84.0,
        "pe": 82.2,
        "pe_10": 82.88,
        "pe_25": 83.62,
        "pe_50": 86.04,
        "pe_75": 90.23,
        "pe_90": 91.66
      },
      {
        "date": "2026-11-15",
        "price": 84.0,
        "pe": 74.7,
        "pe_10": 91.2,
        "pe_25": 92.01,
        "pe_50": 94.68,
        "pe_75": 99.29,
        "pe_90": 100.87
      },
      {
        "date": "2026-12-16",
        "price": 95.4,
        "pe": 81.1,
        "pe_10": 95.4,
        "pe_25": 96.25,
        "pe_50": 99.05,
        "pe_75": 103.87,
        "pe_90": 105.52
      }
    ]
  },
  "width": 700,
  "height": 350,
  "layer": [
    {
      "mark": {
        "type": "area",
        "opacity": 0.15
      },
      "encoding": {
        "x": {
          "field": "date",
          "type": "temporal",
          "title": "日期"
        },
        "y": {
          "field": "pe_10",
          "type": "quantitative",
          "title": "股價 (元)"
        },
        "y2": {
          "field": "pe_25"
        },
        "color": {
          "value": "#4CAF50"
        }
      }
    },
    {
      "mark": {
        "type": "area",
        "opacity": 0.15
      },
      "encoding": {
        "x": {
          "field": "date",
          "type": "temporal"
        },
        "y": {
          "field": "pe_25",
          "type": "quantitative"
        },
        "y2": {
          "field": "pe_50"
        },
        "color": {
          "value": "#8BC34A"
        }
      }
    },
    {
      "mark": {
        "type": "area",
        "opacity": 0.15
      },
      "encoding": {
        "x": {
          "field": "date",
          "type": "temporal"
        },
        "y": {
          "field": "pe_50",
          "type": "quantitative"
        },
        "y2": {
          "field": "pe_75"
        },
        "color": {
          "value": "#FFC107"
        }
      }
    },
    {
      "mark": {
        "type": "area",
        "opacity": 0.15
      },
      "encoding": {
        "x": {
          "field": "date",
          "type": "temporal"
        },
        "y": {
          "field": "pe_75",
          "type": "quantitative"
        },
        "y2": {
          "field": "pe_90"
        },
        "color": {
          "value": "#F44336"
        }
      }
    },
    {
      "mark": {
        "type": "line",
        "color": "#1976D2",
        "strokeWidth": 2
      },
      "encoding": {
        "x": {
          "field": "date",
          "type": "temporal"
        },
        "y": {
          "field": "price",
          "type": "quantitative"
        },
        "tooltip": [
          {
            "field": "date",
            "type": "temporal",
            "title": "日期"
          },
          {
            "field": "price",
            "type": "quantitative",
            "title": "股價",
            "format": ".1f"
          },
          {
            "field": "pe",
            "type": "quantitative",
            "title": "本益比",
            "format": ".1f"
          },
          {
            "field": "pe_10",
            "type": "quantitative",
            "title": "PE 10% (81.1倍)",
            "format": ".1f"
          },
          {
            "field": "pe_50",
            "type": "quantitative",
            "title": "PE 50% (84.2倍)",
            "format": ".1f"
          },
          {
            "field": "pe_90",
            "type": "quantitative",
            "title": "PE 90% (89.7倍)",
            "format": ".1f"
          }
        ]
      }
    },
    {
      "mark": {
        "type": "line",
        "strokeDash": [
          4,
          4
        ],
        "opacity": 0.6,
        "strokeWidth": 1
      },
      "encoding": {
        "x": {
          "field": "date",
          "type": "temporal"
        },
        "y": {
          "field": "pe_25",
          "type": "quantitative"
        },
        "color": {
          "value": "#4CAF50"
        }
      }
    },
    {
      "mark": {
        "type": "line",
        "strokeDash": [
          4,
          4
        ],
        "opacity": 0.6,
        "strokeWidth": 1
      },
      "encoding": {
        "x": {
          "field": "date",
          "type": "temporal"
        },
        "y": {
          "field": "pe_50",
          "type": "quantitative"
        },
        "color": {
          "value": "#FFC107"
        }
      }
    },
    {
      "mark": {
        "type": "line",
        "strokeDash": [
          4,
          4
        ],
        "opacity": 0.6,
        "strokeWidth": 1
      },
      "encoding": {
        "x": {
          "field": "date",
          "type": "temporal"
        },
        "y": {
          "field": "pe_75",
          "type": "quantitative"
        },
        "color": {
          "value": "#F44336"
        }
      }
    }
  ]
}
```

## 📊 各期間統計摘要

| 期間 | 平均PE | 平均報酬 | R² | 最佳買點 | 最差買點 |
|:---:|:---:|:---:|:---:|:---|:---|
| 3個月 | 86.6 | +9.8% | 0.582 | 2026-09 (+59.7%) | 2025-11 (-23.3%) |
| 6個月 | 88.4 | +5.9% | 0.788 | 2026-06 (+48.1%) | 2025-11 (-26.1%) |
| 1年 | 93.5 | +0.5% | 1.000 | 2025-12 (+9.9%) | 2025-11 (-8.9%) |


## 🎯 使用說明

!!! tip "如何使用互動式圖表"
    1. **選擇投資期間**: 使用圖表上方的下拉選單選擇想要分析的投資期間（3個月至10年）
    2. **查看細節**: 將滑鼠移至圖表上的點，可查看該時點的詳細資訊（日期、本益比、報酬率）
    3. **解讀趨勢**: 觀察本益比與報酬率的關係，負相關表示低PE有較高報酬機會
    4. **對比期間**: 切換不同期間觀察短期與長期投資的差異

!!! warning "風險提示"
    - 過去表現不代表未來結果
    - 本分析基於歷史數據統計，實際報酬率會受到公司基本面變化、產業趨勢、總體經濟等多重因素影響
    - 應結合財報分析、產業研究、風險評估等多維度綜合判斷

---

*本報告由 Stock Analysis System v1.9.0 自動生成*
*數據更新時間: 2027-01-02 08:22:29 CST*
