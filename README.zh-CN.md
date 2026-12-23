# som-examples

[English](README.md) | 简体中文

InHand 核心板（SoM）的应用演示与示例项目。

## 状态

本仓库暂时没有可运行的示例。使用 Core62L 时，可参考 som-docs 中的[应用编译与部署](https://github.com/inhandnet/som-docs/blob/master/docs/core62l/application-development/build-applications.mdx)、[GPIO 与外设访问](https://github.com/inhandnet/som-docs/blob/master/docs/core62l/application-development/gpio-and-peripherals.mdx)和[容器运行](https://github.com/inhandnet/som-docs/blob/master/docs/core62l/application-deployment/containers.mdx)指南。

## 相关仓库

- [Core62L](https://github.com/inhandnet/Core62L) — Core62L 的板级支持包（BSP）与系统镜像。
- [som-docs](https://github.com/inhandnet/som-docs) — InHand 核心板及评估板的硬件资料和软件指南。

## 参与贡献

请向 `master` 提交拉取请求（PR）。每个示例请附上源码、配置文件和 README，并在 README 中说明以下内容。

- 核心板型号、底板型号、系统镜像版本和所需外设。
- 依赖项、编译和运行命令，标明哪些步骤在开发主机上执行，哪些在板端执行。
- 预期输出、实际观察结果，以及哪些步骤尚未上板验证。

## 安全

请勿在代码、配置文件或日志中包含凭据或私有数据。发现安全漏洞时，请私下联系维护者。

## 许可证

本仓库采用 [Apache License 2.0](LICENSE)。第三方材料保留各自的许可证。
