# Fetch Frontend

The fetch frontend supplies instructions to the pipeline while hiding memory latency.

Components:

• PC generation logic  
• branch predictor  
• fetch FIFO  
• alignment unit  
• IR FIFO

## Fetch path

PC → instruction memory → fetch FIFO → alignment → IR FIFO → issuer

## Fetch bandwidth

The frontend may fetch 64‑bit chunks allowing multiple instructions per cycle.

## Responsibilities

• provide continuous instruction supply  
• handle branch redirects  
• absorb instruction memory latency
