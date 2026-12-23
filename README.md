# som-examples

English | [简体中文](README.zh-CN.md)

Application demos and sample projects for the InHand system-on-module (SoM) family.

## Status

This repository does not yet contain runnable examples. For Core62L, the application guides in som-docs show how to [build and deploy an application](https://github.com/inhandnet/som-docs/blob/master/docs/core62l/application-development/build-applications.mdx), [access GPIO and peripherals](https://github.com/inhandnet/som-docs/blob/master/docs/core62l/application-development/gpio-and-peripherals.mdx) and [run containers](https://github.com/inhandnet/som-docs/blob/master/docs/core62l/application-deployment/containers.mdx).

## Related repositories

- [Core62L](https://github.com/inhandnet/Core62L) — board support package (BSP) and OS images for Core62L.
- [som-docs](https://github.com/inhandnet/som-docs) — hardware documentation and software guides for InHand SoMs and their evaluation boards.

## Contributing

Open a pull request against `master`. For each example, include the source code, configuration and a README that covers the following.

- Identify the module, carrier board, OS image version and any required peripherals.
- List the dependencies and give the build and run commands. Distinguish steps on the host from those on the board.
- Describe the expected output, what you observed and which steps you did not test on hardware.

## Security

Keep credentials and private data out of code, configuration files and logs. Report vulnerabilities privately to the maintainers.

## License

This repository is licensed under the [Apache License 2.0](LICENSE). Third-party materials retain their own licenses.
