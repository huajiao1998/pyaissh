# pyaissh 跳板机（子文档）

> 这是 pyaissh skill 的**子文档**（位于技能目录 `docs/` 子目录下，按需读取、不随 SKILL.md 自动注入）：契约（stdout 单行 JSON / 退出码 / error 类型）以 SKILL.md 为准，本文只讲跳板机（`--jump`）的完整语义。
> **何时读**：需要通过跳板机连接目标主机、跳板报错（`jump_failed` 或跳板认证/连接失败）时。

## 用法

```bash
python3 pyaissh.py exec root@10.0.0.5 --jump root@1.2.3.4:2222 --cmd 'hostname'          # 推荐：密码走 PYAISSH_JUMP_PASSWORD / .env，不进程留痕
python3 pyaissh.py exec root@10.0.0.5 --jump root@1.2.3.4:2222 --jump-password 'xxx' --cmd 'hostname'   # 能跑，但会打 WARN
python3 pyaissh.py exec root@10.0.0.5 --jump root@1.2.3.4:2222 --jump-key ~/.ssh/id_rsa --cmd 'hostname'  # 跳板用密钥
python3 pyaissh.py exec root@10.0.0.5 --jump @bastion --cmd 'hostname'   # 跳板也支持 @别名（PYAISSH_HOST_BASTION）
```

- 跳板机凭据优先级：`--jump-key` / `PYAISSH_JUMP_KEY` > `--jump-password` / `PYAISSH_JUMP_PASSWORD` > **`PYAISSH_PASSWORD` 回落（v1.4.9 起，仅密码；密钥不回落——错误的 `PYAISSH_KEY` 会短路原本可用的默认密钥路径）** > 默认私钥 > agent；回退生效时 stderr 打 `[JUMP] ... 密码回退使用 PYAISSH_PASSWORD`；`--jump @别名` 复用 `PYAISSH_HOST_<名称>` 配置及其专属凭据（配了别名凭据时抑制 `PYAISSH_JUMP_*` 与 `PYAISSH_PASSWORD` 回落）
- **`--jump-password` 会多一条提醒**（不阻断）：密码出现在命令行参数里，本地 `ps` 可见、宿主/AI 的调用记录也会带上。**双通道送达**——stderr 日志给交互的人，结果 JSON 的 `warnings[]` 给纯 `--json` 消费方（`2>/dev/null` 丢 stderr 也看得见，那才是主要受众）；更干净的等价写法是 `PYAISSH_JUMP_PASSWORD` 环境变量或 `.env`（样例见 `.env.example`，显式参数仍优先）
- `--jump` 里不写用户名（如 `--jump 1.2.3.4:2222`）时回退用**目标机用户名**（与 `-u`/`PYAISSH_USER` 同源）
- 跳板机自身认证/连接失败的错误 message 带 `[跳板机 user@host]` 前缀（注意：错误 JSON 的定位字段 `host`/`user`/`port` 仍是目标机，需靠 message 前缀区分失败对象）
- 跳板 + 大文件并行分片下载：只建 **1 条**跳板 SSH，k 个分片各开一条 direct-tcpip 隧道共享它

## 默认跳板（`.env` / 环境变量 `PYAISSH_JUMP`）

- 在 `.env`（或进程环境变量）里设 `PYAISSH_JUMP=user@host[:port]`（或 `@别名`）后，**所有连接自动经该跳板**：每次调用不写 `--jump` 也会先连跳板、再由跳板隧道连目标，等价于把 `--jump <值>` 写进每次调用。
- 优先级：**`--jump` 显式传参 > `PYAISSH_JUMP`**；两者都没有才直连目标。地址语法与 `--jump` 完全相同（`[user@]host[:port]` 或 `@别名`），跳板凭据仍按上面那条优先级链。
- 留空或删除该变量即恢复直连。生效时 stderr 打一行 `[JUMP] 未传 --jump，使用默认跳板 PYAISSH_JUMP=…`，便于确认本次走的是默认跳板（不改 JSON 字段，也不进 `warnings`）。
- 给了跳板凭据（`--jump-password`/`--jump-key`/`PYAISSH_JUMP_PASSWORD`/`PYAISSH_JUMP_KEY`）却既没 `--jump` 也没配 `PYAISSH_JUMP` 时，仍然打 WARN「已忽略」。
