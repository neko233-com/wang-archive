# wang-archive

[English](README.md) | 简体中文

纯 Wang 的有界内存归档和容器编解码库。代码模块名 `Archive`，入口 `src/Archive.wang`，发行包名 `wang-archive` 0.10.0。使用精确依赖锁，默认 `CWANG=0`，不依赖用户安装的 C 工具链。

## 支持范围

- ZIP/ZIP64：`NewZip`、`AddStored`、`AddDeflated`、`EnableZip64`、`Build`；只处理常规文件条目。`Parse`、`ParseWithPassword`、`ParseLimited(hex,password,maxOutput,maxEntries)` 校验中央目录、本地头、ZIP64 元数据、UTF-8 相对路径、data descriptor、长度和 CRC32，或 WinZip AES 认证值。仅保留旧 ZipCrypto 读取用于旧包恢复，不推荐用于安全保护。`AddAesStored(z,name,dataHex,password,strength,saltHex)` / `AddAesDeflated(...)` 使用现有 WinZip AES AE-2；空盐值请求安全随机数，显式盐值只用于确定性互操作测试。没有密码学审计或内存秘密保护承诺。`Find` 的空结果无法区分不存在和空条目，应检查 `Ok` 和条目列表。
- XZ：`XzCompress`、`XzDecompressResult`、`XzDecompressLimited` 支持单流的未压缩 LZMA2 chunk 容器，不支持熵编码压缩。支持无块校验与 CRC32 块校验；核对流头、块头、准确索引记录、填充、索引与 footer 的 CRC。其他过滤器、校验方式和压缩 chunk 明确拒绝。
- Zstandard：`ZstdCompress`、`ZstdDecompressResult`、`ZstdDecompressLimited` 支持单 raw/RLE 帧，可选 content checksum 按 XXH64 seed zero 低 32 位校验；不支持字典、熵编码压缩块或拼接帧。
- Brotli：`BrotliCompress`、`BrotliDecompressResult`、`BrotliDecompressLimited` 支持未压缩 meta-block 与空结束块，检查填充和尾部字节；不支持压缩块及其他未实现的窗口/元数据形式。
- `Crc32` 复用校验后的 CRC 库，非法 hex 返回 `-1`。`Resources` 校验内置清单和小型归档模型。

## 明确边界

当前是内存 hex/字节 API，不是文件系统解包器、大文件流式压缩器或安全沙箱。默认 ZIP 解码总量和简单编码输入最多 1 MiB，默认 ZIP 条目数 1024；加密条目最多 32 个，限制口令派生工作量。显式 `ParseLimited` 支持 0–8 MiB 明文和 1–4096 条目；XZ/Zstd/Brotli 的限额解码 API 支持 0–8 MiB 明文。输入 hex 最多表示 8 MiB 字节，必须是偶数个十六进制字符，不允许空白；文本传输包装需自行 Trim。ZIP 写入再次检查总数据 1 MiB、1024 条目、wire 数据 4 MiB，拒绝危险路径、重复名称、非法 hex、非常规文件属性和矛盾元数据。不会打开任何文件路径。应使用 `Add*` 方法，不要自行构造或修改 `Entry`；`Build` 检查结构、尺寸和 CRC，不认证手动修改的密文。检测到无效结构时返回空串并设置 `Ok=false`，解析失败不会返回部分明文或条目。`EnableZip64` 仅证明小归档的 ZIP64 元数据，不代表多 GB 支持。目录条目、分卷、链接、解包、流式输出及 XZ/Zstd/Brotli 完整熵编码不支持。读取时检查 `Ok` 和 `Error`，旧字符串返回 API 的空值存在歧义。

## 本地验证

```sh
CWANG=0 wang check --ownership .
CWANG=0 wang test --strict --jobs 1 . zip_bounded_paths_and_output_transaction --exact
CWANG=0 wang test --strict --jobs 1 . raw_container_integrity_and_output_limits --exact
```

精确锁定公开 Git 依赖；缺少对象时使用 `wang get --install ALIAS --commit FULL_COMMIT`，不要自动更新分支。现有测试资源是小型互操作夹具。源码/VM 通过不代表原生或全平台已验证。

## 本阶段实际验证

Mac stock0 Wang 1.0.11 候选编译器 `c2046ad7fb3379e1064d6d570e99e9eaf703db36ca618f43687f6863025a7278`：严格所有权 0 诊断（11 模块 / 247 函数 / 24 结构），分阶段实际通过 21 个不同受影响测试。最终变更覆盖非法 ASCII/Unicode/空白、70,000 字节双 meta-block Brotli（1.810 秒）、6 个独立 libzstd 1.6.0 raw 帧校验值、XZ CRC32/无校验块与索引 footer、ZIP64 descriptor/local header/尺寸/路径拒绝、AES128/192/256 现有密文夹具及小型 AES128 写读往返。保留另两个昂贵的旧 AES 聚合测试但不重复运行；不代表原生、全平台、完整熵编码或密码学审计。精确锁 SHA256 `2e31ad936c38dbc90a0150ee300c363fd67feeaacd9c2f2b646a2f02b28193de`。

MIT。
