# Hardware Analysis: Raspberry Pi Selection

## Decision: Raspberry Pi 5 (8GB RAM)

### Comparison Table

| Metric | Pi 4 (2GB) | Pi 4 (4GB) | Pi 5 (8GB) | Jetson Orin Nano |
|--------|-----------|-----------|-----------|------------------|
| **Cost** | $35 | $55 | $80 | $249 |
| **RAM** | 2GB | 4GB | 8GB | 8GB |
| **CPU** | ARM Cortex-A72 (4×1.5GHz) | Same | ARM Cortex-A76 (4×2.4GHz) | ARM Cortex-A78AE (6×2.0GHz) |
| **LLM Fit** | 3.5B (4-bit) | 7B (8-bit) | 13B (4-bit) | 13B (fp16) |
| **Inference Speed** | ~2 tok/s | ~3 tok/s | ~5 tok/s | ~10 tok/s |
| **Power (idle)** | 1.5W | 1.5W | 2.0W | 5-10W |
| **Availability** | ✅ | ✅ | ✅ | ✓ (limited) |

### Why Pi 5 (8GB)?

1. **Model Capability**: 7B → 13B models comfortably (4-bit quantization)
   - 7B 4-bit: ~2.8GB disk, ~1.8GB RAM during inference
   - 13B 4-bit: ~5.4GB disk, ~3.5GB RAM during inference
   - Headroom: 8GB total − 3.5GB model − 0.5GB OS − 0.5GB voice buffer = 3.5GB free for system tasks

2. **Acceptable Performance**: 5 tokens/sec
   - Voice interface doesn't need <1 sec latency (speech processing takes ~1-2 sec anyway)
   - Acceptable for planning/reminder tasks
   - Real-time home automation uses local rules, not the LLM

3. **Cost-Scalability Balance**: $80
   - 2-3× Pi 4 cost, but 2-3× the model capability
   - If needs grow: can add external SSD for larger models or data
   - Future upgrade path clear without code changes

4. **Power Efficiency**: ~2W at idle
   - Runs 24/7: ~18W/day continuous, ~$30/year electricity (typical)
   - Practical for home assistant deployment

### Alternatives Ruled Out

- **Pi 4 (2GB)**: Too constrained; only 3.5B models work, weak reasoning
- **Pi 4 (4GB)**: Bottleneck for 7B models; marginal cost savings ($25 → Pi 5 8GB)
- **Jetson Orin Nano**: 3× cost; overkill for personal assistant; higher power
- **x86 NUC**: $200+; defeats home automation / "lightweight" goal

### Storage Recommendation

- **OS**: microSD (64GB, fast U3)
- **Optional**: USB3 SSD (256GB) for model library and offline data archive

### Network

- **WiFi 5**: Built-in (adequate for voice streaming + home automation)
- **Ethernet**: Optional USB adapter for better stability

### Estimated BOM (Minimal Setup)

| Item | Cost |
|------|------|
| Raspberry Pi 5 (8GB) | $80 |
| Power supply (27W) | $15 |
| microSD 64GB (U3) | $12 |
| Case + cooling | $15 |
| **Total** | **~$122** |

Optional: USB SSD ($30), Ethernet adapter ($10), quality microphone ($20–50).
