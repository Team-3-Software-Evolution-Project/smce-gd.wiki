### WARNING: SMCE has not been tested on Windows < 10

## Step 0: Get a package manager

We recommend using Chocolatey to install the dependencies. [Click on this sentence to find the installation guides; the most suitable one is likely "Basic Chocolatey Install".](https://community.chocolatey.org/courses/installation/installing?method=installing-chocolatey)

_Note: To open an administrative PowerShell, Click Start, type "PowerShell", right-click "Windows PowerShell", and then click "Run as administrator"._

## Step 1: Install dependencies

Then, in an administrative PowerShell window, invoke:
```
choco install cmake -y --installargs 'ADD_CMAKE_TO_PATH=System'
choco install arduino-cli openssl -y
choco install visualstudio2019buildtools -y --package-parameters "--add Microsoft.VisualStudio.Workload.VCTools --includeRecommended --passive --locale en-US"
```

## Step 2: Install SMCE-Godot

Once done, go on our [releases page](https://github.com/ItJustWorksTM/smce-gd/releases), and download the latest `.msi` installer. Run it, disregarding SmartScreen security warning (see [this picture](https://openmindsoftware.org/wp-content/uploads/smartscreen-1024x484.png) if you do not know how to ignore SmartScreen once).

## Step 3: Contemplate success

You should now find the "SMCE-Godot" app in your start menu.
