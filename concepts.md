# 📚 PostgreSQL Module 14 — বিস্তারিত Concepts গাইড

> **লক্ষ্য:** একবার পড়লেই সব মনে পড়ে যাবে।
> প্রতিটি concept → বাংলা ব্যাখ্যা → real-life analogy → industry SQL।

---

## 🗄️ প্রথমে Database তৈরি করো (সব উদাহরণ এই table-এ)

```sql
-- Users table
CREATE TABLE users (
  id         SERIAL PRIMARY KEY,
  name       VARCHAR(100) NOT NULL,
  email      VARCHAR(255) UNIQUE NOT NULL,
  age        INTEGER,
  city       VARCHAR(50),
  is_active  BOOLEAN DEFAULT true,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Products table
CREATE TABLE products (
  id          SERIAL PRIMARY KEY,
  name        VARCHAR(150) NOT NULL,
  price       DECIMAL(10, 2) NOT NULL,
  category    VARCHAR(50),
  brand       VARCHAR(50),
  stock       INTEGER DEFAULT 0,
  is_active   BOOLEAN DEFAULT true,
  created_at  TIMESTAMPTZ DEFAULT NOW()
);

-- Sample data
INSERT INTO users (name, email, age, city) VALUES
  ('রহিম আহমেদ',   'rahim@email.com',   28, 'Dhaka'),
  ('করিম মিয়া',   'karim@email.com',   35, 'Chittagong'),
  ('সাদিয়া ইসলাম', 'sadia@email.com',  22, 'Dhaka'),
  ('তানভীর হোসেন', 'tanvir@email.com', 40, 'Sylhet'),
  ('নাফিসা বেগম',  'nafisa@email.com', 19, 'Dhaka'),
  ('রাফি করিম',    'rafi@email.com',   NULL, 'Rajshahi');

INSERT INTO products (name, price, category, brand, stock) VALUES
  ('iPhone 15',       120000, 'Electronics', 'Apple',   30),
  ('Samsung S24',      95000, 'Electronics', 'Samsung', 45),
  ('MacBook Pro',     250000, 'Electronics', 'Apple',    8),
  ('Sony Headphones',  15000, 'Electronics', 'Sony',    60),
  ('Polo Shirt',        1500, 'Clothing',    'H&M',    200),
  ('Jeans',             3500, 'Clothing',    'Levi',   150),
  ('Running Shoes',     8000, 'Footwear',   'Nike',    80),
  ('Cricket Bat',       4500, 'Sports',     'DSC',     25),
  ('Rice Cooker',       5500, 'Appliance',  'Walton',  40),
  ('Blender',           3200, 'Appliance',  'Vision',   0); -- out of stock
```

---

## 14-1: ALTER Table & Constraints

### 🔵 বাংলা ব্যাখ্যা

**ALTER TABLE** = তৈরি হয়ে যাওয়া table-এর structure পরিবর্তন করো।
Data মুছে নতুন table না বানিয়ে, পুরনো table-এই column যোগ/বাদ/পরিবর্তন করা যায়।

```
Real-life analogy:
বাড়ি তৈরি হওয়ার পরে নতুন ঘর যোগ করা  →  ALTER TABLE ... ADD COLUMN
একটি ঘর ভেঙে ফেলা                      →  ALTER TABLE ... DROP COLUMN
ঘরের নাম বদলানো                         →  ALTER TABLE ... RENAME COLUMN
```

**Constraints** = Table-এর data-র উপর rule বসানো।
```
NOT NULL   → column খালি রাখা যাবে না
UNIQUE     → duplicate value নয়
CHECK      → নির্দিষ্ট condition পূরণ করতে হবে
PRIMARY KEY → unique + not null
FOREIGN KEY → অন্য table-এর id reference করে
```

### 💻 Real Project SQL

```sql
-- ── Column যোগ করা ──
-- Products table-এ 'description' column নেই — যোগ করতে হবে
ALTER TABLE products
  ADD COLUMN description TEXT;

-- একসাথে একাধিক column যোগ
ALTER TABLE products
  ADD COLUMN weight      DECIMAL(5, 2),   -- কেজিতে
  ADD COLUMN is_featured BOOLEAN DEFAULT false,
  ADD COLUMN views       INTEGER DEFAULT 0;

-- Users table-এ phone যোগ করা
ALTER TABLE users
  ADD COLUMN phone VARCHAR(15),
  ADD COLUMN role  VARCHAR(20) DEFAULT 'user';


-- ── Column বাদ দেওয়া ──
ALTER TABLE products
  DROP COLUMN IF EXISTS views;   -- IF EXISTS → column না থাকলে error নয়


-- ── Column rename করা ──
ALTER TABLE products
  RENAME COLUMN brand TO manufacturer;


-- ── Column-এর type বদলানো ──
ALTER TABLE users
  ALTER COLUMN phone TYPE VARCHAR(20); -- 15 থেকে 20 বড় করা


-- ── Constraint যোগ করা ──

-- CHECK constraint: price অবশ্যই positive হতে হবে
ALTER TABLE products
  ADD CONSTRAINT chk_price_positive
  CHECK (price > 0);

-- CHECK constraint: stock negative হবে না
ALTER TABLE products
  ADD CONSTRAINT chk_stock_non_negative
  CHECK (stock >= 0);

-- UNIQUE constraint
ALTER TABLE users
  ADD CONSTRAINT uq_users_phone
  UNIQUE (phone);

-- NOT NULL constraint যোগ করা
ALTER TABLE products
  ALTER COLUMN name SET NOT NULL;


-- ── Constraint বাদ দেওয়া ──
ALTER TABLE products
  DROP CONSTRAINT IF EXISTS chk_price_positive;


-- ── Table rename করা ──
ALTER TABLE products
  RENAME TO inventory;   -- products → inventory

ALTER TABLE inventory
  RENAME TO products;    -- আবার ফিরিয়ে আনা


-- ── Real scenario: Production table update ──
-- নতুন feature: Product rating system যোগ করা

ALTER TABLE products
  ADD COLUMN avg_rating  DECIMAL(2, 1) DEFAULT 0.0,
  ADD COLUMN review_count INTEGER DEFAULT 0;

ALTER TABLE products
  ADD CONSTRAINT chk_rating_range
  CHECK (avg_rating >= 0.0 AND avg_rating <= 5.0);

-- Data দেখো
SELECT name, avg_rating, review_count FROM products LIMIT 5;
```

