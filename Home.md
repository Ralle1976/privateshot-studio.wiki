# PrivateShot Studio Wiki

Welcome to the technical documentation for **PrivateShot Studio (`v3.1.0`)** — an offline-first, RAM-only Windows PII redaction and screenshot annotation studio in native C++17 + ONNX Runtime (`CPUExecutionProvider`).

## Quick Navigation

- **Full Feature Tour & Screenshots:** [Overview & Full Features](Overview-and-Features)
- **Deutsch / German User Guide:** [Anleitung (Deutsch)](Anleitung-Deutsch)
- **For Contributors (Code Map):** [Architecture & Code Map](Architecture-and-Code-Map)
- **Contribution Rules & DCO:** [Contributing & DCO](Contributing)
- **Security Auditors & GDPR Admins:** [Security & GDPR Verification](Security-and-GDPR-Verification)
- **Optional External LLM & Knowledge Packs:** [Optional LFM-3 & Knowledge Hub](Optional-LFM3-and-Knowledge-Hub)
- **Release Gate & Checklist:** [Release Checklist](Release-Checklist) — GO/NO-GO checks before a public tag

## Quick Start

- **End Users (Windows 10/11 x64):** Download `PrivateShot-Studio-v3.1.0-Setup.exe` or `PrivateShot-Studio-v3.1.0-Portable-win64.zip` from [Releases](https://github.com/Ralle1976/privateshot-studio/releases/latest) and verify against `SHA256SUMS.txt`.
- **Build & Verify from Source (MSVC C++17 + Python 3.12+):**
  ```powershell
  python -m pip install -r requirements-dev.txt
  python scripts/fetch_models.py
  python build_native.py
  python benchmarks/build_bench.py
  python -m pytest tests/ -v
  ```

## What Makes PrivateShot Different

| Property | Implementation | How to Verify |
|---|---|---|
| **0 Network DLLs** | `PrivateShot.exe` links no `ws2_32.dll`, `wininet.dll`, `winhttp.dll`, or `mswsock.dll` | `PrivateShot.exe --inspect-resources` & CI Windows Firewall Outbound Block |
| **RAM-only Capture** | Raw BGRA buffers never touch `%TEMP%` or disk; `RtlSecureZeroMemory` + `0x00` byte verification after export/wipe | `PrivateShot.exe --self-test out.png` |
| **Burn -> Annotate -> Crop** | DSGVO redactions burn irreversibly into pixels before vector arrows, text, or flood-fills composite on top | `PrivateShot.exe --test-v3-annotations` (`70/70` checks) |
| **Shared Doubt Gate** | All four export paths (save, quick-save, clipboard, File Guard) enforce `ResolveExportDoubts` on yellow `▲ REVIEW` boxes | `PrivateShot.exe --test-export-policy` |
| **Zero-PII Learning** | Layer A (DPAPI HMAC hashes) stays machine-bound; Layer B (24D weights + `\d` shape rules) transfers safely | `PrivateShot.exe --test-knowledge-pack` |
| **No LLM Required** | Core offline stack (`Windows.Media.Ocr` + DistilBERT INT8 + Layout MLP + 24D System-1) runs standalone | `benchmarks/train_seed_knowledge.py` (`96.8 %` cold-start recall on its held-out synthetic split) |
