# 🗺 Travel List

```dataview
table status, travel_date, duration, companions
from "Travel"
where contains(tags, "travel") and file.name != "Travel List"
sort travel_date asc
```
