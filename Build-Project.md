# Introduction

No pre-built binaries are provided. The goal of this page is to help you compile your own version of the software. It includes instructions on how to install the necessary components in the IDE and how to compile the project.

The project is guaranteed to compile with the latest Delphi Community Edition (currently version 12). This version is free for open-source projects and is more than enough for this project.

While I use the latest version of Delphi (currently version 13 Professional) during development, I avoid using the newest language features until they are available in the Community Edition. This usually happens about 18 months after a new Professional version is released.

If you have a Professional version of Delphi (Licensed User), please ensure it is at least as recent as the current Community Edition. You can use the [`Dist.bat`](https://github.com/DarkCoderSc/OptixGate/blob/main/dist.bat) script (located in the project root) to compile all different parts without openning the IDE.

# Build Project Manually

This guide will walk you through setting up the development environment for Optix Gate. Even if you have never used the Delphi IDE before, following these steps sequentially will ensure all necessary components are correctly installed and configured.

## Install the Latest Version of the Free Delphi Community Edition

To get started with Delphi Community Edition, follow these steps:

1. **Visit the Official Website**: Go to the [Embarcadero](https://www.embarcadero.com/products/delphi/starter) website where you can download the Delphi Community Edition for free.
2. **Create an Account**: You'll need to sign up for an Embarcadero account. If you don't have one, simply create a new account.
3. **Download the Installer**: Once logged in, download the Delphi Community Edition installer from the website.
4. **Run the Installer**: After the download completes, run the installer and follow the on-screen instructions (keep all default) 
5. **Activate the License**: During installation, you'll be prompted to enter your account details to activate the free license. The activation serial will be sent to your Embarcadero email account immediately after you download the installer. Retrieve the serial from your email and enter it when prompted to complete the activation process.
6. **Complete Installation**: After activation, the installation process will continue. Once finished, you can begin configuring the Delphi environment to build Optix.

## Clone The Repository

First, you need to get the source code onto your local machine. Open your terminal or command prompt and run:

```bash
git clone https://github.com/DarkCoderSc/OptixGate.git
```

## Install Required Components

Before building Optix Gate, the environment requires two core component libraries. These extend the standard Delphi capabilities to provide the specific look and functionality of the application:

- **NeoFlat (Internal):** A custom component developed specifically for this project. It handles the retro "flat" user interface (UI) design, giving the application its unique oldschool aesthetic.
- **Virtual Treeview (External):** Developed by [JAM Software](https://www.jam-software.com/virtual-treeview), this is an industry-standard library that replaces the basic Windows list and tree views. It allows OptixGate to handle large amounts of data with high performance and advanced visual customization.

### Install NeoFlat

1. Navigate to: `PROJECT_ROOT\Core\VCL\NeoFlat`

<img alt="NeoFlat Components Folder (Explorer)" src="https://github.com/user-attachments/assets/1efbbe9b-5e74-4310-9b28-ca44cbf0769e" />

2. Open the file `NeoFlatComponents.dpk` in the Delphi IDE (you can double-click it or use **File** > **Open**)
3. Look at the **Project Manager** pane (usually on the top right of your screen)
4. Right-click on `NeoFlatComponents.bpl`
5. Select **Install** from the context menu

<img alt="Install NeoFlat Components from Project Context Menu" src="https://github.com/user-attachments/assets/d1f6d1ac-e113-42b6-9c20-f86e75b0fb44" />

A confirmation message box should appear to indicate that the components have been successfully installed in the IDE:

<img alt="Package Installation Confirmation" src="https://github.com/user-attachments/assets/352320cf-cdbd-4b6f-a3a0-049901b9beba" />

6. Once the build is successful, **Close the IDE**. If prompted to save changes, click **Yes**

> Since version 2.0.1, the external component OMultiPanel has been integrated directly into the NeoFlat package for convenience, reducing the need for additional configuration, particularly for those unfamiliar with the Delphi environment. As OMultiPanel has not been maintained for several years, I plan to update it in the near future, although it is not my top priority. My goal is to port the component's code to a more modern Delphi version, eliminating the compilation warnings (which are currently hidden in the unit via `{$WARNINGS OFF}`) and optimizing its performance.

---

### Install Virtual TreeView Using the GetIt Package Manager

Virtual TreeView can be easily installed through the integrated **GetIt Package Manager**, eliminating the need to manually download the component's source code, compile various package parts, or adjust the library paths in the Delphi IDE. This streamlined process ensures that everything is handled automatically.

1. **Open GetIt Package Manager:** In the Delphi IDE, navigate to the top menu and select Tools > GetIt Package Manager.

<img alt="Open GetIt Package Manager" src="https://github.com/user-attachments/assets/dc974fde-02cd-434d-8d39-6b0cef121905" />

2. **Search and Install**: In the search bar at the top right of the GetIt window, type **Virtual TreeView**. Locate the Virtual TreeView package (usually provided by JAM Software) AND Click the **Install** button.

<img alt="Locate and Install Virtual Treeview" src="https://github.com/user-attachments/assets/6a4159e3-b8b5-4a4e-9c0d-f70e1b622c48" />

A license agreement will appear; click Agree All to proceed.

Delphi will automatically download, compile, and register the components. It will also handle the Library Paths for both 32-bit and 64-bit platforms automatically.

<img alt="Package Installed" src="https://github.com/user-attachments/assets/323fe5e0-f515-43d2-8196-7b8f87af7600" />

Note: Once the installation is complete, you may restart the IDE. 