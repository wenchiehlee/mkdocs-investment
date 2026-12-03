---
title: "7805 威聯通 - 本益比與未來報酬率分析 (互動式)"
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
  - 數位雲端
description: "7805 威聯通 (數位雲端) 本益比與未來報酬率關係分析 - 互動式多期間版本"
---

# 7805 威聯通 - 本益比與未來報酬率分析

!!! info "報告資訊"
    - **股票代號**: 7805
    - **公司名稱**: 威聯通
    - **產業別**: 數位雲端
    - **報告類型**: 互動式多期間分析
    - **可選期間**: 3個月, 6個月
    - **報告生成時間**: 2026-12-03 12:31:42 CST

## 📈 互動式圖表

使用下拉選單切換不同投資期間的回測結果。選擇「全部期間」可同時顯示所有期間的數據進行比較。

```vegalite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": "7805 威聯通 - 本益比與未來報酬率分析",
  "data": {
    "values": [
      {
        "horizon": "0.25y",
        "horizon_label": "3個月",
        "start_date": "2025-12-16",
        "pe_ratio": 651.0,
        "forward_return": -42.19,
        "start_price": 760.0,
        "start_year": 2025
      },
      {
        "horizon": "0.25y",
        "horizon_label": "3個月",
        "start_date": "2026-01-16",
        "pe_ratio": 545.0,
        "forward_return": 212.72,
        "start_price": 548.0,
        "start_year": 2026
      },
      {
        "horizon": "0.25y",
        "horizon_label": "3個月",
        "start_date": "2026-02-14",
        "pe_ratio": 533.0,
        "forward_return": 131.62,
        "start_price": 648.0,
        "start_year": 2026
      },
      {
        "horizon": "0.25y",
        "horizon_label": "3個月",
        "start_date": "2026-03-16",
        "pe_ratio": 562.0,
        "forward_return": -8.75,
        "start_price": 664.0,
        "start_year": 2026
      },
      {
        "horizon": "0.25y",
        "horizon_label": "3個月",
        "start_date": "2026-04-15",
        "pe_ratio": 654.0,
        "forward_return": -23.3,
        "start_price": 688.0,
        "start_year": 2026
      },
      {
        "horizon": "0.25y",
        "horizon_label": "3個月",
        "start_date": "2026-05-16",
        "pe_ratio": 690.0,
        "forward_return": -77.72,
        "start_price": 797.0,
        "start_year": 2026
      },
      {
        "horizon": "0.25y",
        "horizon_label": "3個月",
        "start_date": "2026-06-15",
        "pe_ratio": 645.0,
        "forward_return": -57.77,
        "start_price": 661.0,
        "start_year": 2026
      },
      {
        "horizon": "0.25y",
        "horizon_label": "3個月",
        "start_date": "2026-07-16",
        "pe_ratio": 565.0,
        "forward_return": -56.63,
        "start_price": 606.0,
        "start_year": 2026
      },
      {
        "horizon": "0.5y",
        "horizon_label": "6個月",
        "start_date": "2025-12-16",
        "pe_ratio": 651.0,
        "forward_return": -24.82,
        "start_price": 760.0,
        "start_year": 2025
      },
      {
        "horizon": "0.5y",
        "horizon_label": "6個月",
        "start_date": "2026-01-16",
        "pe_ratio": 545.0,
        "forward_return": 38.51,
        "start_price": 548.0,
        "start_year": 2026
      },
      {
        "horizon": "0.5y",
        "horizon_label": "6個月",
        "start_date": "2026-02-14",
        "pe_ratio": 533.0,
        "forward_return": -29.09,
        "start_price": 648.0,
        "start_year": 2026
      },
      {
        "horizon": "0.5y",
        "horizon_label": "6個月",
        "start_date": "2026-03-16",
        "pe_ratio": 562.0,
        "forward_return": -32.15,
        "start_price": 664.0,
        "start_year": 2026
      },
      {
        "horizon": "0.5y",
        "horizon_label": "6個月",
        "start_date": "2026-04-15",
        "pe_ratio": 654.0,
        "forward_return": -40.82,
        "start_price": 688.0,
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

!!! note "本益比河流帶水位: 489.0倍、519.5倍、562.0倍、648.0倍、654.0倍"

```vegalite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": "7805 威聯通 - 本益比河流帶",
  "data": {
    "values": [
      {
        "date": "2025-12-16",
        "price": 760.0,
        "pe": 651.0,
        "pe_10": 570.88,
        "pe_25": 606.48,
        "pe_50": 656.1,
        "pe_75": 756.5,
        "pe_90": 763.5
      },
      {
        "date": "2026-01-16",
        "price": 548.0,
        "pe": 545.0,
        "pe_10": 491.69,
        "pe_25": 522.36,
        "pe_50": 565.09,
        "pe_75": 651.57,
        "pe_90": 657.6
      },
      {
        "date": "2026-02-14",
        "price": 648.0,
        "pe": 533.0,
        "pe_10": 594.51,
        "pe_25": 631.59,
        "pe_50": 683.26,
        "pe_75": 787.81,
        "pe_90": 795.11
      },
      {
        "date": "2026-03-16",
        "price": 664.0,
        "pe": 562.0,
        "pe_10": 577.75,
        "pe_25": 613.79,
        "pe_50": 664.0,
        "pe_75": 765.61,
        "pe_90": 772.7
      },
      {
        "date": "2026-04-15",
        "price": 688.0,
        "pe": 654.0,
        "pe_10": 514.42,
        "pe_25": 546.51,
        "pe_50": 591.22,
        "pe_75": 681.69,
        "pe_90": 688.0
      },
      {
        "date": "2026-05-16",
        "price": 797.0,
        "pe": 690.0,
        "pe_10": 564.83,
        "pe_25": 600.06,
        "pe_50": 649.15,
        "pe_75": 748.49,
        "pe_90": 755.42
      },
      {
        "date": "2026-06-15",
        "price": 661.0,
        "pe": 645.0,
        "pe_10": 501.13,
        "pe_25": 532.39,
        "pe_50": 575.94,
        "pe_75": 664.07,
        "pe_90": 670.22
      },
      {
        "date": "2026-07-16",
        "price": 606.0,
        "pe": 565.0,
        "pe_10": 524.48,
        "pe_25": 557.2,
        "pe_50": 602.78,
        "pe_75": 695.02,
        "pe_90": 701.46
      },
      {
        "date": "2026-08-16",
        "price": 508.0,
        "pe": 506.0,
        "pe_10": 490.93,
        "pe_25": 521.55,
        "pe_50": 564.22,
        "pe_75": 650.56,
        "pe_90": 656.58
      },
      {
        "date": "2026-09-15",
        "price": 494.0,
        "pe": 489.0,
        "pe_10": 494.0,
        "pe_25": 524.81,
        "pe_50": 567.75,
        "pe_75": 654.63,
        "pe_90": 660.69
      },
      {
        "date": "2026-10-16",
        "price": 491.0,
        "pe": 488.0,
        "pe_10": 492.01,
        "pe_25": 522.69,
        "pe_50": 565.45,
        "pe_75": 651.98,
        "pe_90": 658.02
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
            "title": "PE 10% (489.0倍)",
            "format": ".1f"
          },
          {
            "field": "pe_50",
            "type": "quantitative",
            "title": "PE 50% (562.0倍)",
            "format": ".1f"
          },
          {
            "field": "pe_90",
            "type": "quantitative",
            "title": "PE 90% (654.0倍)",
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
| 3個月 | 605.6 | +9.8% | 0.510 | 2026-01 (+212.7%) | 2026-05 (-77.7%) |
| 6個月 | 589.0 | -17.7% | 0.203 | 2026-01 (+38.5%) | 2026-04 (-40.8%) |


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
