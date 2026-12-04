# Task 6 report

Student ID: 3265  
Variant: 1

## Part A — Who will leave?

- Used: `city`, `plan`, `contract`, `age`, `tenure_months`, `monthly_fee_tg`, `data_used_gb`, `support_calls_90d`, `late_payments_12m`, and `outages_90d`.
- Left out: `customer_id` is an identifier; `days_since_last_login` uses different reference dates and can reveal behavior after the churn window; `churned` is the target, not an input.
- Estimated precision@10%: **0.563**, the mean of five stratified held-out folds, scoring the top 10% in each fold (0.525, 0.625, 0.508, 0.533, 0.625).
- I trust this estimate because the folds are held out, the time-mismatched login field is excluded, and the other train/test feature distributions are broadly similar.
- Limit: held-out folds cannot rule out changes in churn patterns between the June training and September test snapshots.

## Part B — Customer types, and records to check

- I excluded the customer and account IDs; all 2,000 account numbers were unique and six digits (100,195–999,209), with no length or duplicate anomaly.
- I applied `log1p` to right-skewed usage columns, kept spend raw because it was left-skewed, and scaled all features so units would not dominate.
- I compared KMeans and GMM for 2–8 groups; KMeans with 4 groups had the best silhouette (**0.456**).
- Group 0: voice-focused (median voice 901 minutes; data 8.0 GB).
- Group 1: data-focused (median data 39.9 GB; voice 152 minutes).
- Group 2: lower spend and usage (median spend 2,956.5 tenge; data 4.0 GB).
- Group 3: frequent roamers (median 9 roaming days).
- I ranked global and within-group IsolationForest, LOF, and cluster-distance scores; rule checks catch invalid rows, while group-based scores catch unusual usage combinations. No rules fired.

## Part C — Support messages

- Estimated macro-F1: **0.8385**, the mean of five stratified held-out folds after removing the reference line (folds: 0.793, 0.834, 0.863, 0.859, 0.843); including it gave **0.9876**.
- The reference codes nearly identified topics in training, so I excluded them as system metadata and a leakage risk.
- Account: `number`, `address`, `app`, `profile` — account and profile problems.
- Billing: `payment`, `month`, `price`, `ordered` — charges and payments.
- Device: `router`, `modem`, `device`, `overheats` — equipment issues.
- Network: `network`, `outage`, `district`, `website` — service and connectivity problems.