### ✅ কেন গুরুত্বপূর্ণ?
Production-এ data হারানো ছাড়াই নতুন feature-এর জন্য table বদলাতে হয়। `ALTER TABLE` ছাড়া এটা সম্ভব না।

---

## 14-2: ALTER Default Values & Column Constraints

### 🔵 বাংলা ব্যাখ্যা

**Default Value** = Column-এ কিছু না দিলে কী থাকবে সেটা আগে থেকে ঠিক করে রাখা।

```
Default ছাড়া:
INSERT INTO users (name, email) VALUES ('রহিম', 'r@e.com');
→ is_active = NULL  ← অনিশ্চিত!

Default সহ (DEFAULT true):
INSERT INTO users (name, email) VALUES ('রহিম', 'r@e.com');
→ is_active = true  ← নিশ্চিত!
```

### 💻 Real Project SQL

```sql
-- ── Default value সেট করা ──

-- role column-এ default 'user'
ALTER TABLE users
  ALTER COLUMN role SET DEFAULT 'user';

-- stock-এ default 0
ALTER TABLE products
  ALTER COLUMN stock SET DEFAULT 0;

-- is_active-এ default true
ALTER TABLE products
  ALTER COLUMN is_active SET DEFAULT true;

-- created_at-এ default NOW()
ALTER TABLE products
  ALTER COLUMN created_at SET DEFAULT NOW();


-- ── Default value সরিয়ে দেওয়া ──
ALTER TABLE users
  ALTER COLUMN role DROP DEFAULT;

-- আবার সেট করা
ALTER TABLE users
  ALTER COLUMN role SET DEFAULT 'user';


-- ── NOT NULL constraint ──

-- phone column-এ NOT NULL বসানো
-- (আগে data থাকলে সেগুলো আগে update করতে হবে!)
UPDATE users SET phone = '01700000000' WHERE phone IS NULL;
ALTER TABLE users
  ALTER COLUMN phone SET NOT NULL;

-- NOT NULL সরানো
ALTER TABLE users
  ALTER COLUMN phone DROP NOT NULL;


-- ── Multiple constraints একসাথে ──
ALTER TABLE products
  ALTER COLUMN price    SET NOT NULL,
  ALTER COLUMN name     SET NOT NULL,
  ALTER COLUMN category SET DEFAULT 'Uncategorized',
  ALTER COLUMN stock    SET DEFAULT 0;


-- ── Verify করো ──
-- Table structure দেখো
SELECT
  column_name,
  data_type,
  column_default,
  is_nullable
FROM information_schema.columns
WHERE table_name = 'products'
ORDER BY ordinal_position;


-- ── Real scenario: E-Commerce checkout ──
-- Order table-এ sensible defaults
ALTER TABLE orders
  ADD COLUMN IF NOT EXISTS status      VARCHAR(20) DEFAULT 'pending',
  ADD COLUMN IF NOT EXISTS paid_at     TIMESTAMPTZ,
  ADD COLUMN IF NOT EXISTS shipped_at  TIMESTAMPTZ,
  ADD COLUMN IF NOT EXISTS notes       TEXT;

ALTER TABLE orders
  ADD CONSTRAINT chk_order_status
  CHECK (status IN ('pending', 'confirmed', 'shipped', 'delivered', 'cancelled'));

-- Test: Default কাজ করছে কিনা
INSERT INTO users (name, email) VALUES ('Test User', 'test@email.com');
SELECT name, role, is_active FROM users WHERE email = 'test@email.com';
-- → name: Test User | role: user | is_active: true (সব default!)
```

### ✅ কেন গুরুত্বপূর্ণ?
Default value ছাড়া প্রতিটি INSERT-এ সব column manually দিতে হয়। Default দিলে শুধু দরকারি field দিলেই হয়, বাকিগুলো automatically set হয়।

---

## 14-3: SELECT Basics: Sorting & Aliases

### 🔵 বাংলা ব্যাখ্যা

**SELECT** = Database থেকে data বের করার মূল command।
**ORDER BY** = Result sort করো।
**AS (Alias)** = Column বা Table-এর নাম সাময়িকভাবে বদলাও।

```
SELECT *            → সব column
SELECT name, price  → শুধু এই দুটো column
ORDER BY price ASC  → সস্তা থেকে দামি (ascending)
ORDER BY price DESC → দামি থেকে সস্তা (descending)
AS "মূল্য"          → column-এর display name বদলাও
```

### 💻 Real Project SQL

