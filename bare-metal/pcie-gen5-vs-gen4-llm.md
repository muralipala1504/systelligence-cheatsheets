# PCIe Gen5 vs Gen4 Bandwidth for LLMs

The bus between your GPU and your CPU is the bottleneck most builds never check. Real bandwidth numbers, where it matters, and how to measure your own link.

📺 Playlist: [Bare Metal Mastery Series](https://youtube.com/@SysTelligence)

---

## 1. The PCIe Generation Rule

**The link runs at the lowest generation of the three parts:**

- The CPU
- The slot
- The card

A Gen5 card in a Gen4 slot runs at Gen4. You paid for speed and got none.

---

## 2. Inside the Lane

- One lane = **two wire pairs**, one for each direction.
- One lane sends and receives **at the same time**.
- x16 means **16 lanes** in parallel.
- Lane counts are x1, x4, x8, x16.
- The CPU and chipset share a **fixed lane budget** across all devices.

**Rule:** More lanes means more bandwidth, and lanes are shared out, not unlimited.

---

## 3. Bandwidth Numbers (Theoretical, Per Direction)

| | PCIe 4.0 | PCIe 5.0 |
|---|---|---|
| Transfer rate per lane | 16 GT/s | 32 GT/s |
| Usable per lane, per direction | ~1.97 GB/s | ~3.94 GB/s |
| Usable x16, per direction | ~31.5 GB/s | ~63 GB/s |
| Usable x16, both directions | ~63 GB/s | ~126 GB/s |

**Formula:** `GT/s × 128/130 ÷ 8 = GB/s per lane`

**Rule:** Gigatransfers count raw signaling. Gigabytes count usable data. Not the same number.

---

## 4. The Encoding Overhead

- Modern generations use **128b/130b** encoding.
- 128 of every 130 bits are data — **98.46% efficient**.
- Gen 1 and Gen 2 used **8b/10b** — only 80% efficient.
- Packet headers and flow control add more overhead on top.
- **Real transfers are always lower than the spec.**

---

## 5. What the GPU Actually Needs

| Component | Bandwidth |
|---|---|
| RTX 4090 memory | ~1,008 GB/s |
| H100 SXM memory | ~3.35 TB/s |
| PCIe 5.0 x16 | ~63 GB/s |
| PCIe 4.0 x16 | ~31.5 GB/s |

**Rule:** GPU memory is roughly **16x faster than a Gen5 x16 link**, and **32x faster than Gen4**. That is why weights stay resident on the card.

---

## 6. The Model Load Path

Flow: **NVMe drive → Host memory → PCIe bus → GPU memory**

For a 40 GB model (theoretical best case):

| Stage | Time |
|---|---|
| Gen4 x16 link | ~1.3 s |
| Gen5 x16 link | ~0.6 s |
| Gen4 NVMe (7 GB/s) | ~5.7 s |
| Gen5 NVMe (12 GB/s) | ~3.3 s |

**Rule:** The slowest stage sets the total time. The drive is slower than the link in every case.

**Lab reality:** WSL2 measured ~8.9 s to load a 2.2 GB model, far above any bus limit — disk and filesystem dominated.

---

## 7. Inference, Not Loading

| Phase | Bus State |
|---|---|
| Load | Thick arrow — weights move once |
| Inference | Thin trickle — prompts in, tokens out |

**Rule:** Gen5 helps load time more than token time, **as long as the model fits in GPU memory.**

**Warning:** When the model does not fit, layers run on the CPU and the bus matters again. Our Part 22 lab ran `phi3:latest` at 28%/72% CPU/GPU at context 4096.

---

## 8. Multi-GPU Communication

| Path | Description |
|---|---|
| PCIe (blue) | GPU → CPU/switch → GPU. The long way. |
| Direct GPU link / NVLink (green) | GPU ↔ GPU directly. |

**Traffic patterns:**

- **Tensor parallelism** — exchanges data at every layer. Needs the fastest path.
- **Pipeline parallelism** — passes activations between stages. Lighter load.
- **Data parallelism** — syncs gradients each step.

**Check your topology:**

```bash
nvidia-smi topo -m

Legend:

Code	Meaning
NV#	Bonded NVLinks
PIX	At most one PCIe bridge
PXB	Several PCIe bridges
PHB	Through the PCIe host bridge
NODE	Within a NUMA node
SYS	Across NUMA nodes

9. The Lane Starvation Trap
State	Result
One GPU, no M.2	x16 (full width)
NVMe in shared M.2 slot, or second card	x8 (half width)
Warning: A GPU can silently run at half width. Nothing crashes, it just runs slower.

Rule: Read your motherboard manual's lane-sharing table, and check bifurcation settings in the BIOS. Which slots share lanes depends on the CPU and board.

Commands (syntax only — confirm your device):

lspci -tv
sudo lspci -vv -s BUS | rg 'LnkCap|LnkSta'

10. Measuring the Real Link
Query the driver for generation and width:

nvidia-smi --query-gpu=name,pcie.link.gen.current,pcie.link.gen.max,pcie.link.width.current,pcie.link.width.max --format=csv

Our real lab output (RTX 3050 Laptop GPU, WSL2):

name, pcie.link.gen.current, pcie.link.gen.max, pcie.link.width.current, pcie.link.width.max
NVIDIA GeForce RTX 3050 Laptop GPU, 4, 4, 8, 16

Reading it:

Gen current 4, max 4 → no generation loss.

Width current 8, max 16 → real half-width link (laptop board wired for x8).

An idle card can downshift the generation to save power. Generate load, then check again.

A width below maximum is a real downgrade. Look for lane sharing, a riser, or a BIOS setting.

More checks:

sudo lspci -vv -s BUS | rg 'LnkCap|LnkSta'
cat /sys/bus/pci/devices/BUS/current_link_speed

11. When Gen5 Is Worth It
Scenario	Verdict
Model loading	Worth it only if storage is also fast and you load often
Multi-GPU training/serving over PCIe	Worth it — GPU-to-GPU traffic uses the bus (unless a direct GPU link carries it)
Single GPU inference, model resident	Usually not worth it
Check first: That the GPU, the CPU, and the slot all support Gen5. The link runs at the lowest of the three.

Rule: Pay for Gen5 where the bus is the bottleneck. Measure first.

12. Reference Card
Section	Entries
Gen 4	16 GT/s per lane · ~1.97 GB/s per lane one way · ~31.5 GB/s for x16 one way · ~63 GB/s both ways
Gen 5	32 GT/s per lane · ~3.94 GB/s per lane one way · ~63 GB/s for x16 one way · ~126 GB/s both ways
Lane rules	Speed is the lowest of CPU, slot, card · Width is the lowest of slot, card · Lanes are a shared budget · Each lane carries both directions at once
Starvation	Shared M.2 can steal GPU lanes · Second card can drop x16 to x8 · Check the board lane-sharing table · Check BIOS bifurcation
Verify	nvidia-smi --query-gpu=...pcie.link... · sudo lspci -vv -s BUS | rg 'LnkCap|LnkSta' · cat /sys/bus/pci/devices/BUS/current_link_speed · nvidia-smi topo -m
Numbers are theoretical, per direction. Check under load.

Verification
PCIe bandwidth figures are theoretical maximums from the PCI-SIG specification, per direction, before protocol overhead. GPU memory figures from vendor datasheets. The link measurement is real output from an RTX 3050 Laptop GPU on WSL2. Always measure under load on your own hardware.

