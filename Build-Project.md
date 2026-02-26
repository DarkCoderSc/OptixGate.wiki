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

## Build Server and Client (GUI)

### Definitions

The public version of Optix consists of two distinct applications, each available in two different flavors. These applications are designed to work together, allowing communication and control between a client and server. Here’s an in-depth look at each component:

#### Optix Server

<img alt="Optix Server Main Window" src="https://github.com/user-attachments/assets/62f725ed-9167-4a1c-bccf-2fc14bc219f9" />

Optix Server is the core component that enables you to access and manage remote machines. It acts as the central control hub, providing administrators with the ability to manage multiple client devices remotely. This is the "command and control" part of the system, responsible for initiating and handling connections to the client applications.

#### Optix Client

<img alt="Optix Client Main Window" src="https://github.com/user-attachments/assets/3c5d91d9-54c8-4381-aef8-8e8daebe347b" />

Optix Client is the counterpart to Optix Server. It is the application that receives control commands from the server, allowing remote management and interaction with the machine. The client securely* connects to an Optix Server, and **it is crucial that both the client and server are running the same version to ensure compatibility and proper communication**.

#### Flavors of Optix: With or Without OpenSSL Support

Optix comes in two versions, allowing you to decide whether or not to include OpenSSL support.

* **With OpenSSL Support:** This version provides full encryption and mutual authentication between the Optix Client and Optix Server. It ensures secure communication by encrypting network traffic, preventing it from being exposed to potential eavesdropping or tampering by malicious actors. This is the recommended version for most use cases, especially in production environments, as it guarantees the integrity and confidentiality of your data.
* **Without OpenSSL Support:** This version does not include OpenSSL, meaning that network traffic is transmitted in clear text (no encryption). Additionally, mutual authentication between the client and server is not supported. This leaves the connection vulnerable to attacks such as server takeover or man-in-the-middle (MITM), where a malicious actor could intercept, modify, or eavesdrop on the communication.

Optix without OpenSSL support is primarily intended for use in isolated lab environments where encryption and authentication is not a concern. It is useful if you need a 100% standalone client application and do not want to distribute or rely on external OpenSSL DLLs. 

It is important to note that Optix Server with OpenSSL support cannot work with Optix Client without OpenSSL support, and vice versa. 

### Building Optix from Delphi IDE

The Optix project consists of two flavors (with and without OpenSSL support) and is organized into **Delphi Project Group files**. These files are used to manage and compile the entire project correctly, so it is important not to open individual Delphi project files directly.

#### Opening the Project Group Files

To open the project, locate the corresponding **Project Group** file (Client or Server) and open it in Delphi. The files are named with the `.groupproj` extension and can be opened either by double-clicking the file or through the Delphi IDE. 

**Optix Server**: The project group file for the server is located in `PROJECT_ROOT\Server\OptixGateGroup.groupproj`.

<img alt="Optix Server Project Group" src="https://github.com/user-attachments/assets/b5d083f7-3eab-4f03-8231-d4a22be15d97" />

---

**Optix Client**: The project group file for the client is located in `PROJECT_ROOT\Client GUI\Client_GUIGroup.groupproj`.

<img alt="Optix Client Project Group" src="https://github.com/user-attachments/assets/ac4cbee5-8024-45d3-ae8e-edce1bcb4a86" />

When you open the project group file (Server or Client) in Delphi, you will see multiple project configurations. Each configuration has a flavor that is suffixed with `_OpenSSL`, indicating it is compiled with OpenSSL support.

Example for Server: 
<p align="center">
<img width="40%" alt="Optix Gate Server Flavors" src="https://github.com/user-attachments/assets/fd3b8e41-711c-4151-bab9-19ed003507a1" />
</p>

##### Choosing the Target Platform (32-bit or 64-bit)

For each project flavor (Optix Server or Optix Client), you can choose to compile the version for either the **Windows 64-bit** or **Windows 32-bit** platform. The default platform is typically Windows 64-bit, but if you need to compile for 32-bit, here's how to do it:

1. In Delphi IDE, go to the **Project Manager** pane.
2. Locate **Target Platforms** and expand it by clicking on the small arrow next to it.
3. Double-click on the platform you wish to activate (either **Windows 32-bit** or **Windows 64-bit**). The active platform will be displayed in bold.