```sql
-- ── Basic SELECT ──
-- সব products
SELECT * FROM products;

-- নির্দিষ্ট column
SELECT name, price, category FROM products;

-- ── ORDER BY — Sorting ──

-- দাম অনুযায়ী সস্তা থেকে দামি
SELECT name, price FROM products
ORDER BY price ASC;   -- ASC = ascending (default)

-- দামি থেকে সস্তা
SELECT name, price FROM products
ORDER BY price DESC;

-- Category অনুযায়ী alphabetical, তারপর দাম
SELECT name, category, price FROM products
ORDER BY category ASC, price DESC;

-- সর্বশেষ registered users
SELECT name, email, created_at FROM users
ORDER BY created_at DESC;

-- ── LIMIT — কতটা দেখাবে ──
-- Top 5 সবচেয়ে দামি product
SELECT name, price FROM products
ORDER BY price DESC
LIMIT 5;

-- Page 2 (প্রতি page-এ 3টি)
SELECT name, price FROM products
ORDER BY price DESC
LIMIT 3 OFFSET 3;   -- প্রথম 3টি বাদ দিয়ে পরের 3টি


-- ── AS — Aliases ──

-- Column alias
SELECT
  name          AS product_name,
  price         AS "মূল্য (৳)",
  stock         AS available_stock,
  category      AS "বিভাগ"
FROM products
ORDER BY price DESC;

-- Calculated column-এ alias
SELECT
  name,
  price,
  price * 0.05  AS "vat_amount",
  price * 1.05  AS "price_with_vat",
  stock * price AS "total_inventory_value"
FROM products
ORDER BY total_inventory_value DESC;

-- Table alias (JOIN-এ বেশি ব্যবহার)
SELECT
  p.name    AS product,
  p.price   AS price,
  p.stock   AS stock
FROM products AS p
ORDER BY p.price DESC;


-- ── Real scenario: Admin Dashboard ──
-- Products dashboard view
SELECT
  id,
  name                                          AS "Product Name",
  category                                      AS "Category",
  price                                         AS "Price (৳)",
  stock                                         AS "Stock",
  CASE WHEN stock = 0 THEN 'Out of Stock'
       WHEN stock < 10 THEN 'Low Stock'
       ELSE 'In Stock'
  END                                           AS "Availability",
  ROUND(price * 0.05, 2)                        AS "VAT",
  ROUND(price * 1.05, 2)                        AS "Price with VAT",
  TO_CHAR(created_at, 'DD Mon YYYY')            AS "Added On"
FROM products
ORDER BY category ASC, price DESC;
```

**Output দেখতে কেমন:**
```
 Product Name    | Category    | Price (৳)  | Stock | Availability
─────────────────┼─────────────┼────────────┼───────┼─────────────
 MacBook Pro     | Electronics |  250000.00 |     8 | Low Stock
 iPhone 15       | Electronics |  120000.00 |    30 | In Stock
 Samsung S24     | Electronics |   95000.00 |    45 | In Stock
 Polo Shirt      | Clothing    |    1500.00 |   200 | In Stock
```

### ✅ কেন গুরুত্বপূর্ণ?
`ORDER BY` ছাড়া result random order-এ আসে। `AS` দিয়ে frontend-এর জন্য readable column name দেওয়া যায়। `LIMIT/OFFSET` দিয়ে pagination implement হয়।

---

## 14-4: DISTINCT & WHERE Filtering

### 🔵 বাংলা ব্যাখ্যা

**DISTINCT** = Duplicate বাদ দিয়ে unique value দেখাও।
**WHERE** = Condition দিয়ে শুধু নির্দিষ্ট rows দেখাও।

```
DISTINCT analogy:
Products-এ category: Electronics, Clothing, Electronics, Sports, Clothing
DISTINCT → Electronics, Clothing, Sports (একটাই, duplicate নেই)

WHERE analogy:
হাজার product-এর মধ্যে শুধু Electronics দেখাও
→ WHERE category = 'Electronics'
```

### 💻 Real Project SQL

```sql
-- ── DISTINCT ──

-- সব unique categories (duplicate ছাড়া)
SELECT DISTINCT category FROM products;
-- → Electronics, Clothing, Footwear, Sports, Appliance

-- সব unique cities যেখানে users আছে
SELECT DISTINCT city FROM users WHERE city IS NOT NULL;

-- একাধিক column-এ DISTINCT
-- (city + role combination যেগুলো unique)
SELECT DISTINCT city, role FROM users ORDER BY city;

-- কতটি unique category আছে
SELECT COUNT(DISTINCT category) AS total_categories FROM products;


-- ── WHERE — Basic Filtering ──

-- শুধু Electronics products
SELECT name, price FROM products
WHERE category = 'Electronics'
ORDER BY price DESC;

-- Active users
SELECT name, email FROM users
WHERE is_active = true;

-- Dhaka-র users
SELECT name, email, city FROM users
WHERE city = 'Dhaka';

-- Price 10000-এর কম products
SELECT name, price FROM products
WHERE price < 10000
ORDER BY price ASC;

-- NULL values filter করা
SELECT name, age FROM users
WHERE age IS NULL;       -- age দেওয়া হয়নি

SELECT name, age FROM users
WHERE age IS NOT NULL;   -- age দেওয়া আছে

-- Stock 0 — Out of stock products
SELECT name, stock FROM products
WHERE stock = 0;

-- In stock products
SELECT name, price, stock FROM products
WHERE stock > 0
ORDER BY stock ASC;


-- ── WHERE + DISTINCT একসাথে ──

-- Active users-দের unique cities
SELECT DISTINCT city
FROM users
WHERE is_active = true
ORDER BY city;


-- ── Real scenario: E-Commerce filters ──

-- Frontend filter: "Electronics যা in-stock"
SELECT
  id, name, price, stock, brand
FROM products
WHERE category = 'Electronics'
  AND stock > 0
ORDER BY price ASC;

-- Admin: নিষ্ক্রিয় users খোঁজা
SELECT id, name, email, created_at
FROM users
WHERE is_active = false
ORDER BY created_at DESC;

-- Search by exact match
SELECT * FROM products
WHERE name = 'iPhone 15';
```

