<div align="center">
  <a href="README.md"><b>hartwood</b></a>
</div>

# Terms and Conditions

These terms govern your use of hartwood, an open source emulator of a
RISC-V computer (the "Software").
By using, building, running, or contributing to the Software, you agree to
these terms.
If you do not agree, do not use the Software.

## 1. Licence

The Software is licensed under the GPL-3.0-or-later licence, in the [LICENSE](LICENSE) file.
That licence is the authoritative statement of your rights to use, copy,
modify, and distribute the Software.
If anything here conflicts with the LICENSE file, the LICENSE file governs.

## 2. No warranty

The Software is provided "as is", without warranty of any kind, express or
implied.
This includes the warranties of merchantability, fitness for a particular
purpose, and noninfringement.
You use the Software at your own risk.

## 3. Limitation of liability

To the maximum extent that the law permits, the authors and copyright holders
are not liable for any claim, damages, or other liability that arises from the
use of the Software.
This applies whether the claim is in contract, in tort, or otherwise.

## 4. An emulator is not the hardware

The Software runs programs for RISC-V. It is not a model of any chip that
you can buy, and its timing has no relation to real time or to real
hardware. A program that runs on the Software can fail on hardware, and the
other way round.

Do not use the Software to make a decision about safety, about money, or
about a product, from the behaviour of a program on it alone.

## 5. Guest images

The scripts of this repository download and build Linux, OpenSBI, BusyBox,
xv6 and the riscv-tests suite. Each one carries its own licence, and that
licence governs it. The Software does not include them, and the web demo
serves the images that CI builds from their source, under those licences.

## 6. Contributions

If you contribute to the Software, you agree that your contribution carries the
same GPL-3.0-or-later licence as the rest of the project.
See [CONTRIBUTING.md](CONTRIBUTING.md) for how to take part.

## 7. Project name

"hartwood" and the `hartwood` command name identify this project.
You may refer to the project by name.
Please do not use the name in a way that suggests endorsement of, or connection
with, a modified or unofficial version, without permission.
The project has no connection to RISC-V International or to QEMU.

## 8. Changes to these terms

These terms may change as the project grows.
The version in the default branch of the repository is the current one.
If you continue to use the Software after a change, you accept the updated
terms.
