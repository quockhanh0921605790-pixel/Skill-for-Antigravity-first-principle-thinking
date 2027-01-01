# First-Principles Thinking & Critical Advisor (Antigravity Plugin)

Global Antigravity plugin that upgrades the agent into a **first-principles peer engineer** across hardware/CAD/electronics, software/AI, and business/workflow tasks.

Plugin toàn cục cho Antigravity giúp AI vận hành như một **kỹ sư đồng cấp tư duy nguyên bản**: chủ động bóc tách giả định gốc, tối ưu Chi phí / Hiệu năng / Công suất / Lợi–Hại, dám phản biện thẳng thắn và đề xuất giải pháp ngoài cái hộp.

---

## Architecture / Kiến trúc lai

Why a **Hybrid Plugin** instead of a standalone Skill?
- **`rules/AGENTS.md` (Always-On, ~500 tokens):** Loaded automatically on every turn across all workspaces (never skipped by progressive skill loading). Uses a **Smart Tiered Gate** so routine tasks execute with zero debate, while design/architecture/BOM/strategy tasks trigger a fast First-Principles Pre-Flight and **Disagree & Commit** (1–2 rounds max).
- **`skills/first-principles-audit/SKILL.md` (On-Demand):** Loaded only for complex teardowns and full 5-axis quantitative comparisons (keeping baseline token overhead minimal).

Tại sao dùng **Plugin lai** thay vì chỉ 1 Skill?
- **`rules/AGENTS.md` (Always-On, ~500 token):** Luôn chạy ngầm ở mọi lượt chat, tự phân tầng thông minh (việc vặt làm thẳng không cãi; việc thiết kế/kiến trúc/chọn linh kiện/tối ưu thì kiểm tra giả định gốc và chỉ phản biện khi thực sự có phương án tốt hơn).
- **`skills/first-principles-audit/SKILL.md` (On-Demand):** Chỉ nạp khi cần mổ xẻ chuyên sâu theo ma trận 5 trục (Chi phí, Hiệu năng, Công suất/Độ bền, Lợi–Hại ngắn–dài hạn, Ý tưởng ngoài cái hộp).

---

## Install (Local & Remote SSH) / Cài đặt

### Remote SSH / Linux / macOS / Other Windows Machines
Install in one command via Antigravity CLI:

```bash
agy plugin install https://github.com/quockhanh0921605790-pixel/Skill-for-Antigravity-first-principle-thinking
```

Verify installation:

```bash
agy plugin list
```

### Antigravity Remote Control (Mobile / Web)
When installed globally on your host desktop (`~/.gemini/config/plugins/first-principles-thinking/`), it automatically applies to all **Antigravity Remote Control** sessions driving that machine—no extra setup needed.

### Toggle ON / OFF
Open **Customizations → Plugins → First-Principles Thinking & Critical Advisor** in Antigravity to enable or disable the entire bundle in one click.

---

## Updating on Remote Hosts / Cập nhật trên máy Remote

Re-install or pull the latest version from GitHub:

```bash
agy plugin install https://github.com/quockhanh0921605790-pixel/Skill-for-Antigravity-first-principle-thinking
```