### ✅ কেন গুরুত্বপূর্ণ?
`WHERE` ছাড়া সবসময় পুরো table আসে — লক্ষ লক্ষ row! `WHERE` দিয়ে শুধু দরকারি data filter করলে query fast হয়। `DISTINCT` দিয়ে dropdown-এর জন্য unique list বানানো যায়।

---

## 14-5: Filtering with AND & OR

### 🔵 বাংলা ব্যাখ্যা

```
AND → দুটো condition-ই সত্য হতে হবে
OR  → যেকোনো একটি সত্য হলেই চলবে

Real-life:
AND: "Dhaka-র AND 25 বছরের কম" → দুটোই লাগবে
OR:  "Dhaka অথবা Chittagong"   → যেকোনো একটি হলেই চলবে
```

**Priority (Precedence):**
```
AND-র priority OR-এর চেয়ে বেশি!

WHERE a OR b AND c
আসলে: WHERE a OR (b AND c)   ← AND আগে evaluate হয়

ভুল বোঝাবুঝি এড়াতে সবসময় () ব্যবহার করো!
```

### 💻 Real Project SQL

```sql
-- ── AND — সব condition সত্য হতে হবে ──

-- Dhaka-র active users
SELECT name, city, is_active FROM users
WHERE city = 'Dhaka' AND is_active = true;

-- Electronics যার দাম 50000-এর নিচে এবং stock আছে
SELECT name, price, stock FROM products
WHERE category = 'Electronics'
  AND price < 50000
  AND stock > 0;

-- 25-35 বছরের Dhaka-র users
SELECT name, age, city FROM users
WHERE age >= 25
  AND age <= 35
  AND city = 'Dhaka';


-- ── OR — যেকোনো একটি সত্য হলেই চলবে ──

-- Dhaka অথবা Chittagong-এর users
SELECT name, city FROM users
WHERE city = 'Dhaka' OR city = 'Chittagong';

-- Apple অথবা Samsung products
SELECT name, brand, price FROM products
WHERE brand = 'Apple' OR brand = 'Samsung'
ORDER BY price DESC;

-- Electronics অথবা Clothing category
SELECT name, category, price FROM products
WHERE category = 'Electronics' OR category = 'Clothing'
ORDER BY category, price;


-- ── AND + OR একসাথে (Parentheses গুরুত্বপূর্ণ!) ──

-- ❌ ভুল (Parentheses ছাড়া):
-- (Apple AND দাম < 150000) OR Samsung
SELECT name, brand, price FROM products
WHERE brand = 'Apple' AND price < 150000
   OR brand = 'Samsung';  -- OR আলাদাভাবে evaluate হয়!

-- ✅ সঠিক (Parentheses দিয়ে স্পষ্ট):
SELECT name, brand, price FROM products
WHERE (brand = 'Apple' OR brand = 'Samsung')
  AND price < 150000;   -- দুটো brand-এর জন্য price condition

-- আরেকটি উদাহরণ:
-- "Dhaka-র 30+ বয়সী" অথবা "Chittagong-এর যেকোনো বয়স"
SELECT name, city, age FROM users
WHERE (city = 'Dhaka' AND age >= 30)
   OR (city = 'Chittagong');


-- ── Real scenario: Advanced product filter ──

-- Frontend-এর multi-filter:
-- "Electronics অথবা Appliance, দাম 5000-50000, stock আছে"
SELECT
  name,
  category,
  price,
  stock
FROM products
WHERE (category = 'Electronics' OR category = 'Appliance')
  AND price BETWEEN 5000 AND 50000
  AND stock > 0
ORDER BY price ASC;

-- Admin dashboard: "Dhaka বা Chittagong-এর active users যাদের age জানা আছে"
SELECT name, email, city, age
FROM users
WHERE (city = 'Dhaka' OR city = 'Chittagong')
  AND is_active = true
  AND age IS NOT NULL
ORDER BY city, age;
```

### ✅ কেন গুরুত্বপূর্ণ?
Complex filter logic-এ `AND`/`OR` ছাড়া এগানো যায় না। Parentheses না দিলে unexpected result আসে — এটা সবচেয়ে common bug।

---

## 14-6: Comparison, BETWEEN & IN

### 🔵 বাংলা ব্যাখ্যা

```
Comparison operators:
=   → সমান
!=  বা <>  → সমান নয়
>   → বড়
<   → ছোট
>=  → বড় বা সমান
<=  → ছোট বা সমান

BETWEEN → range-এর মধ্যে (inclusive — দুই প্রান্ত সহ)
IN      → একটি list-এর মধ্যে আছে কিনা
```

