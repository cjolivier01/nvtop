# NVTOP

NVTOP stands for Neat Videocard TOP, a GPU and accelerator task monitor with an
interface similar to htop. It displays utilization, memory, temperature, power,
and running processes for multiple devices.

NVTOP supports AMD, Apple, Huawei Ascend, Intel, NVIDIA, NVIDIA Tegra (Jetson),
Qualcomm Adreno GPUs and AI accelerators, Broadcom VideoCore, Rockchip, MetaX,
Enflame, Tenstorrent, Iluvatar CoreX, T-Head PPU, Intel Gaudi, and ARM Mali
devices. Available metrics depend on your hardware, driver, and operating
system.

![NVTOP interface](screenshot/NVTOP_ex1.png)

## Table of Contents

- [Installation](#installation)
  - [Ubuntu / Debian](#ubuntu--debian)
  - [Fedora / Red Hat / CentOS](#fedora--red-hat--centos)
  - [OpenSUSE](#opensuse)
  - [Arch Linux](#arch-linux)
  - [Gentoo](#gentoo)
  - [AppImage](#appimage)
  - [Snap](#snap)
  - [Conda-forge](#conda-forge)
  - [Pixi](#pixi)
  - [Docker](#docker)
  - [WSL2](#wsl2)
- [Using NVTOP](#using-nvtop)
- [GPU and Accelerator Support](#gpu-and-accelerator-support)
- [Building from Source](#building-from-source)
- [Troubleshooting](#troubleshooting)
  - [Reporting Layout Problems](#reporting-layout-problems)
- [License](#license)

## Installation

Install NVTOP with your package manager, use an [AppImage](#appimage) or
[Snap](#snap), or [build from source](#building-from-source).

### Ubuntu / Debian

On Ubuntu 22.04, Debian 11, and newer:

```bash
sudo apt install nvtop
```

A [PPA for Ubuntu 22.04 and newer](https://launchpad.net/~quentiumyt/+archive/ubuntu/nvtop),
maintained by [Quentin Lienhardt](https://github.com/QuentiumYT), provides NVTOP
with NVIDIA, AMD, and Intel support:

```bash
sudo add-apt-repository ppa:quentiumyt/nvtop
sudo apt install nvtop
```

### Fedora / Red Hat / CentOS

On Fedora 43 and newer:

```bash
sudo dnf install nvtop
```

On Red Hat Enterprise Linux 8, 9, and 10, enable EPEL first:

```bash
sudo dnf install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-$(rpm -E %{rhel}).noarch.rpm
sudo dnf install nvtop
```

On CentOS Stream, Rocky Linux, and AlmaLinux:

```bash
sudo dnf install -y epel-release
sudo dnf install nvtop
```

### OpenSUSE

On OpenSUSE 16.0 and newer:

```bash
sudo zypper install nvtop
```

### Arch Linux

```bash
sudo pacman -S nvtop
```

### Gentoo

```bash
sudo emerge -av nvtop
```

### AppImage

Download the AppImage for your architecture (`x86_64` or `aarch64`) from the
[release page](https://github.com/Syllo/nvtop/releases/latest). Make the downloaded
file executable and run it, replacing the filename below with yours:

```bash
cd "$HOME/Downloads"
chmod u+x "nvtop-<version>-<arch>.AppImage"
./"nvtop-<version>-<arch>.AppImage"
```

The AppImage requires glibc 2.28 or newer (for example, Ubuntu 20.04+, Debian 10+,
or RHEL 8+) and your GPU drivers installed on the host.

### Snap

Install the Snap and connect the permissions for the features you need:

```bash
snap install nvtop
# Allow terminating processes from NVTOP
snap connect nvtop:process-control
# Allow reading hardware information such as fan speed and power
snap connect nvtop:hardware-observe
# Allow listing GPU processes and their GPU usage
snap connect nvtop:system-observe
```

Listing the processes using AMD, Intel and other GPUs driven by in-kernel
drivers requires snapd from 2026 or newer. With older versions, the devices are
still monitored but their processes are not shown.

### Conda-forge

```bash
conda install --channel conda-forge nvtop
```

The package is maintained in the [conda-forge feedstock](https://github.com/conda-forge/nvtop-feedstock).

### Pixi

```bash
pixi global install nvtop
```

### Docker

For NVIDIA GPUs, install the NVIDIA drivers and
[NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html#docker),
then build and run the container:

```bash
git clone https://github.com/Syllo/nvtop.git
cd nvtop
sudo docker build --tag nvtop .
sudo docker run -it --rm --runtime=nvidia --gpus=all --pid=host nvtop
```

`--pid=host` makes host GPU processes visible to NVTOP.

### WSL2

Support in WSL2 depends on your GPU vendor. For NVIDIA, follow
[NVIDIA's CUDA on WSL2 guide](https://docs.nvidia.com/cuda/wsl-user-guide/index.html#getting-started-with-cuda-on-wsl).
Use the driver provided by Windows; installing NVIDIA Linux drivers inside
WSL2 can cause driver version mismatches.

## Using NVTOP

Start the interactive monitor with:

```bash
nvtop
```

Use these keys to control the interface:

| Key | Action |
| --- | --- |
| `F2` | Open setup to choose devices, charts, and display options |
| `F6` | Change the process sort order |
| `F9` | Send a signal to the selected process |
| `F12` | Save preferences for future runs |
| `F10`, `q`, or `Esc` | Quit |

Each device header sits above its chart by default. Header and chart groups
stack vertically, or share a row when the terminal is too short. To restore
the layout with all headers above all charts, open **F2 → General** and disable
**Group device headers with their plots**. The layout changes when you leave
setup; **F12** saves the choice for future runs. When the terminal is too
narrow for one header per chart, the headers of neighbouring charts stack in a
column above them, in GPU order. Charts are merged only when they cannot fit
otherwise, and very small terminals keep all headers above the charts.

If headers or plots look misplaced, use the optional simulated
[layout preview to reproduce and report the problem](#reporting-layout-problems).
It also lets you explore layouts with more GPUs than your machine has.

To hide panels, enable **Hide device headers** or **Hide plots** in
**F2 → General**, or **Don't display the process list** in **F2 → Processes**.
The layout updates when you leave setup; **F12** saves the settings. Hiding
plots preserves your selected metrics so they return when you show plots again,
with their history starting over.
The command-line equivalents are `--no-headers`, `-p` / `--no-plot`, and
`-P` / `--no-processes`.

In setup, the **Devices** section chooses which GPU temperature is shown and
plotted: the hotspot (the hottest point of the die, the default) or the edge
sensor. A GPU that reports only one of them shows that one. The same section
configures the utilization bars and the memory display. The **Chart** section
selects the plotted metrics, such as utilization, temperature, power, clocks,
and PCIe RX / TX load (throughput as a percentage of the link bandwidth).

Utilization bars are green, turn yellow from 75% and red from 90%; effective
load is shown in cyan. The yellow and red levels can be moved or disabled, and
the effective load overlay hidden, in the **Devices** section.

Charts are drawn with Unicode braille dots by default, with each metric in its
own color. The bottom axis shows elapsed time in seconds, including fractional
seconds for short time ranges. Intermediate labels are omitted when they
would overlap in a narrow plot. For the original appearance, disable
**Finer plot lines** or
**Graphical utilization bars** in setup, or use `--legacy-plot` and
`--legacy-bars` on the command line. NVTOP switches to the legacy style
automatically when the locale is not UTF-8, on the Linux console, or when it
was built without wide-character ncurses. The legacy bars are also used with
`--no-color` or on terminals with fewer than 8 colors.

Preferences saved with `F12` are stored in `$XDG_CONFIG_HOME/nvtop/interface.ini`
(usually `~/.config/nvtop/interface.ini`); use `-c` to choose another file.

![NVTOP Setup Window](screenshot/Nvtop-config.png)

For command-line help and the full manual:

```bash
nvtop --help
man nvtop
```

For scripting, `nvtop --snapshot` (`-s`) prints a JSON snapshot and
`nvtop --loop` (`-l`) prints snapshots repeatedly. Snapshots report both GPU
temperatures, as `temp` and `hotspot_temp`.

### Reading the Display

Devices without memory of their own (integrated GPUs and NPUs, and
unified-memory systems such as DGX Spark) share the system memory with the
host. For them, `MEM` shows:

- **used**: the memory processes have allocated for this device only;
- **total**: that amount plus the system memory still available for new
  allocations, capped at the total system memory.

The total therefore shrinks when the CPU or other programs use more memory.
Buffers shared between processes are counted once, so the used amount is a
lower bound. If device allocations cannot be read, NVTOP shows system memory
usage instead, labeled `RAM`. Apple's memory display differs; see
[Apple](#apple).

To always see system RAM usage for these devices, start NVTOP with
`--system-memory` (`-M`) or enable it in setup (for all devices in the
**Devices** section, or per device in the **Chart** section). This only
changes the interactive display: snapshots always report the device memory in
`mem_*` and the system memory in `system_total_memory` and
`system_free_memory`.

`SYS-FAN` indicates that an integrated device has no fan of its own and relies
on system cooling (snapshots report `"System Fan"`). Versions up to 3.4.0 showed
`CPU-FAN` / `"CPU Fan"` instead. Metrics the hardware or driver does not
provide appear as `N/A`.

## GPU and Accelerator Support

Install the driver for your device before running NVTOP. Support for recent
hardware is regularly added to the Linux kernel, so use a kernel recent enough
for your device; the sections below list the minimum versions for each feature.
Older kernels and drivers simply show fewer metrics.

On Linux, NVTOP only sees the processes of the current user unless run as root,
so per-process data and device memory computed from it only cover that user.
When several processes share one device client (for example after `fork()`),
its usage is shown on one of them; the others are listed without metrics.

### AMD

AMD GPUs are supported through the `amdgpu` driver. Older GPUs using `radeon`
have limited metrics. Process monitoring with `amdgpu` requires Linux 5.14 or
newer.

The GPU usage of ROCm/HIP processes is shown on these GPUs and kernels:

| GPU family | Minimum kernel |
| --- | --- |
| CDNA: MI100 / MI200 / MI300 | Linux 5.11 / 6.2 / 6.6 |
| RDNA 3 and RDNA 4 | Linux 7.3 |
| RDNA 1 and RDNA 2 | Linux 7.4 |

On other GPUs and older kernels, ROCm/HIP processes are listed without their GPU
usage.

Depending on the GPU and the kernel, NVTOP also shows:

| Information | GPUs |
| --- | --- |
| Encode/decode usage of the whole GPU, including the processes NVTOP cannot see | RDNA 3, RDNA 4, MI300, APUs from Phoenix to Strix Halo |
| SoC, fabric and video clocks, in the GPU information bar (`-i`) | Radeon VII and later, Renoir and later APUs |
| PCIe throughput, both directions together | MI300 |
| Power of the graphics alone, rather than of the whole chip | Strix Point, Krackan, Strix Halo |
| Memory traffic of the whole chip, as RX and TX | Strix Point, Krackan, Strix Halo and later APUs |

The fan percentage follows the speed the fan spins at, when the GPU reports it,
and the fan speed in RPM is shown when no percentage is available.

### Intel

Intel GPUs are supported through the `i915` and `xe` drivers. Process monitoring
requires Linux 5.19 or newer.

On discrete GPUs, VRAM usage requires `CAP_PERFMON` with `i915` (and with `xe`
on older kernels). An accurate GPU frequency also requires `CAP_PERFMON`. Grant
it with `sudo setcap cap_perfmon=ep $(which nvtop)`, or run NVTOP as root.

With `xe`, discrete Arc A and B series GPUs show their memory temperature since
Linux 6.15. On Arc B series, since Linux 7.0, the GPU and memory temperatures
turn yellow and red as they near their limits.

With `xe`, the SR-IOV virtual functions of a GPU are shown under its physical
function, including those passed to a virtual machine. The device header shows
the utilization and memory of each function, with bars, compactly or not at all
(F2, Devices); a smaller terminal shows less. The process list becomes a tree:
each device has a row with its own values and its processes below it, followed
by a row for each virtual function with its processes below it. The other GPUs
take the same tree. **Process tree** in F2 → Processes is **Auto** by default,
the tree only with virtual functions; **Always** shows it without them too. The
utilization of the virtual functions requires `CAP_PERFMON` and Linux 6.16 or
newer. Their memory use and processes are only shown for virtual functions that
the `xe` driver runs on the host. Configure virtual functions and bind their
drivers before starting NVTOP: a virtual
function bound to `xe` later shows its new driver, but its memory and processes
only after a restart, and changing the number of virtual functions while
monitoring causes NVTOP to exit. When their utilization is measured, monitoring
a GPU with virtual functions keeps its engines out of their idle power state
(RC6); deselect it in setup to allow that state. The `xe` driver itself keeps
such a GPU out of runtime suspend while virtual functions are enabled.

### Intel NPU

Intel NPUs on Meteor Lake, Arrow Lake, Lunar Lake, Panther Lake, Wildcat Lake
and Nova Lake are supported through the in-kernel `intel_vpu` driver. No extra
library is needed.

| Metric | Minimum kernel |
| --- | --- |
| NPU utilization | Linux 6.11 |
| Current and maximum frequency | Linux 6.15 |
| Per-process NPU memory | Linux 6.19 |

Utilization and frequency are device-wide: the driver does not report
per-process utilization, nor the NPU temperature. Keep the refresh interval at
one second or more (the interactive default) for accurate utilization.

Listing processes requires access to `/dev/accel/accelN`, which usually means
membership in the `render` group. Without it, or on kernels before 6.19, the
NPU metrics are still shown but the memory row shows system `RAM` usage.

### AMD NPU

Ryzen AI NPUs (Phoenix, Hawk Point, Strix, Krackan, Strix Halo and their
successors) are supported through the in-kernel `amdxdna` driver. No extra
library is needed.

The NPU only appears when `/dev/accel/accelN` can be opened (usually through
membership in the `render` group). The processes using it are listed with the
NPU memory they hold. NPU utilization, per process and for the device, requires
Linux 7.4 or newer; earlier kernels show `N/A`. On Strix, Krackan and Strix
Halo, the utilization of the device is also reported on earlier kernels, with
its busiest column, along with the NPU power and frequency. Temperature is not
reported.

### NVIDIA

NVIDIA GPUs require the NVML library provided by the NVIDIA driver. GPUs from
the Kepler generation onward are generally supported; see the
[NVML documentation](http://docs.nvidia.com/deploy/nvml-api/nvml-api-reference.html#nvml-api-reference)
for compatibility details.

The integrated GPU of Jetson modules driven by `nvgpu` (Xavier, Orin) is
monitored without NVML; see [NVIDIA Tegra](#nvidia-tegra).

GPUs that report their memory temperature (datacenter GPUs) show it after the
memory clock, as in `MEM 1215MHz  38°C`. It turns yellow within 5°C of the
memory's maximum operating temperature and red past it, as the GPU temperature
does with its slowdown temperature.

The hotspot temperature requires a driver providing NVML 13.4 or newer; older
drivers report the usual GPU temperature only.

Unified-memory systems such as DGX Spark (GB10) and RTX Spark N1X are supported.
Their memory display follows the [shared-memory behavior](#reading-the-display)
described above; in containers, make host processes visible (for example with
`--pid=host`) for complete accounting. A GPU attached through NVLink-C2C shows
`C2C LINK <n>x` instead of the PCIe link, and no PCIe throughput.

Use `nvtop -i` for an extra info bar with clocks NVML does not report (XBAR,
SYS, NVD), or `nvtop -X` to also show static specifications (shader cores, L2
cache, engines) and secondary clocks. These clocks require the NvAPI library
(`libnvidia-api.so.1`) installed by recent drivers; without it the rest of the
interface is unaffected.

**SM occupancy** is the share of the theoretical maximum number of warps that
was resident on the SMs — the same figure DCGM reports as
`DCGM_FI_PROF_SM_OCCUPANCY`. It answers something the GPU utilization rate
cannot: that one only says a kernel was resident, not how much of the machine
it filled, so a workload can sit at 100% GPU with 13% occupancy.

It appears as an `SM[...]` meter on the utilization line next to GPU and MEM,
and as a chart series. Both are **on by default** for NVIDIA GPUs where the
driver reports the counters exist, and both are turned off together from the
*Chart* section of the setup window (F2), per GPU. nvtop samples the counters
only on GPUs that have the metric enabled, so switching it off stops the
sampling too — as does `-p`, which disables the charts and the meter with
them.

The number comes from the NVML GPM API, added in the R520 driver series.
Support is queried per GPU at startup via `nvmlGpmQueryDeviceSupport`, so a
GPU without the counters is simply not offered the metric rather than being
given a meter reading `N/A` and a chart line pinned at zero. If you enable it
by hand on such a GPU, that is what you get.

The meter needs enough room on the device row to sit beside GPU, MEM and the
encoder/decoder meters without squeezing the memory meter below its own text,
and is dropped when there is not. Note that row is sized from the longest GPU
name, not from your terminal, so widening the terminal will not bring the
meter back on a machine where it is absent.

Charts are a separate budget: nvtop fits as many as the terminal has room for
and merges or drops the rest, so on a small terminal with several GPUs a chart
can disappear — an integrated GPU's goes first. Fewer metrics per GPU means
more charts fit, which is one reason to switch SM occupancy off if you are
short of space.


### Adreno

Qualcomm Adreno GPUs are supported through the `msm` driver. Process monitoring
requires Linux 6.0 or newer.

The GPU temperature is the hottest of the GPU thermal zones. It turns yellow and
red as it nears the point where the kernel starts throttling the GPU.

### Qualcomm AI accelerators

Supported devices are Cloud AI 80, Cloud AI 100, AI200 and AI200 virtual
functions, using the Linux `qaic` driver. Cloud AI 100 and AI200 have been
tested. Support is enabled by default; use `-DQUALCOMM_CLOUD_AI_SUPPORT=OFF` to
disable it. Building requires libsystemd or libudev.

Cards are listed even before the driver is loaded. Memory, clocks, temperature
and power need a running card and permission to open `/dev/accel/accelN`, for
example through membership of its group. Processes using the card are listed;
per-process utilization and memory are not available.

Utilization (HVX and HMX bars and plots, and the NPU meter) requires the
QMonitor SDK files, publicly obtainable from the
QMonitor container image
[`ghcr.io/qualcomm/cloud_ai_mgmt_qmonitor:1.23.2.0`](https://github.com/qualcomm/cloud-ai-containers/pkgs/container/cloud_ai_mgmt_qmonitor),
and the QMonitor service running on the host; see the
[Cloud AI SDK documentation](https://qualcomm.github.io/cloud-ai-sdk-pages/)
and [repository](https://github.com/qualcomm/cloud-ai-sdk). Other Sysmon
profiling sessions on the same card can interfere with these readings. JSON
snapshots report `hvx` and `hmx`, with their mean in `gpu_util`; snapshots can
take up to three seconds longer to collect them. Without QMonitor, everything
except utilization is still shown.

CMake finds an SDK installed in `/opt/qti-aic` automatically; use
`-DQMonitor_ROOT=/path/to/sdk` for another location, or
`-DQUALCOMM_CLOUD_AI_QMONITOR_SUPPORT=OFF` to build without QMonitor. CMake may
download Protobuf headers matching the SDK into the build directory; use
`-DQMonitor_DOWNLOAD_PROTOBUF=OFF` to prevent this, or
`-DProtobuf_INCLUDE_DIR=/path/to/include` to provide them.

### Apple

Apple support on macOS is experimental, including Apple Silicon and Intel Macs
with discrete AMD GPUs. Available metrics vary by model and macOS version.
macOS builds support only the Apple backend.

- On Apple Silicon, the memory meter shows Metal allocations against total
  shared physical memory; it does not measure overall system memory pressure.
- Power, GPU clock, temperature and fan speed on Apple Silicon come from
  undocumented macOS interfaces that may change between releases; they show as
  `N/A` when unavailable. The GPU clock may be unavailable on models NVTOP has
  not been validated on. The fan is the chassis fan shared by the SoC.
- On Intel Macs with a discrete AMD GPU, temperature, power, clocks, fan speed,
  used VRAM and per-process GPU usage are reported when the driver publishes
  them.
- PCIe devices show their bus address, link generation and width, and slot name
  (for example `Slot-1` on a Mac Pro).

### Ascend

Huawei Ascend devices are supported with the DCMI library from CANN, tested on
910B3 hardware. Support is disabled by default on Linux: when building from
source, enable it with `-DASCEND_SUPPORT=ON`. For a CANN installation outside
the standard locations, also set `-DASCEND_ROOT=/path/to/Ascend`. Enabling
Ascend turns the NVIDIA, AMD, Intel, Adreno, Mali and MetaX/Iluvatar backends
off by default; re-enable any you need with their CMake options. Metrics depend
on what the installed driver supports.

Devices with HBM also show its temperature after the memory clock. The driver
reports no limit for it, so it is not colored.

### Iluvatar CoreX

Iluvatar CoreX GPUs require the ixML runtime (`libixml.so`) supplied with the
driver. NVTOP looks for it in `/usr/local/corex/lib`, `/usr/local/corex/lib64`,
and the standard library paths; for another location, add its directory to
`LD_LIBRARY_PATH`.

### T-Head PPU

T-Head (平头哥) PPUs require the HGML runtime (`libhgml.so`) from the PPU SDK,
tested on PPU-ZW810E. NVTOP looks for it in the standard library paths and in
`/usr/local/PPU_SDK`; for another location, add its library directory to
`LD_LIBRARY_PATH`.

NVTOP shows utilization, memory, clocks, temperature, power, PCIe link and
throughput, and the processes with their memory and utilization, as far as the
installed driver supports them.

### VideoCore

Broadcom VideoCore support has been tested on Raspberry Pi 4B. It includes
frequency, temperature, utilization, memory, and H.264 decoding metrics.
Outside Raspberry Pi OS, use `linux-rpi` 6.12.y or newer and ensure `/dev/vcio`
is available.

### Rockchip

Rockchip NPU support has been tested on Orange Pi 5 Plus. It provides frequency,
temperature, and utilization.

### NVIDIA Tegra

The integrated GPU of NVIDIA Jetson modules running Linux for Tegra (the
`nvgpu` driver) is supported without NVML or any extra library. It has been
tested on a Jetson AGX Xavier with JetPack 5 (L4T R35.7). Other Jetson modules
are expected to work but have not been tested.

| Metric | Requires |
| --- | --- |
| GPU utilization, clock and temperature | |
| Encode and decode utilization | |
| Fan speed | |
| Power | root |
| Memory clock | root |
| Processes and their GPU memory | root |

Utilization is reported for the whole GPU: Tegra does not report per-process
utilization, nor whether a process uses the GPU for graphics or compute. The
fan is the module's fan, which cools the whole SoC.

Power is the GPU's own where the module measures it separately, as on AGX
Xavier. On AGX Orin, where the GPU shares its power rail with the rest of the
SoC, it is the power of both. Modules where the GPU shares a rail with the CPU,
such as Orin NX and Orin Nano, show no power.

The GPU shares the system RAM. As root, NVTOP lists the processes holding GPU
memory and `MEM` shows their total; this memory also includes the buffers of
the camera and video engines. Otherwise `MEM` shows the system RAM usage and no
process is listed. Processes are not listed inside a container with its own
PID namespace, nor from the Snap, which cannot read the memory clock either.

Refresh intervals shorter than half a second keep the GPU from powering down
while NVTOP runs.

### MetaX

MetaX GPUs require the MXSML library supplied with the driver, tested on MXC500.
See the [MetaX documentation](https://developer.metax-tech.com/doc/index).

### Enflame

Enflame GCUs require the EFML library supplied with the driver. Support has been
tested on S60, L300, and L600 devices.

### Tenstorrent

Tenstorrent Blackhole, Wormhole, and Grayskull accelerators are supported through
the [tt-kmd driver](https://github.com/tenstorrent/tt-kmd), with temperature,
power, clock, fan, PCIe, and process information. No extra library is required.

### Intel Gaudi

Intel Gaudi HPUs require the HLML library supplied with the Habana driver
packages. Support has been tested on Gaudi2 HL-225 with driver 1.24. Goya
devices are also recognized but have not been validated on hardware.

NVTOP shows utilization, memory, clock, temperature, power, PCIe, and process
information.

- Some queries are slow, so values can lag by up to one refresh interval.
- Seeing the processes of other users requires running NVTOP as root.
- Process memory is the value published by the framework (for example PyTorch),
  as shown by `hl-smi`; it appears as `N/A` when the framework does not publish
  it.
- The power limit covers the main 54 V supply only; `hl-smi` also adds the
  auxiliary 12 V supply.

### ARM Mali

ARM Mali GPUs of the Midgard and newer architectures are supported through the
DRM client usage stats interface implementation of the
[Panfrost](https://docs.kernel.org/gpu/panfrost.html) and
[Panthor](https://docs.kernel.org/gpu/panthor.html) drivers. NVTOP can show
utilization, memory, clocks, and process information for these devices. Support
has been tested on `panfrost` running on a Pine H64 Model B SBC, based on the
Allwinner H6 platform with a multi-core ARM Mali-T720 GPU.

Both drivers need GPU profiling enabled to report GPU and process utilization,
and the kernel leaves it disabled by default for power-saving reasons. NVTOP
enables profiling when it has write permission to the GPU's `profiling` sysfs
file, and restores the previous value on normal exit. This normally requires
running NVTOP as root. If profiling is already fully enabled (`1` for Panfrost,
`3` for Panthor), NVTOP leaves it unchanged. Memory and process information can
still be shown with profiling disabled.

To enable profiling manually on the system with the GPU, run the command for its
driver:

```bash
# Panfrost
echo 1 | sudo tee /sys/bus/platform/drivers/panfrost/*.gpu/profiling
# Panthor, such as the Mali-G610 in Rockchip RK3588 systems
echo 3 | sudo tee /sys/bus/platform/drivers/panthor/*.gpu/profiling
```

For Panthor, the value `3` enables both cycle and timestamp sampling. Writing `0`
to the same file disables profiling for either driver.

## Building from Source

You need CMake 3.18 or newer, a C/C++ compiler, Git, and ncurses development
packages. Use ncurses with wide-character support for finer plot lines. AMD and
Intel GPU support also use libdrm and systemd development packages.

Install the dependencies for your distribution:

**Ubuntu / Debian**

```bash
sudo apt install cmake libncurses5-dev libncursesw5-dev gcc g++ git libdrm-dev libsystemd-dev
```

**Fedora / Red Hat / CentOS**

```bash
sudo dnf install cmake ncurses-devel gcc gcc-c++ git libdrm-devel systemd-devel
```

**OpenSUSE**

```bash
sudo zypper install cmake ncurses-devel gcc gcc-c++ git libdrm-devel
```

Some vendors also need a library supplied with their driver or SDK. Libraries
marked *runtime* are loaded when NVTOP starts, so they are not needed to build:

| Vendor | Library | CMake option |
| --- | --- | --- |
| NVIDIA | NVML (runtime), optional NvAPI | `NVIDIA_SUPPORT` |
| AMD, Intel | libdrm | `AMDGPU_SUPPORT`, `INTEL_SUPPORT` |
| Ascend | DCMI from CANN | `ASCEND_SUPPORT` (off by default) |
| MetaX | MXSML | `METAX_SUPPORT` |
| Enflame | EFML | `ENFLAME_SUPPORT` |
| Iluvatar CoreX | ixML (runtime) | `IXML_SUPPORT` |
| T-Head PPU | HGML (runtime) | `PPU_SUPPORT` |
| Intel Gaudi | HLML (runtime) | `GAUDI_SUPPORT` |
| Intel NPU, AMD NPU | none | `INTEL_NPU_SUPPORT`, `AMD_NPU_SUPPORT` |
| ARM Mali (Panfrost, Panthor) | libdrm | `PANFROST_SUPPORT`, `PANTHOR_SUPPORT` |
| Qualcomm AI accelerators | libsystemd or libudev; optional QMonitor SDK module | `QUALCOMM_CLOUD_AI_SUPPORT` |
| NVIDIA Tegra | none | `TEGRA_SUPPORT` |

Support for each vendor is enabled by default where available and can be turned
off with `-D<OPTION>=OFF`. Then build:

```bash
git clone https://github.com/Syllo/nvtop.git
cd nvtop
cmake -S . -B build -DNVIDIA_SUPPORT=ON -DAMDGPU_SUPPORT=ON -DINTEL_SUPPORT=ON
cmake --build build
sudo cmake --install build
```

For an installation without root privileges, set an installation prefix during
configuration and omit `sudo` when installing:

```bash
cmake -S . -B build -DCMAKE_INSTALL_PREFIX="$HOME/.local"
cmake --build build
cmake --install build
```

Ensure the chosen prefix's `bin` directory is in your `PATH`.

Select a build type with `-DCMAKE_BUILD_TYPE=`: `Release` (no debug info),
`RelWithDebInfo` (with debug info), or `Debug` (warnings and sanitizers, for
development).

### Top level Makefile

The repository root ships a `Makefile` that wraps the CMake invocations above,
so each build type lands in its own directory under `build/` and the trees do
not reconfigure each other away:

```bash
make              # List every target with a short description
make perf         # Release build in build/release
make debug        # Debug build (extra warning flags) in build/debug
make asan         # Debug build with the address/undefined sanitizers
make test         # Configure with BUILD_TESTING=ON and run ctest
make run          # Build Release and run it
make perf && sudo make install  # Install (DESTDIR is honored)
make distclean    # Remove build/ and dist/ entirely
```

`uninstall` removes exactly the files recorded in the build tree's install
manifest, then deletes any directory the install left empty, walking up to but
never including the prefix. It therefore needs the build tree the install came
from; without that manifest it refuses rather than guess.

`install` deliberately does not build: compiling under `sudo` would leave the
build tree owned by root and break the next unprivileged `make perf`. The
install prefix therefore belongs to the configure step — use
`make perf PREFIX=/opt/nvtop && sudo make install`. Passing a `PREFIX` to
`install` that disagrees with the one the tree was built for is refused rather
than silently installing somewhere else.

`make -j N <target>` is forwarded to CMake as `--parallel N`; extra configure
flags go through `CMAKE_ARGS`, for example
`make perf CMAKE_ARGS="-DNVIDIA_SUPPORT=ON -DAMDGPU_SUPPORT=OFF"`.

### Building a Debian package

`make deb` builds two packages into `dist/` (needs `dpkg-dev`):

* `nvtop_<version>_<arch>.deb` — the same shape as the package in the Ubuntu
  archive: same package name, section, priority and description, a stripped
  binary with a compressed man page, and a `postinst` that applies
  `setcap cap_perfmon=ep`. The library dependencies are derived with
  `dpkg-shlibdeps` from the binary that was actually built, so they match the
  feature flags you compiled with.
* `nvtop-pin_<version>_all.deb` — installs
  `/etc/apt/preferences.d/99-nvtop-local.pref`, which gives every *repository*
  version of `nvtop` a negative priority. With it installed, `apt upgrade` and
  `apt full-upgrade` leave your locally built nvtop alone instead of replacing
  it with the distribution's. The flip side is that `apt install nvtop` then
  has nothing to install either. The pin file is a conffile, so
  `apt-get purge nvtop-pin` drops the pin — plain `remove` leaves it behind.

```bash
make deb                              # both packages
make deb-only                         # just nvtop
make deb-pin                          # just the apt pin (no compilation)
make deb PACKAGE_VERSION=3.3.2-2      # override the version
```

The script prints the exact `dpkg -i` line to install what it just built;
`dist/` is not cleared between runs, so a glob can match several versions.

`packaging/make_deb.sh` can also be run directly; `--help` lists its options,
and anything after `--` is passed to the CMake configure step. Setting
`SOURCE_DATE_EPOCH` makes repeated builds of the same tree byte-identical.

The package has to link against the distribution's libraries, so the build
needs the distribution's `-dev` packages — on Debian and Ubuntu at least
`libncurses-dev`, plus `libdrm-dev libsystemd-dev libudev-dev` for AMD and
Intel support. It is not enough for an active conda environment or virtualenv
to supply them: CMake searches the prefix the running `cmake` was installed
into, so conda's `cmake` finds conda's ncurses with no environment variable
involved, and the binary then needs libraries no Debian package owns —
`dpkg-shlibdeps` cannot name a dependency for them, and conda's ncurses wants
a `libtinfow.so.6` that Debian and Ubuntu do not ship at all. `make deb`
therefore hides those prefixes from the configure step and checks the binary
before packaging it, failing with the missing `-dev` package rather than
writing a `.deb` that cannot be installed. Pass
`-DCMAKE_IGNORE_PREFIX_PATH=` after `--` to build against such a prefix on
purpose.

The local package is versioned `3.3.2-1`, which outranks what the archive
ships today — but `-1` is the lowest plausible Debian revision, so any future
`3.3.2-2` or `3.3.2-1ubuntu1` would win. That is what `nvtop-pin` is for.
`nvtop-pin` deliberately writes to `/etc/apt/preferences.d`, which lintian
flags as `package-installs-apt-preferences`; it is meant for local use, not
for upload to an archive.

### Building against another Ubuntu release

`make deb` produces a package for the machine that ran it: `dpkg-shlibdeps`
reads the dependency versions off the binary it was handed. Built here on
26.04 the package declares `libc6 (>= 2.38)`, which installs on 24.04 but is
*uninstallable* on 22.04, whose glibc is 2.35. `make deb-docker` builds inside
a container of the target release instead, so the ABI baseline matches the
machine the package is for — the same source in a 22.04 container declares
`libc6 (>= 2.34)` and installs there.

```bash
make deb-docker                   # the TARGET_UBUNTU default, 24.04
make deb-ubuntu22                 # or -ubuntu24, -ubuntu26
make deb-docker TARGET_UBUNTU=26.04
```

Packages land in `dist/ubuntu<release>/`. Needs Docker. The container is fed
`git archive HEAD`, never the working tree, so the package corresponds to a
commit — the build refuses to run with tracked modifications.

### Deploying to other machines

`make deploy NODES=...` detects each node over SSH, builds one package per
distinct Ubuntu release in the set, uploads it, and installs it with apt so
the dependencies resolve:

```bash
make deploy   NODES=workstation,lab-01,lab-02
make undeploy NODES=workstation,lab-01,lab-02
```

Nodes need non-interactive SSH and passwordless `sudo`, and must be Ubuntu
22.04, 24.04 or 26.04 (or a derivative, matched on `UBUNTU_CODENAME`) on the
same architecture as the build host — the containers build natively, so
cross-architecture nodes are reported as unsupported rather than attempted. A
node that is unreachable or unsupported fails on its own; the others still
deploy, and the run ends with a per-node summary table.

`nvtop-pin` is installed in the same apt transaction as `nvtop`, so the
deployed build is not replaced by the distribution's on the next upgrade. Set
`DEPLOY_PIN=0` to skip it.

**`undeploy` purges any `nvtop`, not just one this tool installed.** It does
not check where the installed package came from, so running it on a node that
had the distribution's `nvtop` leaves that node with no `nvtop` at all —
deploy followed by undeploy is not a round trip. It purges rather than removes
so that the pin file in `/etc/apt/preferences.d` goes away with it.

Deployed packages are versioned `<project>-1+git<epoch>.<hash>`, so
redeploying a later commit registers as an upgrade and the summary tells you
which build each node is running. That suffix outranks `3.3.2-1`, and the
`-1ubuntu1` / `-1build1` forms, but **not** a `3.3.2-2`: if the archive ever
ships a higher Debian revision of the same upstream version it wins, which is
what `nvtop-pin` is there to prevent.

Other knobs:

| Variable | Effect |
| --- | --- |
| `PACKAGE_VERSION` | Override the derived version |
| `DEPLOY_OUTPUT_DIR` | Package output root (default: `dist`) |
| `DEPLOY_PIN=0` | Do not install `nvtop-pin` |
| `DEB_MAINTAINER` | Maintainer in the package; defaults to your git identity, which ends up in the control file and changelog on every node |
| `NVTOP_DEPLOY_SSH_OPTS` | Extra ssh/scp options, e.g. `-J bastion` or `-i ~/.ssh/lab`. Use `-o Port=N` rather than `-p`, which means different things to ssh and scp. These are appended after the built-in options, and ssh takes the first value per keyword, so they cannot override `BatchMode` or `ConnectTimeout` |
| `NVTOP_DEPLOY_SSH_CONNECT_TIMEOUT` | SSH connect timeout in seconds (default: 10) |

Deploy builds from `git archive HEAD` and refuses to run with tracked
modifications, so commit or stash first.


## Troubleshooting

- **Missing or unreadable plot characters:** Try `nvtop --legacy-plot`. When
  building from source, install ncurses with wide-character support and rebuild
  in a clean build directory.
- **`ncurses: cannot initialize terminal type`:** Ensure `$TERM` matches your
  terminal and is not `unknown`. In PuTTY, set **Terminal-type string** to
  `putty` under **Connection > Data > Terminal Details**.
- **`NO GPU to monitor.` with NVIDIA:** Ensure the NVIDIA driver and its NVML
  library (`libnvidia-ml.so.1`) are installed and available. In WSL2, use the
  Windows-provided driver as described in [WSL2](#wsl2).
- **Missing processes or metrics:** Check the driver and kernel requirements
  in [GPU and Accelerator Support](#gpu-and-accelerator-support), along with
  permissions to access the device and processes.
- **Build errors inside a Conda environment:** Try `conda deactivate` before
  running CMake.

### Reporting Layout Problems

If NVTOP shows misplaced headers or plots, overlapping panels, or another
unexpected layout, reproduce it with the optional `nvtop-layout-preview`
program. It uses the same interface with simulated GPUs, so you can test any
GPU count without needing that hardware.

Follow [Building from Source](#building-from-source) to install the build
dependencies and get the source. From the source directory, enable and build
the preview; it is compiled only with `NVTOP_BUILD_LAYOUT_PREVIEW=ON`:

```sh
cmake -S . -B build -DNVTOP_BUILD_LAYOUT_PREVIEW=ON
cmake --build build --target nvtop-layout-preview -j
./build/src/nvtop-layout-preview --gpus 4 --metrics 2 --extra-rows 0
```

Match the settings to the NVTOP layout you want to report:

| Preview option | What to set |
| --- | --- |
| `--gpus N` | Number of GPUs shown, from 1 to 64 (default: 4) |
| `--metrics N` | Number of metrics plotted per GPU, from 0 (no plot) to 4 (default: 2) |
| `--metrics 1,2,3,4` | Separate metric counts for GPUs 0, 1, 2 and 3; the list repeats if there are more GPUs |
| `--extra-rows N` | Extra rows below each standard three-row header, from 0 to 3 (default: 0) |
| `--sriov-vfs N` | Make GPU 0 an SR-IOV physical function with N virtual functions, from 0 to 63 (default: 0) |
| `--sriov-vfs 4,0,8` | Separate virtual function counts for GPUs 0, 1 and 2; the GPUs after the list have none |
| `--legacy-layout` | Start with all headers above all plots |
| `--no-headers` | Hide the device headers |
| `-p`, `--no-plot` | Hide all plots while preserving the selected metrics |
| `-P`, `--no-processes` | Hide the simulated process list |

You can combine the visibility options, just as in NVTOP. For example, show
only plots for four GPUs with two metrics each:

```sh
./build/src/nvtop-layout-preview --gpus 4 --metrics 2 --no-headers --no-processes
```

Use `--no-plot --no-processes` to show only headers, or
`--no-headers --no-plot` to show only processes. These controls are also
available in the preview's **F2** menu. Even with all three panels hidden,
you can still open setup or press **d** to capture a report.

For header rows, use `--extra-rows 0` with the standard headers and
`--extra-rows 1` for the extra dynamic info row enabled by `nvtop -i`
(`--gpu-info`). With `nvtop -X` (`--all-info`), count the total extra rows
actually shown: the dynamic info row plus the rows of static specs and
secondary clocks. Usually this means `--extra-rows 2`, but use
`--extra-rows 3` if there are three extra rows. The row count depends on the
information your GPUs report.

For example, four GPUs with two metrics each and one extra header row:

```sh
./build/src/nvtop-layout-preview --gpus 4 --metrics 2 --extra-rows 1
```

For four GPUs with one, two, three and four metrics respectively, and two
extra header rows:

```sh
./build/src/nvtop-layout-preview --gpus 4 --metrics 1,2,3,4 --extra-rows 2
```

Press **F2** to select individual metrics, adjust header info, or change the
monitored GPUs; press **t** to compare the grouped and original layouts. Preview
settings last only for this session, so match any relevant saved NVTOP
preferences manually. Press **q** to quit without a report.

To capture and report the problem:

1. Keep the terminal at the size where the problem appears and take a
   screenshot of **real NVTOP**, if possible.
2. Quit NVTOP and run the preview in the **same terminal, without resizing**,
   using matching GPU counts, plot metric counts and extra header rows.
3. Press **d** to stop the preview and print the `NVTOP_LAYOUT_REPORT` line.
   This also works while setup is open.
4. Open a [bug report](https://github.com/Syllo/nvtop/issues). Paste the
   **complete report line** into a code block and attach the NVTOP screenshot
   if available. Include the preview command, any steps needed to reproduce
   the problem, and a description of what looks wrong and what you expected.

The report records the terminal size, settings, metric counts, GPU-to-plot
assignments, and actual positions and sizes of the headers, plots, process
list and setup window. Keeping the terminal size unchanged lets us compare
those positions with your NVTOP screenshot.

## License

NVTOP is licensed under GPLv3 or any later version. See [COPYING](COPYING) for
the full license.
