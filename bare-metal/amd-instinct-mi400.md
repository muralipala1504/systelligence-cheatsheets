# AMD Instinct MI400 - The AI GPU Nobody Talks About

The AMD Instinct MI400 family. Three GPUs. One rack architecture. Every number from AMD's own datasheet.

📺 Playlist: [Bare Metal Mastery Series](https://youtube.com/@SysTelligence)

---

## 1. The Family

| GPU | Memory | Bandwidth | FP4 | Notes |
|---|---|---|---|---|
| **MI455X** | 432 GB HBM4 | 23.3 TB/s | 40.3 PFLOPs | Launched 7/23/2026 |
| **MI450X** | 288 GB HBM4 | 23.3 TB/s | 40.2 PFLOPs | Same core compute, less memory |
| **MI430X** | 432 GB HBM4 | 23.3 TB/s | 9.2 PFLOPs | Native FP64, expected 2027 |

**Rule:** Same core compute and bandwidth across MI455X and MI450X. The difference is memory capacity.

---

## 2. MI455X Spec Sheet (from AMD product page)

| Spec | Value |
|---|---|
| Architecture | CDNA5 |
| Lithography | TSMC 2nm and 3nm FinFET |
| Work Group Processors | 256 |
| Peak Engine Clock | 2400 MHz |
| Peak OCP MXFP4 | 40.3 PFLOPs |
| Peak Matrix FP16 | 5 PFLOPs |
| Peak Matrix FP64 | 5 TFLOPs |
| Transistors | 320 Billion |
| Memory | 432 GB HBM4, 12 stacks |
| Peak Memory Bandwidth | 23.3 TB/s |
| L2 Cache | 192 MB |
| OS Support | Linux x86 64-Bit only |

---

## 3. The MI450X Trade-Off

- Same core compute, same 23.3 TB/s, same 3.6 TB/s scale-up as MI455X
- 288 GB HBM4 instead of 432 GB
- **Rule:** MI450X is for workloads where memory capacity is not the limiting factor. MI455X is for larger model footprints, longer contexts, or higher concurrency.

---

## 4. The Helios Rack

| Spec | Value |
|---|---|
| Compute trays | 18 |
| GPUs per tray | 4 |
| Total GPUs | 72 |
| Total HBM4 | 31 TB |
| Aggregate bandwidth | 1.67 PB/s |
| FP4 compute | 2.9 ExaFLOPS |
| CPU per tray | AMD EPYC Venice, 96 cores |
| NIC per tray | 2x AMD Pensando Vulcano 800 AI NIC |

**Rule:** Both MI455X and MI450X fit the same rack, tray, and software foundation.

---

## 5. The Scale-Up Fabric (UALoE)

- Ultra Accelerator Link over Ethernet
- 3.6 TB/s per GPU
- Standards-based Ethernet, no proprietary fabric
- Automatic failover on errors or disabled links
- Scale-out uses Ethernet aligned with the Ultra Ethernet Consortium

---

## 6. The Bandwidth Numbers

| Path | Value |
|---|---|
| GPU to CPU interconnect | 256 GB/s |
| Peak scale-up per GPU | 3.6 TB/s |
| Peak scale-out | 600 GB/s |
| Peak memory bandwidth per GPU | 23.3 TB/s |

**Warning:** The rack-level 1.67 PB/s is the sum of 72 GPUs. Do not confuse it with per-GPU bandwidth.

---

## 7. The 30 Percent Claim

- AMD measured the MI455X at about 21,333 tokens/sec on DeepSeek-R1
- Compared against Nvidia's published MLPerf result
- AMD's own lab, October 2026
- **Not an independent benchmark. Not an AMD MLPerf submission.**

**Rule:** AMD published claim. Verify independently before you quote it.

---

## 8. The Software Stack (ROCm)

- ROCm 7.x
- Supported frameworks: PyTorch, TensorFlow, JAX, ONNX Runtime, vLLM, SGLang
- HIP is the CUDA translation layer
- **Rule:** Most frameworks target CUDA first. ROCm supports them, but the default path is CUDA. The software gap is the real question, not the silicon.

---

## 9. The Buy Decision

| AMD Instinct makes sense if | Nvidia still wins if |
|---|---|
| You need memory capacity per GPU (432 GB vs 288 GB) | Your framework only targets CUDA |
| You want standards-based Ethernet instead of proprietary fabric | You need the mature ecosystem and support |
| You need open source ROCm in your stack | You cannot tolerate the ROCm learning curve |

**Rule:** No side taking. The answer depends on your workload and your team.

---

## 10. Reference Card

| Section | Entries |
|---|---|
| **The family** | MI455X 432 GB · MI450X 288 GB · MI430X 432 GB · all HBM4 |
| **The numbers** | 23.3 TB/s memory · 3.6 TB/s scale-up · 256 GB/s GPU to CPU · 600 GB/s scale-out |
| **The rack** | Helios · 18 trays · 4 GPUs per tray · 72 GPUs · 31 TB HBM4 · 1.67 PB/s aggregate |
| **The software** | ROCm 7.x · PyTorch · vLLM · HIP CUDA translation · open source |
| **The claim** | 30% faster than Vera Rubin · AMD lab Oct 2026 · against published MLPerf · not independent |

---

## Disclaimer

Every number came from AMD's own datasheet and product page. We did not run a benchmark. We did not buy a rack. Verify the 30 percent claim independently before you quote it.
