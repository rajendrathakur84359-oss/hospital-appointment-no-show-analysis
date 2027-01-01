# Hospital Appointment No-Show — SQL Queries

Rajendra ne 30 Dec 2026 ko SQLiteOnline par ye queries khud Run karke results check kiye.
Data: Brazil public data, 110,527 appointments. `no_show = 'Yes'` matlab patient aaya hi nahi.

## 1. Total appointments — 110,527
```sql
SELECT COUNT(*) AS total_appointments
FROM hospital_appointments;
```

## 2. Total no-shows — 22,319
```sql
SELECT COUNT(*) AS total_no_shows
FROM hospital_appointments
WHERE no_show = 'Yes';
```

## 3. No-show rate — 20.19%
```sql
SELECT ROUND(100.0 * SUM(CASE WHEN no_show = 'Yes' THEN 1 ELSE 0 END) / COUNT(*), 2) AS no_show_rate
FROM hospital_appointments;
```

## 4. SMS reminder wise rate
SMS nahi mila (0): 16.7% | SMS mila (1): 27.57%
```sql
SELECT sms_received,
       COUNT(*) AS total_appointments,
       ROUND(100.0 * SUM(CASE WHEN no_show = 'Yes' THEN 1 ELSE 0 END) / COUNT(*), 2) AS no_show_rate
FROM hospital_appointments
GROUP BY sms_received;
```

## 5. Age group wise rate
0-17: 21.9% | 18-39: 23.27% | 40-59: 18.81% | 60+: 15.31%
```sql
SELECT CASE
         WHEN age < 18 THEN '0-17'
         WHEN age < 40 THEN '18-39'
         WHEN age < 60 THEN '40-59'
         ELSE '60+'
       END AS age_group,
       COUNT(*) AS total_appointments,
       ROUND(100.0 * SUM(CASE WHEN no_show = 'Yes' THEN 1 ELSE 0 END) / COUNT(*), 2) AS no_show_rate
FROM hospital_appointments
WHERE age >= 0
GROUP BY age_group
ORDER BY age_group;
```

## 6. Waiting days wise rate
Same day: 4.65% | 1-7 days: 24.16% | 8-30 days: 33% | 30+ days: 31.72%
```sql
SELECT CASE
         WHEN waiting_days = 0 THEN 'Same day'
         WHEN waiting_days <= 7 THEN '1-7 days'
         WHEN waiting_days <= 30 THEN '8-30 days'
         ELSE '30+ days'
       END AS waiting_group,
       COUNT(*) AS total_appointments,
       ROUND(100.0 * SUM(CASE WHEN no_show = 'Yes' THEN 1 ELSE 0 END) / COUNT(*), 2) AS no_show_rate
FROM hospital_appointments
GROUP BY waiting_group;
```

## 7. Day of week wise rate
Sabse zyada: Saturday 23.08%
```sql
SELECT CASE strftime('%w', appointment_day)
         WHEN '0' THEN 'Sunday'
         WHEN '1' THEN 'Monday'
         WHEN '2' THEN 'Tuesday'
         WHEN '3' THEN 'Wednesday'
         WHEN '4' THEN 'Thursday'
         WHEN '5' THEN 'Friday'
         ELSE 'Saturday'
       END AS day_name,
       COUNT(*) AS total_appointments,
       ROUND(100.0 * SUM(CASE WHEN no_show = 'Yes' THEN 1 ELSE 0 END) / COUNT(*), 2) AS no_show_rate
FROM hospital_appointments
GROUP BY day_name
ORDER BY no_show_rate DESC;
```

## Teen main insights
1. Har 100 appointment me se lagbhag 20 patient aate hi nahi (20.19%).
2. Jitna zyada intezaar, utna zyada no-show: same day 4.65%, 8-30 din 33%.
3. Jawan patient (18-39) sabse zyada miss karte hain (23.27%), buzurg (60+) sabse kam (15.31%).
