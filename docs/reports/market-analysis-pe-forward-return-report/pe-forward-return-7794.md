---
title: "7794 宏碁智新 - 本益比與未來報酬率分析 (互動式)"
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
  - 居家生活
description: "7794 宏碁智新 (居家生活) 本益比與未來報酬率關係分析 - 互動式多期間版本"
---

# 7794 宏碁智新 - 本益比與未來報酬率分析

!!! info "報告資訊"
    - **股票代號**: 7794
    - **公司名稱**: 宏碁智新
    - **產業別**: 居家生活
    - **報告類型**: 互動式多期間分析
    - **可選期間**: 3個月, 6個月
    - **報告生成時間**: 2027-01-02 08:24:11 CST

## 📈 互動式圖表

使用下拉選單切換不同投資期間的回測結果。選擇「全部期間」可同時顯示所有期間的數據進行比較。

```vegalite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": "7794 宏碁智新 - 本益比與未來報酬率分析",
  "data": {
    "values": [
      {
        "horizon": "0.25y",
        "horizon_label": "3個月",
        "start_date": "2026-04-15",
        "pe_ratio": 33.5,
        "forward_return": -39.99,
        "start_price": 33.9,
        "start_year": 2026
      },
      {
        "horizon": "0.25y",
        "horizon_label": "3個月",
        "start_date": "2026-05-16",
        "pe_ratio": 28.1,
        "forward_return": 22.25,
        "start_price": 28.9,
        "start_year": 2026
      },
      {
        "horizon": "0.25y",
        "horizon_label": "3個月",
        "start_date": "2026-06-15",
        "pe_ratio": 28.7,
        "forward_return": 31.57,
        "start_price": 30.05,
        "start_year": 2026
      },
      {
        "horizon": "0.25y",
        "horizon_label": "3個月",
        "start_date": "2026-07-16",
        "pe_ratio": 26.9,
        "forward_return": -3.47,
        "start_price": 28.25,
        "start_year": 2026
      },
      {
        "horizon": "0.25y",
        "horizon_label": "3個月",
        "start_date": "2026-08-16",
        "pe_ratio": 27.75,
        "forward_return": -22.93,
        "start_price": 28.8,
        "start_year": 2026
      },
      {
        "horizon": "0.25y",
        "horizon_label": "3個月",
        "start_date": "2026-09-15",
        "pe_ratio": 27.95,
        "forward_return": -44.71,
        "start_price": 30.6,
        "start_year": 2026
      },
      {
        "horizon": "0.5y",
        "horizon_label": "6個月",
        "start_date": "2026-04-15",
        "pe_ratio": 33.5,
        "forward_return": -23.72,
        "start_price": 33.9,
        "start_year": 2026
      },
      {
        "horizon": "0.5y",
        "horizon_label": "6個月",
        "start_date": "2026-05-16",
        "pe_ratio": 28.1,
        "forward_return": -5.26,
        "start_price": 28.9,
        "start_year": 2026
      },
      {
        "horizon": "0.5y",
        "horizon_label": "6個月",
        "start_date": "2026-06-15",
        "pe_ratio": 28.7,
        "forward_return": -13.15,
        "start_price": 30.05,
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

!!! note "本益比河流帶水位: 24.6倍、26.9倍、27.8倍、28.1倍、29.7倍"

```vegalite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": "7794 宏碁智新 - 本益比河流帶",
  "data": {
    "values": [
      {
        "date": "2026-04-15",
        "price": 33.9,
        "pe": 33.5,
        "pe_10": 24.93,
        "pe_25": 27.22,
        "pe_50": 28.08,
        "pe_75": 28.44,
        "pe_90": 30.01
      },
      {
        "date": "2026-05-16",
        "price": 28.9,
        "pe": 28.1,
        "pe_10": 25.34,
        "pe_25": 27.67,
        "pe_50": 28.54,
        "pe_75": 28.9,
        "pe_90": 30.5
      },
      {
        "date": "2026-06-15",
        "price": 30.05,
        "pe": 28.7,
        "pe_10": 25.8,
        "pe_25": 28.17,
        "pe_50": 29.06,
        "pe_75": 29.42,
        "pe_90": 31.06
      },
      {
        "date": "2026-07-16",
        "price": 28.25,
        "pe": 26.9,
        "pe_10": 25.88,
        "pe_25": 28.25,
        "pe_50": 29.14,
        "pe_75": 29.51,
        "pe_90": 31.15
      },
      {
        "date": "2026-08-16",
        "price": 28.8,
        "pe": 27.75,
        "pe_10": 25.57,
        "pe_25": 27.92,
        "pe_50": 28.8,
        "pe_75": 29.16,
        "pe_90": 30.78
      },
      {
        "date": "2026-09-15",
        "price": 30.6,
        "pe": 27.95,
        "pe_10": 26.98,
        "pe_25": 29.45,
        "pe_50": 30.38,
        "pe_75": 30.76,
        "pe_90": 32.47
      },
      {
        "date": "2026-10-16",
        "price": 28.0,
        "pe": 27.5,
        "pe_10": 25.09,
        "pe_25": 27.39,
        "pe_50": 28.25,
        "pe_75": 28.61,
        "pe_90": 30.2
      },
      {
        "date": "2026-11-15",
        "price": 26.1,
        "pe": 24.0,
        "pe_10": 26.8,
        "pe_25": 29.25,
        "pe_50": 30.18,
        "pe_75": 30.56,
        "pe_90": 32.26
      },
      {
        "date": "2026-12-16",
        "price": 26.4,
        "pe": 24.8,
        "pe_10": 26.23,
        "pe_25": 28.64,
        "pe_50": 29.54,
        "pe_75": 29.91,
        "pe_90": 31.57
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
            "title": "PE 10% (24.6倍)",
            "format": ".1f"
          },
          {
            "field": "pe_50",
            "type": "quantitative",
            "title": "PE 50% (27.8倍)",
            "format": ".1f"
          },
          {
            "field": "pe_90",
            "type": "quantitative",
            "title": "PE 90% (29.7倍)",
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
| 3個月 | 28.8 | -9.6% | 0.132 | 2026-06 (+31.6%) | 2026-09 (-44.7%) |
| 6個月 | 30.1 | -14.0% | 0.889 | 2026-05 (-5.3%) | 2026-04 (-23.7%) |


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
*數據更新時間: 2027-01-02 08:24:11 CST*
