<html>
<body>

<h2><strong>Purpose of <code inline="">trades</code> Table</strong></h2>
<ol>
<li>To store the <strong>final state</strong> of a trade after it has been executed or closed.</li>
<li>To provide a basis for <strong>performance analysis</strong> (e.g., PnL, slippage, execution speed).</li>
<li>To enable <strong>historical auditing</strong> and <strong>reporting</strong> on trade activity.</li>
<li>To serve as the source for syncing from DuckDB → ClickHouse.</li>
<li>To support <strong>fast analytical queries</strong> and <strong>aggregations</strong>.</li>
</ol>
<hr>
<h2> <strong>Schema Design Strategy</strong></h2>
<h3>1. <strong>Primary Key:</strong></h3>
<ul>
<li>Use <code inline="">UUID</code> for global uniqueness.</li>
<li>Trade IDs should match the UUIDs from <code inline="">trade_state</code> to maintain data integrity.</li>
</ul>
<h3>2. <strong>State Fields:</strong></h3>
<ul>
<li>Store the <strong>final state</strong> of the trade (not intermediate states).</li>
<li>State should reflect the completed state (<code inline="">executed</code>, <code inline="">closed</code>, <code inline="">failed</code>, etc.).</li>
</ul>
<h3>3. <strong>Execution Data:</strong></h3>
<ul>
<li>Capture actual execution details (price, slippage, latency).</li>
<li>Include performance data (PnL, commission, fees).</li>
</ul>
<h3>4. <strong>Performance Optimization:</strong></h3>
<ul>
<li>Index fields for fast queries and aggregation.</li>
<li>Use MergeTree in ClickHouse for faster partitioning and aggregation.</li>
<li>Optimize for high-volume, low-latency writes in ClickHouse.</li>
</ul>
<hr>
<h2><strong><code inline="">trades</code> Table Schema</strong></h2>
<h3><strong>DuckDB Schema</strong></h3>
<pre><code class="language-sql">CREATE TABLE IF NOT EXISTS trades (
    trade_id UUID PRIMARY KEY,               -- Unique ID for the trade
    account_id UUID NOT NULL,                -- Associated account ID
    broker_id UUID NOT NULL,                 -- Associated broker ID
    symbol STRING NOT NULL,                  -- Trading symbol (EURUSD)
    order_type STRING NOT NULL,              -- 'market', 'limit', 'stop'
    direction STRING NOT NULL,               -- 'buy', 'sell'
    lot_size FLOAT NOT NULL,                 -- Size of the trade
    execution_price FLOAT NOT NULL,          -- Actual price at execution
    state STRING NOT NULL,                   -- 'executed', 'closed', 'failed'
    pnl FLOAT NOT NULL,                      -- Profit/loss
    slippage FLOAT,                          -- Difference from expected price
    commission FLOAT,                        -- Commission charged
    fees FLOAT,                              -- Broker fees
    leverage FLOAT,                          -- Leverage at time of execution
    spread FLOAT,                            -- Spread at time of execution
    execution_latency_ms INT,                -- Time from order to execution (ms)
    created_at TIMESTAMP NOT NULL,           -- Timestamp when trade was created
    closed_at TIMESTAMP NOT NULL             -- Timestamp when trade was closed
);

-- Indexing for faster lookup
CREATE INDEX idx_trades_account_id ON trades(account_id);
CREATE INDEX idx_trades_symbol ON trades(symbol);
CREATE INDEX idx_trades_state ON trades(state);
</code></pre>
<hr>
<h3><strong>ClickHouse Schema</strong></h3>
<p>Since ClickHouse is used for high-performance analytical queries, we’ll use a <strong>MergeTree</strong> engine for fast partitioning and aggregation:</p>
<pre><code class="language-sql">CREATE TABLE IF NOT EXISTS trades (
    trade_id UUID,
    account_id UUID,
    broker_id UUID,
    symbol STRING,
    order_type STRING,
    direction STRING,
    lot_size FLOAT,
    execution_price FLOAT,
    state STRING,
    pnl FLOAT,
    slippage FLOAT,
    commission FLOAT,
    fees FLOAT,
    leverage FLOAT,
    spread FLOAT,
    execution_latency_ms INT,
    created_at TIMESTAMP,
    closed_at TIMESTAMP
)
ENGINE = MergeTree()
ORDER BY (account_id, symbol, created_at);
</code></pre>
<hr>
<h2 <strong>Field Breakdown</strong></h2>

