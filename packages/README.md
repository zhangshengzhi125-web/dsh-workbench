# packages

每个插件一个子目录，各自包含：

- package.json（含 dsh.bundle 声明）
- cordis.patch.yml
- README.md
- 源码与测试

约定：engines.dsh 必须写范围（如 ^0.2.2-rc.1），不要写精确版本。
