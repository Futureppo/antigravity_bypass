# Antigravity desktop 2.36.0 compatibility

Verified on 2026-11-29 against the official **Antigravity App 2.36.0** packages for Windows, Linux, and macOS, both x64 and ARM64. The previously verified 2.13.0 and 2.33.0 layouts remain supported by the same structural checks.

## Package identity

`resources/app.asar/package.json` still identifies `antigravity`, product `Antigravity`, description `Antigravity - Agentic Desktop Application`, and entry point `dist/main.js`. The version is `2.36.0`.

The launcher retains both previously recognized structures in `dist/languageServer.js` (`baseLsArgs` with `--enable_sidecars`, and the legacy `--standalone` / `--subclient_type` markers). The exact version string is not a gate; if the identity, launcher, and backend checks cannot be recognized, the tool fails before writing.

| File | Size | SHA-256 |
| --- | --- | --- |
| Windows x64 installer | 171,538,032 bytes | `8ccd8a7a7239b779703f9c3a549a14f74ea62bf7ecf70f4f0e783397c32b4587` |
| Windows ARM64 installer | 162,234,376 bytes | `238880de9699012e51c554263413018abc95199ee8bf5dfd874e50037aa1f940` |
| Linux x64 archive | 213,918,294 bytes | `6fe418f08e760c0b7f2975df9daef6eb6cbc47c65161251349e0ce255c608fb6` |
| Linux ARM64 archive | 206,829,464 bytes | `2c322f0a77dbd0591cdaaa28b1be4ca49e56b137bb3410f43e9c510e5600d83f` |
| macOS x64 DMG | 251,678,612 bytes | `b8de7fa2e3090f8507439a0da43c7f0e8fb69ee333434c07b91d296326db48b2` |
| macOS ARM64 DMG | 241,603,615 bytes | `e89b3500d38e045907ba6c8e0aae2560c68f4d0a64aed8d93b2d14b43181d344` |
| `app.asar` (all platforms) | 6,729,546 bytes | `d2bc25eab00f2ff6f14395e45f13347eef605af5a63f28db7edbfd2ab42a7571` |

## Layout

Windows keeps `resources/bin/language_server.exe`. Linux uses `resources/bin/language_server`, and macOS uses `Antigravity.app/Contents/Resources/bin/language_server`. `--dir` accepts the installation root, the `resources` directory, or the macOS `.app` bundle. The frontend is embedded in the backend and needs no patch.

## Backend checks

2.36.0 has **two** 800-tool checks but **three** references to `number of tools exceeds %d`. Both references in `ccpa.BuildRequest` belong to one error block for the same comparison; `genaisdk.buildGenerateContentRequest` has a second comparison with its own reference.

The matcher now collects every RIP-relative LEA that targets the format string, regardless of destination register, and validates the 26-byte format-string length argument. References are not required to map one-to-one to comparisons: each comparison is validated through any reachable reference, duplicates are collapsed, and exactly two distinct checks must remain. x86 skip-block error paths may end in `RET` followed by alignment NOPs, so the branch validation accepts a return in the trailing 16 bytes of the skipped block.

| Platform | Backend size | Comparison file offsets | Original/restored SHA-256 | Patched SHA-256 |
| --- | --- | --- | --- | --- |
| Windows x64 | 214,456,320 | `0x02565de3`, `0x0324eee8` | `a8895eeba5c358b02ef369ce239e334aa4627b2a4e95763497b5242e098ebdee` | `4c657f0fa20364ec4a8bf485181212a9b6c377829d368cfcc1276f01cc62f662` |
| Windows ARM64 | 203,054,592 | `0x021b4048`, `0x02cb6ab4` | `18067640f1de9c95291738c78773bec5984be7f5840239d6bf0e68b18f2e35cd` | `380ce9f311aaec7e55def1dcb494b51dd90766a6a23840090d3b12226fb1ebec` |
| Linux x64 | 236,638,920 | `0x07bc6f83`, `0x08836e88` | `d76a6d8b8d798799f4e4cf0a99bc6a39352f4e929b649271acb3e3efd76a902d` | `fc6e6236492a0cdae6d2514b284e3b0f05dd19d7c76648f44569f99bd201402f` |
| Linux ARM64 | 222,450,352 | `0x07728c08`, `0x081a2954` | `55a576b25af47332e8523031d7feb44e0dbefc219289dae6c593534802e73e49` | `d60f96fda1ef55d784a09537f10ed2dead8ea0b85e64a150ff1a42d725c4109e` |
| macOS x64 | 205,003,904 | `0x022e94a3`, `0x02f70108` | `ee1b2b145b240bf3f1afe9a72181697f578fc15985a355dfe200a4734cd1d1e9` | `bd9cfda096e45bdee6e2a5c34aec142bbae2bf186232683b86e3194e790cd146` |
| macOS ARM64 | 196,625,792 | `0x01f0a388`, `0x0299ca34` | `013cc1256879adca9be65e837c8ab167564e5160f760fbedd9816c874c3b2126` | `75c8f9d65664a2060c3802beebd67d40f39c3187b9d47d2b2955e9e35f18bb2e` |

On x64 the offsets point at the 32-bit comparison immediates; the patcher writes 8192 (`0x2000`), changing four bytes per binary. On ARM64 the offsets point at the `CMP` instructions; `CMP #imm12` cannot encode 8192 directly, so each instruction becomes `CMP Xn, #2, LSL #12` (numerically 8192), also four bytes per binary. Instruction opcodes, branches, sizes, and all other bytes are preserved.

## Verification

`--check --client desktop --dir ...` identified both 800 checks on Windows x64/ARM64, Linux x64/ARM64, and macOS x64/ARM64. `--patch` changed exactly four bytes in each backend; a repeated `--check` reported no remaining changes; `--restore` reproduced the original SHA-256 and removed `.backup` and `.backup.json`. The 2.13.0 Windows x64 package still passed check, patch, repeat, and restore. Automated tests cover the shared-error-block layout, generalized reference detection, format-string length validation, ARM64 instruction rewriting, repeated patching, and restore. `go test ./...` and `go vet ./...` pass.

Package-level verification only; signed-in Electron sessions and real model/tool calls were not exercised.