**BETWEEN কেন সুবিধাজনক?**
```sql
-- এই দুটো একই কাজ করে:
WHERE price >= 1000 AND price <= 5000
WHERE price BETWEEN 1000 AND 5000   ← বেশি readable
```

### 💻 Real Project SQL

```sql
-- ── Comparison Operators ──

-- দাম 10000-এর বেশি
SELECT name, price FROM products WHERE price > 10000;

-- দাম 10000-এর সমান বা কম
SELECT name, price FROM products WHERE price <= 10000;

-- Electronics নয়
SELECT name, category FROM products WHERE category != 'Electronics';
SELECT name, category FROM products WHERE category <> 'Electronics'; -- একই

-- Age 30-এর উপরে
SELECT name, age FROM users WHERE age > 30;

-- Stock 10-এর কম (কিন্তু 0 নয়) — Low stock alert
SELECT name, stock FROM products
WHERE stock > 0 AND stock < 10
ORDER BY stock ASC;


-- ── BETWEEN — Range Filter ──

-- দাম 5000 থেকে 50000 (inclusive)
SELECT name, price FROM products
WHERE price BETWEEN 5000 AND 50000
ORDER BY price;

-- 25-35 বছরের users
SELECT name, age FROM users
WHERE age BETWEEN 25 AND 35
ORDER BY age;

-- Date range — এই মাসে তৈরি হওয়া users
SELECT name, email, created_at FROM users
WHERE created_at BETWEEN '2024-01-01' AND '2024-12-31'
ORDER BY created_at;

-- NOT BETWEEN — range-এর বাইরে
SELECT name, price FROM products
WHERE price NOT BETWEEN 10000 AND 100000
ORDER BY price;


-- ── IN — List Match ──

-- নির্দিষ্ট কয়েকটি category
SELECT name, category, price FROM products
WHERE category IN ('Electronics', 'Appliance', 'Sports')
ORDER BY category, price;

-- নির্দিষ্ট কয়েকটি city
SELECT name, city FROM users
WHERE city IN ('Dhaka', 'Chittagong', 'Sylhet')
ORDER BY city;

-- নির্দিষ্ট ID-গুলো (bulk fetch)
SELECT id, name, price FROM products
WHERE id IN (1, 3, 5, 7, 9);

-- NOT IN — list-এর বাইরে
SELECT name, category FROM products
WHERE category NOT IN ('Electronics', 'Clothing')
ORDER BY category;

-- NULL সাবধান: NOT IN-এ NULL থাকলে result empty আসে!
-- ❌ এটা কাজ করবে না:
SELECT * FROM users WHERE city NOT IN ('Dhaka', NULL);
-- ✅ এটা ব্যবহার করো:
SELECT * FROM users
WHERE city NOT IN ('Dhaka') OR city IS NULL;


-- ── Real scenario: E-Commerce ──

-- Mid-range electronics (5000-50000)
SELECT
  name,
  brand,
  price,
  stock
FROM products
WHERE category = 'Electronics'
  AND price BETWEEN 5000 AND 50000
  AND stock > 0
ORDER BY price;

-- Multi-brand filter (Apple, Samsung, Sony)
SELECT name, brand, price FROM products
WHERE brand IN ('Apple', 'Samsung', 'Sony')
ORDER BY brand, price;

-- Order tracking — নির্দিষ্ট status-গুলো
-- SELECT * FROM orders
-- WHERE status IN ('pending', 'confirmed', 'shipped');
```

### ✅ কেন গুরুত্বপূর্ণ?
Price range filter, date range filter — সব জায়গায় `BETWEEN` লাগে। `IN` দিয়ে একটার বদলে অনেক `OR` লেখা থেকে বাঁচা যায়।

---

## 14-7: LIKE vs ILIKE

### 🔵 বাংলা ব্যাখ্যা

**LIKE** = Pattern দিয়ে text search করো (Case-Sensitive)।
**ILIKE** = Pattern দিয়ে text search করো (Case-Insensitive — i = insensitive)।

```
Wildcard characters:
%  → যেকোনো কিছু (0 বা তার বেশি character)
_  → ঠিক একটি character

উদাহরণ:
'A%'       → A দিয়ে শুরু: Apple, Amazon, Adidas
'%phone%'  → মাঝে phone: iPhone, Headphones, smartphone
'%e'       → e দিয়ে শেষ: Apple,rice
'S_n_'     → Sony, Sand (S + 1char + n + 1char)
'___'      → ঠিক ৩ character: DSC, H&M
```

**LIKE vs ILIKE:**
```
LIKE 'apple'  → 'apple' match ✅, 'Apple' না ❌, 'APPLE' না ❌
ILIKE 'apple' → 'apple' ✅, 'Apple' ✅, 'APPLE' ✅, 'aPpLe' ✅
```

### 💻 Real Project SQL

