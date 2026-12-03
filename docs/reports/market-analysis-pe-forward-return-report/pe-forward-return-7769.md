---
title: "7769 鴻勁 - 本益比與未來報酬率分析 (互動式)"
authors:
  - Stock Analysis System
date: "2026-12-03"
categories:
  - 市場分析
  - 估值分析
tags:
  - 台股
  - 本益比
  - 未來報酬
  - 互動式圖表
  - 半導體業
description: "7769 鴻勁 (半導體業) 本益比與未來報酬率關係分析 - 互動式多期間版本"
---

# 7769 鴻勁 - 本益比與未來報酬率分析

!!! info "報告資訊"
    - **股票代號**: 7769
    - **公司名稱**: 鴻勁
    - **產業別**: 半導體業
    - **報告類型**: 互動式多期間分析
    - **可選期間**: 3個月, 6個月
    - **報告生成時間**: 2026-12-03 12:31:42 CST

## 📈 互動式圖表

使用下拉選單切換不同投資期間的回測結果。選擇「全部期間」可同時顯示所有期間的數據進行比較。

```vegalite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": "7769 鴻勁 - 本益比與未來報酬率分析",
  "data": {
    "values": [
      {
        "horizon": "0.25y",
        "horizon_label": "3個月",
        "start_date": "2025-11-15",
        "pe_ratio": 2705.0,
        "forward_return": 60.57,
        "start_price": 3000.0,
        "start_year": 2025
      },
      {
        "horizon": "0.25y",
        "horizon_label": "3個月",
        "start_date": "2025-12-16",
        "pe_ratio": 2785.0,
        "forward_return": 9.82,
        "start_price": 3425.0,
        "start_year": 2025
      },
      {
        "horizon": "0.25y",
        "horizon_label": "3個月",
        "start_date": "2026-01-16",
        "pe_ratio": 3060.0,
        "forward_return": 1006.24,
        "start_price": 3750.0,
        "start_year": 2026
      },
      {
        "horizon": "0.25y",
        "horizon_label": "3個月",
        "start_date": "2026-02-14",
        "pe_ratio": 3600.0,
        "forward_return": 760.62,
        "start_price": 4860.0,
        "start_year": 2026
      },
      {
        "horizon": "0.25y",
        "horizon_label": "3個月",
        "start_date": "2026-03-16",
        "pe_ratio": 3450.0,
        "forward_return": 463.62,
        "start_price": 3505.0,
        "start_year": 2026
      },
      {
        "horizon": "0.25y",
        "horizon_label": "3個月",
        "start_date": "2026-04-15",
        "pe_ratio": 3645.0,
        "forward_return": 155.18,
        "start_price": 4945.0,
        "start_year": 2026
      },
      {
        "horizon": "0.25y",
        "horizon_label": "3個月",
        "start_date": "2026-05-16",
        "pe_ratio": 5030.0,
        "forward_return": -73.26,
        "start_price": 8260.0,
        "start_year": 2026
      },
      {
        "horizon": "0.25y",
        "horizon_label": "3個月",
        "start_date": "2026-06-15",
        "pe_ratio": 6230.0,
        "forward_return": -44.82,
        "start_price": 6470.0,
        "start_year": 2026
      },
      {
        "horizon": "0.25y",
        "horizon_label": "3個月",
        "start_date": "2026-07-16",
        "pe_ratio": 5060.0,
        "forward_return": 21.45,
        "start_price": 6180.0,
        "start_year": 2026
      },
      {
        "horizon": "0.5y",
        "horizon_label": "6個月",
        "start_date": "2025-11-15",
        "pe_ratio": 2705.0,
        "forward_return": 672.0,
        "start_price": 3000.0,
        "start_year": 2025
      },
      {
        "horizon": "0.5y",
        "horizon_label": "6個月",
        "start_date": "2025-12-16",
        "pe_ratio": 2785.0,
        "forward_return": 181.48,
        "start_price": 3425.0,
        "start_year": 2025
      },
      {
        "horizon": "0.5y",
        "horizon_label": "6個月",
        "start_date": "2026-01-16",
        "pe_ratio": 3060.0,
        "forward_return": 179.88,
        "start_price": 3750.0,
        "start_year": 2026
      },
      {
        "horizon": "0.5y",
        "horizon_label": "6個月",
        "start_date": "2026-02-14",
        "pe_ratio": 3600.0,
        "forward_return": 48.83,
        "start_price": 4860.0,
        "start_year": 2026
      },
      {
        "horizon": "0.5y",
        "horizon_label": "6個月",
        "start_date": "2026-03-16",
        "pe_ratio": 3450.0,
        "forward_return": 191.1,
        "start_price": 3505.0,
        "start_year": 2026
      },
      {
        "horizon": "0.5y",
        "horizon_label": "6個月",
        "start_date": "2026-04-15",
        "pe_ratio": 3645.0,
        "forward_return": 75.51,
        "start_price": 4945.0,
        "start_year": 2026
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
          "0.5y"
        ],
        "labels": [
          "全部期間",
          "3個月",
          "6個月"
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

!!! note "本益比河流帶水位: 2812.5倍、3352.5倍、4337.5倍、5393.8倍、5804.0倍"

```vegalite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": "7769 鴻勁 - 本益比河流帶",
  "data": {
    "values": [
      {
        "date": "2025-11-15",
        "price": 3000.0,
        "pe": 2705.0,
        "pe_10": 3119.22,
        "pe_25": 3718.11,
        "pe_50": 4810.54,
        "pe_75": 5981.98,
        "pe_90": 6436.97
      },
      {
        "date": "2025-12-16",
        "price": 3425.0,
        "pe": 2785.0,
        "pe_10": 3458.82,
        "pe_25": 4122.91,
        "pe_50": 5334.27,
        "pe_75": 6633.25,
        "pe_90": 7137.77
      },
      {
        "date": "2026-01-16",
        "price": 3750.0,
        "pe": 3060.0,
        "pe_10": 3446.69,
        "pe_25": 4108.46,
        "pe_50": 5315.56,
        "pe_75": 6609.99,
        "pe_90": 7112.75
      },
      {
        "date": "2026-02-14",
        "price": 4860.0,
        "pe": 3600.0,
        "pe_10": 3796.88,
        "pe_25": 4525.88,
        "pe_50": 5855.62,
        "pe_75": 7281.56,
        "pe_90": 7835.4
      },
      {
        "date": "2026-03-16",
        "price": 3505.0,
        "pe": 3450.0,
        "pe_10": 2857.34,
        "pe_25": 3405.95,
        "pe_50": 4406.65,
        "pe_75": 5479.74,
        "pe_90": 5896.53
      },
      {
        "date": "2026-04-15",
        "price": 4945.0,
        "pe": 3645.0,
        "pe_10": 3815.59,
        "pe_25": 4548.18,
        "pe_50": 5884.48,
        "pe_75": 7317.45,
        "pe_90": 7874.01
      },
      {
        "date": "2026-05-16",
        "price": 8260.0,
        "pe": 5030.0,
        "pe_10": 4618.54,
        "pe_25": 5505.3,
        "pe_50": 7122.81,
        "pe_75": 8857.33,
        "pe_90": 9531.02
      },
      {
        "date": "2026-06-15",
        "price": 6470.0,
        "pe": 6230.0,
        "pe_10": 2920.85,
        "pe_25": 3481.65,
        "pe_50": 4504.59,
        "pe_75": 5601.53,
        "pe_90": 6027.59
      },
      {
        "date": "2026-07-16",
        "price": 6180.0,
        "pe": 5060.0,
        "pe_10": 3435.03,
        "pe_25": 4094.56,
        "pe_50": 5297.58,
        "pe_75": 6587.62,
        "pe_90": 7088.68
      },
      {
        "date": "2026-08-16",
        "price": 5860.0,
        "pe": 5845.0,
        "pe_10": 2819.72,
        "pe_25": 3361.1,
        "pe_50": 4348.63,
        "pe_75": 5407.59,
        "pe_90": 5818.89
      },
      {
        "date": "2026-09-15",
        "price": 5505.0,
        "pe": 5380.0,
        "pe_10": 2877.85,
        "pe_25": 3430.39,
        "pe_50": 4438.28,
        "pe_75": 5519.07,
        "pe_90": 5938.85
      },
      {
        "date": "2026-10-16",
        "price": 6490.0,
        "pe": 5435.0,
        "pe_10": 3358.44,
        "pe_25": 4003.26,
        "pe_50": 5179.46,
        "pe_75": 6440.74,
        "pe_90": 6930.63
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
            "title": "PE 10% (2812.5倍)",
            "format": ".1f"
          },
          {
            "field": "pe_50",
            "type": "quantitative",
            "title": "PE 50% (4337.5倍)",
            "format": ".1f"
          },
          {
            "field": "pe_90",
            "type": "quantitative",
            "title": "PE 90% (5804.0倍)",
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
| 3個月 | 3951.7 | +262.2% | 0.198 | 2026-01 (+1006.2%) | 2026-05 (-73.3%) |
| 6個月 | 3207.5 | +224.8% | 0.529 | 2025-11 (+672.0%) | 2026-02 (+48.8%) |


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
*數據更新時間: 2026-12-03 12:31:42 CST*
