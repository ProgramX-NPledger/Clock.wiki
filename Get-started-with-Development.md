This project uses [MAUI](https://dotnet.microsoft.com/en-us/apps/maui) to achieve cross-platform compatibility for Windows and macOS.

# Configuration in IDE

## Visual Studio

Completed by [Issue #7](https://github.com/ProgramX-NPledger/Clock/issues/7)

## Rider

Based on guidance at [JeBrains](https://rider-support.jetbrains.com/hc/en-us/community/posts/6087514959122-Windows-Environment-Setup-for-MAUI-Development-Windows-Desktop-Application-).

### Install .NET

MAUI requires at least .NET v6.0.300.

[Download](https://dotnet.microsoft.com/en-us/download) .NET from Microsoft.

### Install Workloads

Execute the following to install workloads necessary for MAUI development:

`dotnet workload install maui`

To install the MAUI workload, including Android SDK, iOS, macOS (Catalyst) and Windows requirements. This will require local elevation and a reboot. Although this installs Android and iOS resources, this project does not deploy to Android or iOS.

`dotnet workload install wasm-tools`

To install WASM tooling. This will require local elevation and a reboot.

### Install Java JDK

The latest JDK can be downloaded from [Microsoft's Open JDK build](https://www.microsoft.com/openjdk).

A known working version (v11) is available at https://aka.ms/download-jdk/microsoft-jdk-11.0.15-windows-x64.msi

If you opted to set the `JAVA_HOME` environment variable, you should reboot your machine to make sure it is seen by all processes.

### Rider

Make sure the **Xamarin iOS & Mac** _Environment_ is installed. Locate this in Rider's settings and selecting **Environment**:

![image](https://github.com/ProgramX-NPledger/Clock/assets/145849772/197ebbcc-859c-4d41-8902-bffdfb5b1738)

# Get the source

Get the source from GitHub:








