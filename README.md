# End-to-End Wiring Verification

Verify a chain is wired end to end before calling it done: trace each function to a live caller, run real data through the whole chain, and judge by output.

## 中文说明

宣布完成前验证整条链真的接通：每个函数追到真实调用方、真实数据跑通全链、以产出判完成。

## Usage / 用法示例

Install this skill in your agent's skills directory, then invoke it by name
(`end-to-end-wiring-verification`) or describe a matching task. Example prompt:

> The pipeline tests pass but nothing reaches users. Trace each new function to a production caller and run one real end-to-end pass, recording rows in and out per stage.

The full method is in [SKILL.md](SKILL.md).

## License

MIT — see [LICENSE](LICENSE).

---

Part of the open skill library maintained at [yunkuaichuang.com](https://yunkuaichuang.com?utm_source=github&utm_medium=readme&utm_campaign=end-to-end-wiring-verification).