```sql
-- ── LIKE (Case-Sensitive) ──

-- 'S' দিয়ে শুরু products
SELECT name FROM products WHERE name LIKE 'S%';
-- → Samsung S24, Sony Headphones

-- 'er' দিয়ে শেষ
SELECT name FROM products WHERE name LIKE '%er';
-- → Blender

-- মাঝে 'oo' আছে
SELECT name FROM products WHERE name LIKE '%oo%';
-- → Running Shoes, Rice Cooker

-- ঠিক ৪ character-এর brand
SELECT DISTINCT brand FROM products WHERE brand LIKE '____';
-- → Sony, Nike, DSC (৩ বা ৪ char)


-- ── ILIKE (Case-Insensitive) — Search-এ বেশি ব্যবহার ──

-- 'phone' যেভাবেই লেখা হোক
SELECT name FROM products WHERE name ILIKE '%phone%';
-- → iPhone 15, Sony Headphones

-- 'apple' lowercase-এ search
SELECT name, brand FROM products WHERE brand ILIKE 'apple';
-- → iPhone 15, MacBook Pro (brand = 'Apple' হলেও match!)

-- User search — যেকোনো case-এ
SELECT name, email FROM users WHERE name ILIKE '%রহিম%';

-- Email domain search
SELECT name, email FROM users WHERE email ILIKE '%@gmail.com';


-- ── NOT LIKE / NOT ILIKE ──

-- 'i' দিয়ে শুরু নয় এমন products
SELECT name FROM products WHERE name NOT ILIKE 'i%';

-- Apple বা Samsung নয় (brand-এ এগুলো নেই)
SELECT name, brand FROM products
WHERE brand NOT ILIKE 'apple'
  AND brand NOT ILIKE 'samsung';


-- ── Wildcard _ (underscore) ──

-- ঠিক ৫ character-এর product name
SELECT name FROM products WHERE name LIKE '_____';

-- 'S' দিয়ে শুরু এবং ৩য় character 'n'
SELECT name FROM products WHERE name LIKE 'S_n%';
-- → Sony Headphones


-- ── Real scenario: Search functionality ──

-- Product search bar — user যা টাইপ করে
-- Input: "phone"
SELECT
  id,
  name,
  price,
  category
FROM products
WHERE name      ILIKE '%phone%'
   OR category  ILIKE '%phone%'
   OR brand     ILIKE '%phone%'
ORDER BY price;

-- User search by name বা email
-- Input: "rahim"
SELECT id, name, email, city
FROM users
WHERE name  ILIKE '%rahim%'
   OR email ILIKE '%rahim%';

-- Email provider check
SELECT name, email FROM users
WHERE email ILIKE '%.com'    -- .com domain
   OR email ILIKE '%.net';

-- Performance tip: LIKE 'prefix%' → index ব্যবহার করতে পারে
-- LIKE '%suffix' বা '%middle%' → index ব্যবহার করতে পারে না (full scan)
-- Full text search-এর জন্য PostgreSQL-এর tsvector ব্যবহার করো
```

### ✅ কেন গুরুত্বপূর্ণ?
Search bar implement করতে `ILIKE` অপরিহার্য। User "iphone" লিখলেও "iPhone" match করতে হবে — `LIKE` দিয়ে সেটা হবে না, `ILIKE` লাগবে।

---

## 14-8: NOT & Scalar Functions

### 🔵 বাংলা ব্যাখ্যা

**NOT** = Condition উল্টো করো।
```
WHERE is_active = true     → active users
WHERE NOT is_active = true → inactive users (same as is_active = false)

WHERE city IN ('Dhaka', 'CTG')     → এই দুই শহরে
WHERE city NOT IN ('Dhaka', 'CTG') → এই দুই শহরে নয়
```

**Scalar Functions** = প্রতিটি row-এ আলাদাভাবে একটি value-তে কাজ করে এবং একটি result দেয়।

```
Text functions:   UPPER, LOWER, LENGTH, TRIM, REPLACE, CONCAT
Number functions: ROUND, CEIL, FLOOR, ABS, MOD
Date functions:   NOW, AGE, DATE_PART, TO_CHAR, DATE_TRUNC
NULL functions:   COALESCE, NULLIF
```

### 💻 Real Project SQL

