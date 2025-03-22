<html>
<body>

<h2><strong>Design Goals for <code inline="">trade_state</code> Table</strong></h2>
<ol>
<li><strong>Real-time updates</strong> – Fast read and write performance.</li>
<li><strong>Ephemeral state</strong> – Data should be transient; Redis will discard state after trade closure.</li>
<li><strong>Efficient indexing</strong> – Use Redis HSET for direct key-based lookup.</li>
<li><strong>UUID for uniqueness</strong> – Ensure unique trade identifiers.</li>
<li><strong>Minimal storage overhead</strong> – Keep state data lightweight for fast in-memory access.</li>
<li><strong>Consistent data model</strong> – State updates should follow the same format across Redis and DuckDB.</li>
</ol>
<hr>
<h2>🚀 <strong>Schema Definition</strong></h2>

Field Name | Data Type | Description | Notes
-- | -- | -- | --
trade_id | UUID | Unique identifier for the trade | Primary key
account_id | UUID | Associated account ID | Foreign key to account_state
symbol | STRING | Trading symbol (e.g., EURUSD) | Stored as a string
order_type | STRING | Type of order (market, limit, stop) | Enum
direction | STRING | Trade direction (buy, sell) | Enum
lot_size | FLOAT | Lot size for the trade | Decimal points allowed
execution_price | FLOAT | Actual price at execution | Stored as float
state | STRING | Trade state (pending, executed, partially_filled, closed) | Enum
sl | FLOAT | Stop-loss price | Nullable
tp | FLOAT | Take-profit price | Nullable
leverage | FLOAT | Leverage for the trade | Nullable
spread | FLOAT | Spread at the time of execution | Nullable
created_at | TIMESTAMP | Timestamp when trade was created | Stored as epoch
updated_at | TIMESTAMP | Timestamp when trade was last updated | Stored as epoch


<hr>
<h2><strong>Redis Structure</strong></h2>
<p>Since Redis is schema-less, the data will be stored using <strong>HSET</strong> (Hash Set) in the following format:</p>
<h3><strong>Redis Key Naming Strategy</strong></h3>
<ul>
<li>Redis key = <code inline="">trade_state:&lt;trade_id&gt;</code></li>
<li>Data is stored as a hash (key-value pairs)</li>
</ul>
<h3><strong>Example Redis Data</strong></h3>
<pre><code class="language-shell">HSET trade_state:f47ac10b-58cc-4372-a567-0e02b2c3d479 \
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
</code></pre>
<h3><strong>Example Redis Read/Write Commands</strong></h3>
<pre><code class="language-shell"># Write data to Redis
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

# Read data from Redis
HGETALL trade_state:f47ac10b-58cc-4372-a567-0e02b2c3d479

# Delete data from Redis after trade closure
DEL trade_state:f47ac10b-58cc-4372-a567-0e02b2c3d479
</code></pre>
<hr>
<h2>🔥 <strong>DuckDB Backup Table Schema</strong></h2>
<p>Since Redis is in-memory and data is transient, we need to mirror the <code inline="">trade_state</code> in <strong>DuckDB</strong> for logging and long-term reference in the <code inline="">trades</code> table.</p>


<hr>
<h2>💡 <strong>Concurrency and Data Integrity Strategy</strong></h2>
<ol>
<li><strong>Rust</strong> will write to Redis directly using <code inline="">HSET</code> for real-time state.</li>
<li>After successful execution:
<ul>
<li><strong>Rust</strong> will copy the state to DuckDB using <code inline="">INSERT</code>.</li>
<li><strong>Python</strong> will periodically sync DuckDB state to ClickHouse using batch inserts.</li>
</ul>
</li>
<li><strong>Redis TTL</strong> – Once a trade is complete and synced, Redis will delete the state using <code inline="">DEL</code>.</li>
</ol>
<hr>
<h2>🔥 <strong>Sync and Cleanup Strategy</strong></h2>
<p>✅ Redis → DuckDB (immediate)<br>
✅ DuckDB → ClickHouse (background sync)<br>
✅ Redis deletion after successful execution</p>
<hr>
<h2>🚨 <strong>Trade State Transitions</strong></h2>
<ul>
<li><code inline="">pending</code> → <code inline="">executed</code> → <code inline="">closed</code></li>
<li><code inline="">pending</code> → <code inline="">partially_filled</code> → <code inline="">executed</code> → <code inline="">closed</code></li>
<li><code inline="">pending</code> → <code inline="">rejected</code> (invalid trade)</li>
</ul>
</body>
</html>