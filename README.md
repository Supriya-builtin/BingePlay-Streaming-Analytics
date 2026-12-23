# BingePlay — SQL & Python Engagement Analytics

End-to-end SQL + Python analysis of the **BingePlay** streaming dataset (`bingeplay` database in MySQL 8.0), executed and documented inside `bingeplay_Supriya.ipynb` as part of the Unlox Academy Data Science & Data Analytics track.

## Tech Stack
- **Database:** MySQL 8.0 (`bingeplay` schema)
- **Language & Runtime:** Python 3, Jupyter Notebook
- **Libraries:** `pandas`, `SQLAlchemy` (`URL.create` for safe special-character password handling)

## Dataset Overview
| Table | Rows | Key Columns |
| :--- | ---: | :--- |
| `users` | 3,000 | `user_id`, `signup_date` |
| `subscriptions` | 4,497 | `subscription_id`, `user_id`, `plan`, `start_date`, `end_date`, `status`, `monthly_price_inr` |
| `shows` | 100 | `show_id`, `title`, `category`, `language`, `release_year`, `imdb_rating`, `is_original`, `min_plan` |
| `watch_sessions` | 100,351 | `session_id`, `user_id`, `show_id`, `session_date`, `watch_minutes`, `device_type`, `completed` |
| `ratings` | 5,000 | `rating_id`, `user_id`, `show_id`, `stars`, `rated_date` |

## Analysis Summary (Q1–Q12)

### Tier 1 — Core Metrics & Catalog
- **Q1 — Active Revenue:** Monthly revenue breakdown across active plans.
- **Q2 — Signup Momentum:** User acquisition trends over time.
- **Q3 — Device Analytics:** **Mobile** leads volume (`50,172` sessions, `1,504,355` minutes); average session length (~`30` min) and completion rates (~`60%`, highest on **Laptop** at `60.51%`) stay consistent across devices.
- **Q4 — Rating Distribution:** **71.34%** positive share (`4–5` stars), led by **5 stars** (`1,786`, `35.72%`) and **4 stars** (`1,781`, `35.62%`).
- **Q5 — Originals vs. Acquired:** **Acquired** outnumbers **Originals** (`70` vs. `30`), while **Originals** average a higher IMDb rating (**7.92** vs. **6.63**) at nearly the same release year (`2020.4` vs. `2020.7`).

### Tier 2 — Cohorts, Hygiene & Retention
- **Q6 — Binge Day Detection:** **414** binge days (`5+` sessions on the same show and date) in Q2 2024, topped by `U02292` on `S080` (`2024-06-30`, `15` sessions, `700` minutes).
- **Q7 — Q1 Signups Who Never Watched:** **226** Q1 2024 signups with zero watch sessions, safely queried via `LEFT JOIN ... IS NULL` to avoid `NULL` traps.
- **Q8 — Over-Paying Premium/Family Users:** **7** active higher-tier accounts (`1` Family at ₹699/mo, `6` Premium at ₹399/mo) whose watch history only covers Basic-tier shows.
- **Q9 — Upgrade Success Cohort:** **55** January 2024 signups who started on **Basic**, upgraded to **Premium** or **Family**, and remain active.
- **Q10 — Cliffhanger Comebacks:** **4,279** incomplete sessions (`completed = 0`) followed by a rewatch of the same show within `1–7` days using `LEAD()` and `DATEDIFF()`.

### Tier 3 — Streaks & Churn Signals
- **Q11 — Consecutive-Week Engagement:** **1,675** users hit streaks of `4+` consecutive ISO active weeks (gaps-and-islands), with **7 users** reaching **26 weeks**.
- **Q12 — Churn Signal Detection:** **390** users saw a `50%+` session drop from May to June 2024 via a CTE and `LAG()`, including extreme drops on `U01425` and `U01909` (`97` → `2` sessions).

## Gotchas Resolved During Execution
- **Column naming:** Verified actual MySQL column names (`watch_minutes`, `stars`) via `SHOW COLUMNS` before finalizing queries.
- **Special characters in credentials:** Used SQLAlchemy's `URL.create(...)` so `@` in the database password didn't break connection parsing.
- **Python vs. MySQL `%` formatting:** Escaped `DATE_FORMAT` specifiers as `%%Y-%%m` inside triple-quoted Python SQL strings.

## Repository Structure
```text
├── bingeplay_Supriya.ipynb
└── README.md
