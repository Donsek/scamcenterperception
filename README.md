# Scam Centers as Political Weapons in Myanmar’s Conflict

**Telegram Discourse Analysis (2022–2026)**

This repository contains the data processing, keyword filtering, and time-series analysis used in the article:

> **"Scam Centers as Political Weapons in Myanmar’s Conflict"**

The project examines how major political and armed actors in Myanmar discuss scam centers on Telegram, and how this discourse evolved over time.

The analysis focuses on **frequency trends, narrative escalation, and politicization patterns**, rather than operational scam activity itself.

---

# Research Objective

The primary goal is to analyze:

* How scam centers appear in official Telegram communications
* When scam centers became politically salient
* Which actors intensified communication
* Whether scam centers became part of political conflict narratives

This repository specifically provides:

* Dataset preparation
* Keyword filtering
* Actor mapping
* Time-series analysis
* Rolling average visualization

---

# Data Sources

The dataset consists of Telegram posts collected from official actor-affiliated channels.

## Government-aligned channels

| Actor | Telegram                                                             |
| ----- | -------------------------------------------------------------------- |
| GOV 1 | [https://t.me/nationalnewschannel](https://t.me/nationalnewschannel) |
| GOV 2 | [https://t.me/hminewai](https://t.me/hminewai)                       |

---

## Resistance and Ethnic Armed Organizations

| Actor        | Telegram                                                                         |
| ------------ | -------------------------------------------------------------------------------- |
| NUG          | [https://t.me/nugmyanmar](https://t.me/nugmyanmar)                               |
| Arakan Army  | [https://t.me/aainfodesk](https://t.me/aainfodesk)                               |
| PSLF/TNLA    | [https://t.me/taangtv2023](https://t.me/taangtv2023)                             |
| KNU          | [https://t.me/Karen_Information_Center](https://t.me/Karen_Information_Center)   |
| Chin Council | [https://t.me/Chinlandinformationcenter](https://t.me/Chinlandinformationcenter) |

---

# Dataset Structure

Each row represents one Telegram post.

Columns:

| Column  | Description             |
| ------- | ----------------------- |
| date    | Post publication date   |
| actor   | Actor name              |
| text    | Post content            |
| channel | Telegram source channel |

---

# Keyword Filtering

Posts were filtered using multilingual keyword matching.

The keyword list covers:

* Scam terminology
* Cybercrime
* Human trafficking
* Forced labour
* Money laundering
* Scam locations

---

# English Keywords

```python
KW_EN = [
    r"\bscam\s*cent(er|re)s?\b",
    r"\bcall\s*cent(er|re)s?\b",
    r"\bcyber\s*scam(s)?\b",
    r"\bcyber\s*crime(s)?\b",
    r"\bonline\s*scam(s)?\b",
    r"\binternet\s*scam(s)?\b",
    r"\bfraud\b",
    r"\bonline\s*fraud\b",
    r"\bpig\s*butchering\b",
    r"\bromance\s*scam\b",
    r"\binvestment\s*scam\b",
    r"\bphishing\b",
    r"\bOTP\b",
    r"\bSIM\s*swap\b",
    r"\bmoney\s*mule(s)?\b",
    r"\bmule\s*account(s)?\b",
    r"\bmoney\s*launder(ing|ed)?\b",
    r"\bcrypto\s*scam(s)?\b",
    r"\bforced\s*labou?r\b",
    r"\bhuman\s*traffick(ing|ed)?\b",
    r"\babduct(ed|ion)?\b",
    r"\bkidnap(ped|ping)?\b",
]
```

---

# Burmese Keywords

```python
KW_MY = [
    r"စကမ်",
    r"လိမ်လည်",
    r"အွန်လိုင်းလိမ်လည်",
    r"အင်တာနက်လိမ်လည်",
    r"ဖုန်းခေါ်စင်တာ",
    r"ဆိုက်ဘာရာဇဝတ်မှု",
    r"လူကုန်ကူးမှု",
    r"အဓမ္မအလုပ်ခိုင်း",
    r"ပြန်ပေးဆွဲ",
    r"ငွေလျှော်",
]
```

---

# Location Keywords

```python
KW_PLACES = [
    r"\bMyawaddy\b", r"မြဝတီ",
    r"\bShwe\s*Kokko\b", r"ရွှေကုက္ကို",
    r"\bKK\s*Park\b", r"ကေကေပတ်",
    r"\bMae\s*Sot\b", r"မဲဆော့",
    r"\bLaukkai\b", r"လောက်ကိုင်",
    r"\bMong\s*La\b", r"မောင်လ",
]
```

---

# Methodology

## Step 1: Keyword filtering

Posts mentioning scam-related keywords were extracted.

---

## Step 2: Actor mapping

Telegram channels were mapped to actors:

Example:

```python
channel_to_actor = {
    "AA Info Desk": "Arakan Army",
    "Karen Information Center -KIC": "KNU",
    "NUG Myanmar": "NUG",
}
```

---

## Step 3: Daily aggregation

Posts were grouped:

```python
daily_actor =
df.groupby(['date', 'actor']).size()
```

---

## Step 4: Rolling average calculation

A 7-day rolling average was used to smooth volatility:

```python
roll7 = pivot.rolling(7, min_periods=1).mean()
```

This allows trend identification.

---

## Step 5: Weekly resampling

To improve readability:

```python
roll7_w = roll7.resample('W').mean()
```

---

# Visualization

Three main visualizations were generated:

![alt text](image.png)

![alt text](image-1.png)

![alt text](image-2.png)

---

# 1. Government actors trend

Shows:

* GOV 1
* GOV 2

Key finding:

Government communication increased significantly during 2024–2025.

---

# 2. Resistance actors trend

Shows:

* KNU
* NUG
* PSLF/TNLA

Key finding:

KNU shows strongest escalation during 2025.

---

# 3. Overall trend

Combined trend across all actors.

Key finding:

Clear long-term increase in scam center discourse intensity.

Peak observed in late 2025.

---

# Interpretation

The analysis shows:

Scam center discourse evolved from:

Low-frequency issue

into

High-frequency political topic.

---

This supports the article’s conclusion:

Scam centers became part of political communication.

---

# Key Findings Summary

Main empirical observations:

• Scam center discourse increased significantly after 2024

• Multiple actors intensified communication simultaneously

• Government and resistance actors both engaged

• Scam centers became politically salient topic

---

# Limitations

This analysis measures:

communication frequency

not:

actual scam activity

Telegram content reflects:

political communication

not ground truth.

---