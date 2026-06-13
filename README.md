# 🐘 Module 14: PostgreSQL Advanced Data Manipulation Techniques

> PostgreSQL-এর Advanced SQL — Table পরিবর্তন, Constraints, Filtering, Functions — সব কিছু real E-Commerce database দিয়ে শেখা।

---

## 📋 টপিক তালিকা

| # | টপিক | সময় |
|---|------|------|
| 14-1 | [ALTER Table & Constraints](#14-1-alter-table--constraints) | 13 min |
| 14-2 | [ALTER Default Values & Column Constraints](#14-2-alter-default-values--column-constraints) | 14 min |
| 14-3 | [SELECT Basics: Sorting & Aliases](#14-3-select-basics-sorting--aliases) | 14 min |
| 14-4 | [DISTINCT & WHERE Filtering](#14-4-distinct--where-filtering) | 9 min |
| 14-5 | [Filtering with AND & OR](#14-5-filtering-with-and--or) | 12 min |
| 14-6 | [Comparison, BETWEEN & IN](#14-6-comparison-between--in) | 12 min |
| 14-7 | [LIKE vs ILIKE](#14-7-like-vs-ilike) | 9 min |
| 14-8 | [NOT & Scalar Functions](#14-8-not--scalar-functions) | 10 min |
| 14-9 | [Aggregate Functions Explained](#14-9-aggregate-functions-explained) | 11 min |

---

## 🗄️ এই Module-এ যে Database ব্যবহার হবে

সব উদাহরণ একটি **E-Commerce Database** দিয়ে দেখানো হয়েছে:

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│    users     │     │   products   │     │    orders    │
├──────────────┤     ├──────────────┤     ├──────────────┤
│ id           │────►│ id           │     │ id           │
│ name         │     │ name         │◄────│ product_id   │
│ email        │     │ price        │     │ user_id      │◄──┐
│ age          │     │ category     │     │ quantity     │   │
│ city         │     │ stock        │     │ total_price  │   │
│ is_active    │     │ is_active    │     │ status       │   │
│ created_at   │     │ created_at   │     │ created_at   │   │
└──────────────┘     └──────────────┘     └──────────────┘   │
       └─────────────────────────────────────────────────────┘
```

---

## 💡 মূল ধারণাগুলো এক নজরে

| SQL Command | কাজ | উদাহরণ |
|------------|-----|---------|
| `ALTER TABLE` | Table structure বদলাও | Column যোগ/মুছো |
| `ADD CONSTRAINT` | Rule যোগ করো | `NOT NULL`, `UNIQUE` |
| `SET DEFAULT` | Default value সেট করো | `DEFAULT 'user'` |
| `ORDER BY` | ফলাফল sort করো | `ASC` / `DESC` |
| `AS` | নাম বদলাও (alias) | `price AS "মূল্য"` |
| `DISTINCT` | Duplicate বাদ দাও | একটাই category |
| `WHERE` | Filter করো | `WHERE price > 1000` |
| `AND` / `OR` | একাধিক condition | `WHERE age > 18 AND city = 'Dhaka'` |
| `BETWEEN` | Range filter | `BETWEEN 1000 AND 5000` |
| `IN` | List থেকে match | `IN ('Dhaka', 'CTG')` |
| `LIKE` | Pattern match (case-sensitive) | `LIKE 'A%'` |
| `ILIKE` | Pattern match (case-insensitive) | `ILIKE '%phone%'` |
| `NOT` | Condition উল্টো করো | `NOT IN`, `NOT LIKE` |
| `UPPER/LOWER` | Text transform | `UPPER('hello')` |
| `COUNT/SUM/AVG` | Group calculation | Total, Average |

---

## 🔗 দ্রুত রিভিশনের জন্য

→ বিস্তারিত ব্যাখ্যা + কোড উদাহরণের জন্য দেখুন **[concepts.md](./concepts.md)**

---

> 📁 **ফাইল স্ট্রাকচার:**
> ```
> postgresql-module14/
> ├── README.md      ← এই ফাইল (overview + quick reference)
> └── concepts.md    ← বিস্তারিত ব্যাখ্যা + real project SQL
> ```