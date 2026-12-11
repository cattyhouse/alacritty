# 本地固定证书签名：让 TCC 权限在重复构建后保留

## 症状

在「系统设置 → 隐私与安全性 → 完全磁盘访问权限」里给 `/Applications/Alacritty.app`
勾选授权后，只要在 `~/make/alacritty` 里重新执行一次

```sh
make app
cp -R target/release/osx/Alacritty.app /Applications
```

权限就失效，访问受限目录被拒，必须重新勾选。

## 原因

TCC 不是按 App 路径授权，而是按代码签名身份中的 designated requirement（DR）授权。
macOS App 的 DR 由签名身份自动生成：

- Developer ID 身份：DR 绑定团队 ID 与 Bundle ID，不含二进制哈希，更新后仍匹配。
- ad-hoc 身份（`codesign --sign -`）：没有证书和团队，DR 只能退化为该次构建的
  `cdhash` 精确匹配。源码改一行、重新编译一次，CDHash 就变，系统即视为另一个 App，
  原授权无法继承。

上游 `Makefile` 原本就是 ad-hoc 签名：

```make
@codesign --force --deep --sign - "$(APP_DIR)/$(APP_NAME)"
```

## 实测证据（2026-12-11，macOS 27.2.1）

重签前 `/Applications/Alacritty.app`：

```text
Signature=adhoc
TeamIdentifier=not set
designated => cdhash H"4f61334c2b0784d74cc024fe64f9ebd35e8ee5e0"
```

在本机 login 钥匙串创建 Code Signing 自签证书 `alacritty_local_cert`
（`CN=alacritty_local_cert, C=US`，EKU=Code Signing，私钥存在；
`security find-identity -p codesigning` 有 1 个身份但为
`CSSMERR_TP_NOT_TRUSTED`，故 `-v` 校验为 0，这是自签未受信任的正常状态，
不妨碍 `codesign` 使用）后，先在临时副本上验证同一签名命令，成功且 DR 变为：

```text
designated => identifier "org.alacritty" and certificate leaf = H"b0a31dfcd0496e91815b45ec7c1841c7051ec2b8"
```

再对现装版原地重签并严格校验：

```sh
codesign --force --deep --sign alacritty_local_cert /Applications/Alacritty.app
codesign --verify --deep --strict /Applications/Alacritty.app   # 退出码 0
```

重签后 DR 与副本一致（绑定证书叶哈希，不再绑定 CDHash）。

## 做法

`Makefile` 的应用签名行改为固定本地证书：

```make
@codesign --force --deep --sign alacritty_local_cert "$(APP_DIR)/$(APP_NAME)"
```

今后每次 `make app` 产物都带同一签名身份，TCC 授权只需在从 ad-hoc
切到本地证书时重新勾选一次，其后重复构建不再失效。

## 验收标准

- `codesign -d -r- target/release/osx/Alacritty.app` 显示
  `certificate leaf = H"b0a31dfc..."`，而非 `cdhash` 形式。
- `codesign --verify --deep --strict` 退出码为 0。
- 连续两次 `make app` 构建出的 App，DR 相同。

## 已知局限

- 证书只存在于本机 login 钥匙串。换机器需按同一 CN 重新创建；新私钥的叶哈希不同，
  需在那台机器上重新授权一次。切勿删除或重建现有证书，否则又会失效一次。
- 自签证书不受 Gatekeeper 信任，`spctl` 仍会拒绝；这是分发校验问题，不影响本机 TCC 身份识别。
- 修改 Bundle ID（如 `org.alacritty`）或改用其他身份签名，DR 随之改变，授权同样不继承。

## 更新（2026-12-11）：换成 20 年有效期的证书

首张证书 `alacritty_local_cert` 有效期只有 365 天（2026-12-11 至 2027-12-11）。
证书到期后，`codesign` 查找签名身份时会因当前时间不在有效期内而找不到它，
`make app` 的签名步骤随之失败，只能再次换证并重新授权。

现已改为在 login 钥匙串重新创建 `jst_local_codesign_cert`：
有效期 7300 天（2026-12-11 至 2046-12-06），SHA-1 指纹
`05D3BC0182E3690A36CA3D0489901AB417DFFA70`，EKU 为 Code Signing。

实测（同日）：先在临时副本上试签成功，再对 `/Applications/Alacritty.app` 原地重签，
`codesign --verify --deep --strict` 退出码均为 0，DR 为
`identifier "org.alacritty" and certificate leaf = H"05d3bc0182e3690a36ca3d0489901ab417dffa70"`。
`Makefile`、README 与 CHANGELOG 的身份名已同步更新为新证书；
上文验收标准中的叶哈希 `b0a31dfc...` 为旧证书的历史记录，以本节为准。
换证使叶哈希改变，切换后需重新勾选一次完全磁盘访问权限，其后不再因到期失效。
