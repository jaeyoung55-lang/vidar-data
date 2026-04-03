# vidar_mutations.csv Extraction Methodology

## Source
Raw Polymarket market websocket (`wss://ws-subscriptions-clob.polymarket.com/ws/market`)
captured via `capture_market.py`, stored as `ws_raw.jsonl` per round.

## Units
- **price**: Polymarket CLOB price (0.001 to 0.999), represents probability / cost per share in USDC
- **old_size, new_size, delta**: **shares** (Polymarket token units, NOT USDC notional)
  - These come directly from the websocket `price_change` event's `size` field
  - `size` in `price_change` = the **new total resting quantity** at that price level after the event
  - USDC notional = price × size

## Delta Computation
```python
book_state = {}  # (asset_id, price_str) -> float size

for each price_change event:
    key = (asset_id, price)
    old_size = book_state.get(key, 0)   # previous known size at this level
    new_size = float(event["size"])      # new size reported by websocket
    delta = new_size - old_size          # computed difference
    book_state[key] = new_size           # update state

    # delta > 0 → shares added (new order or replenishment) → "ADD"
    # delta < 0 → shares removed (fill or cancel) → "REMOVE"
```

## Filter
**Absolute share band**: `50.0 <= abs(delta) <= 65.0`

```python
VIDAR_SIZE_MIN = 50.0
VIDAR_SIZE_MAX = 65.0
```

This was chosen because vidar's confirmed fills (from Data API) show a consistent
~58 share order size (median 57.88, 77% between 56-59.5 shares).

**No percentage bands, no price-linked conversion.**

## Complementary Rows
**Yes, both sides are kept intentionally.** A single vidar action at mid=0.50 produces:
- `Up, ADD, +58.0, price=0.40`
- `Down, ADD, +58.0, price=0.60`

These appear at the same timestamp because Polymarket's complementary outcome
structure means posting Up@0.40 simultaneously creates Down@0.60.

## Known Limitations

1. **book_state initialization**: State starts at 0, not from a full book snapshot.
   The first `price_change` for any level will have `old_size=0` and `delta=new_size`,
   which may not reflect reality. After the first `book` event (full snapshot),
   subsequent deltas are accurate.

2. **Other traders with similar sizes**: The 50-65 share band is not exclusive to vidar.
   From unfiltered analysis, ~6% of all mutations fall in this band. However, the
   perfect complementary pairing (Up+Dn=1.0, unpaired=0) strongly suggests a single
   actor managing both sides, which matches vidar's known behavior.

3. **Partial fills**: If vidar posts 58 shares and 20 are filled, the price_change
   shows delta=-20 (below the 50-share filter threshold). These partial fills are
   EXCLUDED from vidar_mutations.csv. The unfiltered files capture everything.

4. **Stacked orders**: Multiple vidar orders at the same price level appear as a single
   aggregated size in the book. A delta of +116 (2×58) would be EXCLUDED by the filter.

## Unfiltered Files
`unfiltered_around_fills_*.csv` contain ALL price_change events (no size filter)
within ±5 seconds of each confirmed vidar fill. These show:
- 52-57% of mutations are in the 5-10 share range (other traders)
- 4-6% are in the 50-65 share range (likely vidar)
- Remaining are various other sizes