<p align="center">
<img width="40%" alt="Change Protect Architecture" src="https://github.com/user-attachments/assets/c79c21b4-07a4-4648-9ae8-c53f5d824ae8" />
</p>

To build the entire Optix project (whether Server or Client), the easiest way is to use the **Build All Projects** option. In Delphi IDE, go to the main menu and select **Project > Build All Projects**.

Example for Server:
<img alt="Build All" src="https://github.com/user-attachments/assets/adde0b38-71d8-4ad8-bc4b-32d3d3861583" />

Delphi will compile all the projects in the group, including both flavors (OpenSSL and NoSSL), and output the binaries to the respective folders.

The compiled binaries will be placed in the following directories based on the target platform:

- **For 64-bit Windows**
  - **Optix Server with OpenSSL** : `PROJECT_ROOT\Server\bins\OpenSSL\Win64\Release\` 
  - **Optix Client with OpenSSL** : `PROJECT_ROOT\Client GUI\bins\OpenSSL\Win64\Release\`
  - **Optix Server NoSSL** : `PROJECT_ROOT\Server\bins\NoSSL\Win64\Release\` 
  - **Optix Client NoSSL** : `PROJECT_ROOT\Client GUI\bins\NoSSL\Win64\Release\`

- **For 32-bit Windows**
  - **Optix Server with OpenSSL** : `PROJECT_ROOT\Server\bins\OpenSSL\Win32\Release\` 
  - **Optix Client with OpenSSL** : `PROJECT_ROOT\Client GUI\bins\OpenSSL\Win32\Release\`
  - **Optix Server NoSSL** : `PROJECT_ROOT\Server\bins\NoSSL\Win32\Release\` 
  - **Optix Client NoSSL** : `PROJECT_ROOT\Client GUI\bins\NoSSL\Win32\Release\`

#### Handling OpenSSL DLLs

For the Optix version compiled with OpenSSL support, you must include the corresponding OpenSSL DLLs in the same directory as the compiled binaries. These DLLs are required for the application to function properly when using OpenSSL for secure communication.

- For **32-bit Optix**: Copy the OpenSSL DLLs from `PROJECT_ROOT\Libraries\OpenSSL\x32\` to the `Win32\Release\` folder where the Optix binaries are located.
- For **64-bit Optix**: Copy the OpenSSL DLLs from `PROJECT_ROOT\Libraries\OpenSSL\x64\` to the `Win64\Release\` folder.

Ensure the correct DLLs are placed in the correct location for the respective platform (32-bit or 64-bit). Without these DLLs, the application will not be able to launch properly.

Example for Server with OpenSSL support:
<img alt="Compiled Binaries for Server (OpenSSL)" src="https://github.com/user-attachments/assets/3bf4495b-c0f4-4b0e-b7e5-1cb00b448ac1" />

---

# Automated Process

For those with a professional license of Delphi (minimum Delphi version matching the latest Community Edition up to the latest available professional version), you can use the [`Dist.bat`](https://github.com/DarkCoderSc/OptixGate/blob/main/dist.bat) script to build both the **Server** and **Client** in all available flavors. This includes:

- **OpenSSL** and **NoSSL** versions
- **32-bit** and **64-bit** versions

The script also ensures that the correct file structure is created by placing the appropriate OpenSSL library files in the correct location for each architecture. **As a result, both the Server and the Client will be ready for use**.

All output files are placed in the **`Dist`** folder, located at the root of the project.

## Important Note

One manual step is required:

- Before running the [`Dist.bat`](https://github.com/DarkCoderSc/OptixGate/blob/main/dist.bat) script, ensure that **Virtual Treeview** is manually installed via the Delphi IDE **GetIt Package Manager** (See [Install Virtual TreeView Using the GetIt Package Manager](#install-virtual-treeview-using-the-getit-package-manager)). 

Normally, this step would be done automatically by the `Dist` script, but there is a known bug in the command-line version of **GetIt** that prevents the installation of Virtual Treeview via the command-line tool. You must install it manually before proceeding with the build process.