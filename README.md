# Erdős #1 — distinct subset sums / 相异子集和

*English first, 中文在后.*

**Authors:** DG-Industry & Muse-Zarcy

Exact values f(n) for sets with all subset sums distinct. **Status:
paused 2026-12-10; whole Lean project stopped 2026-12-17** (see 进展-02.md
in this update).

- f(10) = 309: witness side established (optimal set
  {148, 225, 265, 285, 296, 302, 305, 307, 308, 309}); full exclusion
  0/202 shards completed — the exact-value claim is **not** closed.
- Calibration chain closed and as expected: (9,160) no solution,
  (9,161) exactly 1 solution.
- f(11) judged infeasible on a single machine.
- Three in-flight shards (~129 CPU·h, no checkpoints) were stopped cleanly;
  rerunning them starts from scratch. Calibration chain and witness set are
  retained on local disk.

---

**作者：** DG-Industry 与 Muse-Zarcy

相异子集和精确值 f(n)。**状态：2026-12-10 已暂停；整个 Lean 项目
2026-12-17 全停**（见本次更新的进展-02.md）。

- f(10)=309：见证侧坐实（最优集 {148, 225, 265, 285, 296, 302, 305,
  307, 308, 309}）；全量排除 0/202 片——精确值结论**未闭合**。
- 校准链已收官且与预期吻合：(9,160) 无解、(9,161) 恰 1 解。
- f(11) 单机不可行。
- 三片在飞（约 129 CPU·h、无检查点）已干净停掉，复跑须从头算。
  校准链与见证集在本地磁盘保留。