```sql
-- ── NOT ──

-- Inactive users
SELECT name, email FROM users WHERE NOT is_active;

-- Dhaka-তে নেই
SELECT name, city FROM users WHERE NOT city = 'Dhaka';
SELECT name, city FROM users WHERE city != 'Dhaka';    -- একই

-- এই category-গুলোতে নেই
SELECT name, category FROM products
WHERE category NOT IN ('Electronics', 'Clothing');

-- Stock আছে (0 নয়)
SELECT name, stock FROM products WHERE NOT stock = 0;

-- NULL নয়
SELECT name, age FROM users WHERE age IS NOT NULL;


-- ── Text (String) Scalar Functions ──

SELECT
  name,
  UPPER(name)              AS name_upper,       -- সব বড় হাতে
  LOWER(name)              AS name_lower,       -- সব ছোট হাতে
  LENGTH(name)             AS name_length,      -- কতটি character
  TRIM('  hello  ')        AS trimmed,          -- আগে-পরে space সরাও
  LTRIM('  hello')         AS left_trimmed,     -- বাঁ দিকের space
  RTRIM('hello  ')         AS right_trimmed,    -- ডান দিকের space
  REPLACE(name, ' ', '_') AS underscored,       -- space → underscore
  LEFT(name, 3)            AS first_3_chars,    -- প্রথম ৩ character
  RIGHT(name, 3)           AS last_3_chars,     -- শেষ ৩ character
  SUBSTRING(name, 1, 5)    AS substr_5          -- ১ থেকে ৫তম character
FROM products;

-- CONCAT — text জোড়া লাগানো
SELECT
  CONCAT(name, ' - ৳', price)              AS product_label,
  name || ' (' || category || ')'          AS formatted  -- || = concat operator
FROM products;


-- ── Number Scalar Functions ──

SELECT
  name,
  price,
  ROUND(price * 0.05, 2)    AS vat,           -- VAT 5%, ২ decimal
  CEIL(price / 1000.0)      AS price_in_k,    -- উপরে round
  FLOOR(price / 1000.0)     AS floor_k,       -- নিচে round
  ABS(-5000)                AS absolute,      -- absolute value (negative → positive)
  MOD(stock, 10)            AS remainder      -- ভাগশেষ
FROM products;


-- ── Date Scalar Functions ──

SELECT
  name,
  created_at,
  NOW()                                    AS current_time,
  AGE(NOW(), created_at)                   AS account_age,
  DATE_PART('year', created_at)            AS year_added,
  DATE_PART('month', created_at)           AS month_added,
  DATE_PART('day', NOW() - created_at)     AS days_since,
  TO_CHAR(created_at, 'DD Mon YYYY')       AS formatted_date,
  TO_CHAR(created_at, 'HH12:MI AM')        AS formatted_time,
  DATE_TRUNC('month', created_at)          AS month_start
FROM users;

-- User-এর বয়স calculate করা
SELECT
  name,
  age,
  CASE
    WHEN age < 18 THEN 'Minor'
    WHEN age BETWEEN 18 AND 35 THEN 'Young Adult'
    WHEN age BETWEEN 36 AND 60 THEN 'Adult'
    ELSE 'Senior'
  END AS age_group
FROM users WHERE age IS NOT NULL;


-- ── NULL handling functions ──

-- COALESCE: প্রথম non-NULL value দেয়
SELECT
  name,
  age,
  COALESCE(age, 0)                         AS age_or_zero,    -- NULL হলে 0
  COALESCE(city, 'Unknown')                AS city_safe,      -- NULL হলে 'Unknown'
  COALESCE(CAST(age AS TEXT), 'N/A')       AS age_display     -- NULL হলে 'N/A'
FROM users;

-- NULLIF: দুটো value সমান হলে NULL দেয়
SELECT
  name,
  stock,
  NULLIF(stock, 0) AS stock_or_null  -- 0 হলে NULL (division-এ কাজে লাগে)
FROM products;

-- Real use: 0 দিয়ে ভাগ এড়ানো
SELECT
  name,
  price / NULLIF(stock, 0) AS price_per_unit  -- stock=0 হলে NULL (error নয়)
FROM products;
```

### ✅ কেন গুরুত্বপূর্ণ?
Email সবসময় lowercase-এ store করতে `LOWER()` লাগে। Price display-এ `ROUND()` লাগে। NULL safe code-এ `COALESCE()` অপরিহার্য।

---

## 14-9: Aggregate Functions Explained

### 🔵 বাংলা ব্যাখ্যা

**Aggregate Functions** = অনেক rows-এর উপর কাজ করে একটি summary result দেয়।

```
Scalar Function:  প্রতিটি row → একটি result (row-by-row)
Aggregate:        সব rows মিলে → একটি result (summary)

উদাহরণ:
UPPER(name) → প্রতিটি নামকে uppercase করে (scalar)
COUNT(*)    → সব rows গণনা করে একটি number দেয় (aggregate)
```

**Main Aggregate Functions:**
```
COUNT(*)     → কতটি row আছে
COUNT(col)   → non-NULL values কতটি
SUM(col)     → সব value যোগ করো
AVG(col)     → গড় বের করো
MAX(col)     → সর্বোচ্চ value
MIN(col)     → সর্বনিম্ন value
```

**GROUP BY** = Category অনুযায়ী group করে aggregate করো।
**HAVING** = GROUP BY-র পরে filter করো (WHERE দিয়ে aggregate filter হয় না)।

### 💻 Real Project SQL