Field | Type | Description | Notes
-- | -- | -- | --
trade_id | UUID | Unique identifier for the trade | Generated in Redis
account_id | UUID | Associated account ID | Foreign key to account table
broker_id | UUID | Associated broker ID | Foreign key to broker table
symbol | STRING | Trading symbol | Indexed
order_type | STRING | Type of order (market, limit, stop) | Enum
direction | STRING | Trade direction (buy, sell) | Enum
lot_size | FLOAT | Trade size | Decimal
execution_price | FLOAT | Actual price at execution | Decimal
state | STRING | Final state (executed, closed, failed) | Enum
pnl | FLOAT | Profit/loss in account currency | Nullable
slippage | FLOAT | Execution price deviation from expected price | Nullable
commission | FLOAT | Broker commission charged | Nullable
fees | FLOAT | Broker fees | Nullable
leverage | FLOAT | Leverage at the time of execution | Nullable
spread | FLOAT | Spread at the time of execution | Nullable
execution_latency_ms | INT | Execution latency (milliseconds) | Nullable
created_at | TIMESTAMP | Timestamp when trade was created | Epoch format
closed_at | TIMESTAMP | Timestamp when trade was closed | Epoch format


<hr>
<h2>🧪 <strong>Example Data</strong></h2>
<p><strong>DuckDB Record:</strong></p>
<pre><code class="language-sql">INSERT INTO trades VALUES (
    '123e4567-e89b-12d3-a456-426614174000',
    '550e8400-e29b-41d4-a716-446655440000',
    '776e4400-e29b-41d4-a716-446655440001',
    'EURUSD',
    'market',
    'buy',
    1.5,
    1.12345,
    'executed',
    45.5,
    0.0002,
    1.2,
    0.5,
    30,
    0.0001,
    120,
    '2025-03-22T10:15:30Z',
    '2025-03-22T10:16:05Z'
);
</code></pre>
<hr>
<h2><strong>Concurrency and Data Integrity Strategy</strong></h2>
<p><strong>Rust</strong> inserts directly into Redis (<code inline="">trade_state</code>) upon trade creation.<br>
After trade closes, <strong>Rust inserts into DuckDB</strong> (<code inline="">trades</code>) with a timestamp.<br>
<strong>Python syncs to ClickHouse</strong> (<code inline="">trades</code>) in batches (using INSERT).<br>
<strong>Direct write to ClickHouse</strong> – If Redis data is missing during sync, sync will skip it.</p>
<hr>
<h2><strong>State Transitions:</strong></h2>
<ul>
<li><code inline="">pending</code> → <code inline="">executed</code> → <code inline="">closed</code></li>
<li><code inline="">pending</code> → <code inline="">failed</code></li>
<li><code inline="">pending</code> → <code inline="">partially_filled</code> → <code inline="">closed</code></li>
<li><code inline="">pending</code> → <code inline="">rejected</code></li>
</ul>
<hr>
<h2><strong>Sync Strategy:</strong></h2>
<ol>
<li><strong>Redis → DuckDB</strong> – Immediate on trade close</li>
<li><strong>DuckDB → ClickHouse</strong> – Background sync in Python</li>
<li><strong>Trade_state deleted</strong> – Once final state is logged</li>
</ol>
<hr>
<h2> <strong>Trade Execution Flow</strong></h2>
<ol>
<li><strong>Trade created</strong> → Stored in <code inline="">trade_state</code> (Redis)</li>
<li><strong>Trade executed</strong> → Redis state updated</li>
<li><strong>Trade closed</strong> → Final state written to <code inline="">trades</code> table in DuckDB</li>
<li><strong>Python sync</strong> → Background sync to ClickHouse</li>
<li><strong>Trade state deleted</strong> → Redis clears the state</li>
</ol>
<hr>
<h2><strong>Advantages of This Setup:</strong></h2>
<p><code inline="">Redis</code> → Fast state updates<br>
<code inline="">DuckDB</code> → Fast local storage<br>
<code inline="">ClickHouse</code> → High-performance analytical queries<br>
<code inline="">UUID</code> → Global uniqueness<br>
<code inline="">MergeTree</code> → Partitioning for fast aggregation</p>
<hr>

</body>
</html>