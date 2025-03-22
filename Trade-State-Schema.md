### **Final State of `trade_state` Schema:**
1. **Location** → Only in Redis (no DuckDB or ClickHouse).  
2. **Purpose** → Capture live, temporary state of a trade.  
3. **Schema** → Cleaned up and focused purely on Redis structure.  
4. **Lifecycle** → State is discarded after trade completion or failure.  
5. **Sync Behavior** → Final execution state is copied to `trades` table upon completion.  

---

### **Trade State Schema Summary:**
```shell
HSET trade_state:f47ac10b-58cc-4372-a567-0e02b2c3d479 \
  account_id "550e8400-e29b-41d4-a716-446655440000" \
  symbol "EURUSD" \
  order_type "market" \
  direction "buy" \
  lot_size 1.5 \
  execution_price 1.12345 \
  state "executed" \
  sl 1.12000 \
  tp 1.13000 \
  leverage 30 \
  spread 0.0001 \
  created_at 1711030800 \
  updated_at 1711031000
```

### **Data Flow:**
1. Trade created → `trade_state` written to Redis.  
2. State updates in real-time → Updated in Redis.  
3. Trade completes → `trade_state` deleted from Redis.  
4. Final state → Written to `trades` table (in DuckDB + ClickHouse).  