```sql
-- ── Basic Aggregates ──

-- মোট কতটি product আছে
SELECT COUNT(*) AS total_products FROM products;

-- মোট কতটি active product
SELECT COUNT(*) AS active_products
FROM products WHERE is_active = true;

-- Stock আছে এমন product-এর সংখ্যা (NULL বাদে count করে না)
SELECT COUNT(stock) FROM products;

-- দামের সর্বোচ্চ, সর্বনিম্ন, গড়
SELECT
  MAX(price)            AS highest_price,
  MIN(price)            AS lowest_price,
  ROUND(AVG(price), 2)  AS average_price,
  SUM(price)            AS total_price_all,
  SUM(stock * price)    AS total_inventory_value
FROM products;

-- Users-এর বয়সের statistics
SELECT
  COUNT(*)              AS total_users,
  COUNT(age)            AS users_with_age,      -- NULL বাদে
  MAX(age)              AS oldest,
  MIN(age)              AS youngest,
  ROUND(AVG(age), 1)    AS average_age
FROM users;


-- ── GROUP BY — Category অনুযায়ী ──

-- প্রতিটি category-তে কতটি product
SELECT
  category,
  COUNT(*)              AS product_count,
  ROUND(AVG(price), 2)  AS avg_price,
  MAX(price)            AS max_price,
  MIN(price)            AS min_price,
  SUM(stock)            AS total_stock
FROM products
GROUP BY category
ORDER BY product_count DESC;

-- City অনুযায়ী user count
SELECT
  city,
  COUNT(*) AS user_count
FROM users
WHERE city IS NOT NULL
GROUP BY city
ORDER BY user_count DESC;

-- Brand অনুযায়ী total inventory value
SELECT
  brand,
  COUNT(*)                          AS products,
  SUM(stock * price)                AS inventory_value,
  ROUND(AVG(price), 0)              AS avg_price
FROM products
WHERE stock > 0
GROUP BY brand
ORDER BY inventory_value DESC;


-- ── HAVING — Group filter ──

-- WHERE → group করার আগে filter
-- HAVING → group করার পরে filter

-- ৩-এর বেশি product আছে এমন category
SELECT
  category,
  COUNT(*) AS product_count
FROM products
GROUP BY category
HAVING COUNT(*) > 1        -- HAVING দিয়ে aggregate filter
ORDER BY product_count DESC;

-- Average price 10000-এর বেশি এমন category
SELECT
  category,
  ROUND(AVG(price), 2) AS avg_price,
  COUNT(*)              AS count
FROM products
GROUP BY category
HAVING AVG(price) > 10000
ORDER BY avg_price DESC;

-- ২+ users আছে এমন cities
SELECT
  city,
  COUNT(*) AS user_count
FROM users
WHERE city IS NOT NULL    -- WHERE: group করার আগে NULL বাদ
GROUP BY city
HAVING COUNT(*) >= 2      -- HAVING: group করার পরে filter
ORDER BY user_count DESC;


-- ── Real scenario: Admin Analytics Dashboard ──

-- Sales summary by category
SELECT
  category                                AS "Category",
  COUNT(*)                                AS "Products",
  SUM(stock)                              AS "Total Stock",
  ROUND(AVG(price), 0)                    AS "Avg Price (৳)",
  MAX(price)                              AS "Max Price (৳)",
  MIN(price)                              AS "Min Price (৳)",
  SUM(stock * price)                      AS "Inventory Value (৳)"
FROM products
WHERE is_active = true
GROUP BY category
ORDER BY "Inventory Value (৳)" DESC;

-- Low stock alert by brand (stock < 20 যাদের products আছে)
SELECT
  brand,
  COUNT(*) AS low_stock_products,
  SUM(stock) AS total_remaining
FROM products
WHERE stock < 20 AND stock > 0
GROUP BY brand
HAVING COUNT(*) >= 1
ORDER BY total_remaining ASC;

-- User registration trend by city
SELECT
  COALESCE(city, 'Unknown') AS city,
  COUNT(*)  AS total_users,
  COUNT(CASE WHEN is_active THEN 1 END) AS active_users,
  COUNT(CASE WHEN NOT is_active THEN 1 END) AS inactive_users
FROM users
GROUP BY city
ORDER BY total_users DESC;
```

**Output দেখতে কেমন:**
```
 Category    | Products | Avg Price | Inventory Value
─────────────┼──────────┼───────────┼────────────────
 Electronics |        4 |    120000 |      13,350,000
 Clothing    |        2 |      2500 |         875,000
 Appliance   |        2 |      4350 |         220,000
 Footwear    |        1 |      8000 |         640,000
 Sports      |        1 |      4500 |         112,500
```

### ✅ কেন গুরুত্বপূর্ণ?
Dashboard-এর statistics, reports, analytics — সব Aggregate Functions দিয়ে হয়। `GROUP BY` + `HAVING` ছাড়া category-wise breakdown সম্ভব না।

---

## 📊 সম্পূর্ণ Module-এর মূল কথা

```
ALTER TABLE (14-1)?
   ADD COLUMN, DROP COLUMN, RENAME COLUMN, ADD CONSTRAINT

ALTER Defaults & Constraints (14-2)?
   SET DEFAULT, DROP DEFAULT, SET NOT NULL, DROP NOT NULL
   CHECK constraint দিয়ে data validation

SELECT + ORDER BY + AS (14-3)?
   ORDER BY col ASC/DESC → sort করো
   LIMIT n OFFSET m      → pagination
   col AS alias          → display name বদলাও

DISTINCT + WHERE (14-4)?
   DISTINCT → duplicate সরাও
   WHERE    → rows filter করো
   IS NULL / IS NOT NULL → NULL handle করো

AND / OR (14-5)?
   AND → দুটোই সত্য হতে হবে
   OR  → একটি সত্য হলেই চলবে
   সবসময় () দিয়ে group করো!

BETWEEN / IN (14-6)?
   BETWEEN 100 AND 500 → range (inclusive)
   IN ('A', 'B', 'C')  → list match
   NOT IN-এ NULL সাবধান!

LIKE vs ILIKE (14-7)?
   %  → যেকোনো কিছু
   _  → ঠিক ১টি character
   LIKE  → case-sensitive
   ILIKE → case-insensitive (search-এ ব্যবহার করো)

NOT + Scalar Functions (14-8)?
   NOT IN, NOT LIKE, NOT BETWEEN, IS NOT NULL
   UPPER/LOWER, LENGTH, TRIM, REPLACE  → text
   ROUND, CEIL, FLOOR, ABS             → number
   NOW, AGE, DATE_PART, TO_CHAR        → date
   COALESCE(val, default)              → NULL safe

Aggregate Functions (14-9)?
   COUNT, SUM, AVG, MAX, MIN
   GROUP BY  → category অনুযায়ী group
   HAVING    → group-এর পরে filter (WHERE নয়!)

WHERE vs HAVING:
   WHERE  → raw rows filter (GROUP BY-র আগে)
   HAVING → grouped results filter (GROUP BY-র পরে)
```

---

> 💡 **রিভিশন টিপ:** SQL শেখার সেরা উপায় হলো নিজে লেখা। উপরের sample data দিয়ে প্রতিটি query run করো, result দেখো, তারপর নিজে নতুন query বানাও — তাহলে কখনো ভুলবে না।