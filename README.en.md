# xuanhengce

[中文](README.md) | English

Xuanhengce (玄衡册) · full-chain audit and provenance ledger

## Name mapping (the name is the seed)

「玄衡」(Xuanheng) = a dark-colored balance scale, for weighing and adjudicating; 「册」(Ce) = a ledger that keeps traces. Together: every operation across the full chain can be weighed on a scale and traced in a ledger, and the after-the-fact ledger cannot be tampered with.

- **Heng (衡)** (`xuanhengce/heng.py`): event weighing — every entry passes the scale first, with grading (normal/important/critical), weighting, and HMAC-SHA256 signing;
- **Ce (册)** (`xuanhengce/ce.py`): hash-chained ledger — pages linked one to the next, append-only with no modification or deletion; tampering with one page exposes the entire chain after it;
- **Su (溯)** (`xuanhengce/su.py`): replay tracing — evidence retrieval through three filters (subject, time window, grade), usable singly or in combination.

## Architecture

```
事件 ──► 衡 Heng ──► 册 Ce ──► 溯 Su
        分级/加权/签名   链式哈希页    按主体/时间窗/衡级回放
                          │
                          └─ verify() 篡改现形
```

(Event → Heng (grading/weighting/signing) → Ce (hash-chained pages) → Su (replay by subject / time window / grade); `verify()` exposes tampering.)

- `XuanhengceLedger`: full-chain facade — `record()` logs an event (Heng → Ce), `replay()` replays (Su), `verify()` verifies the ledger.
- `Xuanhengce`: operator v1 (skeleton version), behavior unchanged — following the "append-only, never overwrite" principle.

## Install

Zero third-party dependencies: Python 3.10+ standard library only.

```bash
git clone https://github.com/tanbopiao/xuanhengce.git
cd xuanhengce
```

## Usage

```python
from xuanhengce import XuanhengceLedger

ledger = XuanhengceLedger(key=b"your-secret-key")

# Record: pass the scale (grading/weighting/signing) → enter the ledger (chained traces)
ledger.record({"act": "登录"}, subject="甲")
ledger.record({"act": "删除账户"}, subject="丙", weight=9)   # weight 7+ counts as "critical"

# Verify: tampering is exposed
print(ledger.verify())            # (True, None) = full chain intact

# Replay: by subject / time window / grade
ledger.replay(subject="甲")
ledger.replay(grade="重")
ledger.replay(start=1700000000.0, end=1700003600.0)
```

Note: sample values in the code above keep their original Chinese form (`"登录"` = "login", `"删除账户"` = "delete account", subjects `"甲"`/`"丙"` = placeholder names A/C, grade `"重"` = critical).

Run the demo:

```bash
python3 examples/demo.py
```

## Self-test

```bash
python3 -m unittest discover -v
```

Coverage: Heng (grading/weighting/signing), Ce (chain linkage / tamper exposure / page-deletion exposure), Su (three filters singly and combined), the full-chain facade, and operator v1 compatibility.

## Boundaries

- Pure standard-library implementation, no third-party dependencies;
- The default signing key of `Heng` is for demo and self-test only; production use must pass in your own key, and credentials are never persisted;
- This version is an in-memory ledger; on-disk persistence is left for a later version;
- No service shell; no pre-embedded server.json / mcp-name markers.

## License

MIT

<!-- PORTAL:START (auto portal links, do not remove) -->

---

<p align="center">
  🌐 <a href="https://www.huodouai.com">火斗云智 AIOS · 官网</a> ｜
  🧩 <a href="https://www.modelscope.cn/profile/zongyuanroot">魔搭 · ModelScope</a> ｜
  🧭 <a href="https://github.com/tanbopiao#从这里开始--start-here">更多作品 · 门面导航</a>
</p>

<p align="center"><sub>Portal links auto-appended · 只增不覆盖 · Powered by YUANSHU</sub></p>
<!-- PORTAL:END -->
