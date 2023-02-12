## Download as Zip
1. Navigate to the [release page](https://github.com/lucoiso/UEElementusModules/releases) and download the .zip file of the most recent version.
2. After the download complete, go to your project's directory and check if there's a folder named "Plugins". Create if doesn't exists.
3. Inside the 'Plugins' directory, create a new folder 'ElementusModules'.
4. Unzip the (.zip) content inside the new directory 'ElementusModules'.
5. Go to your project's root directory, right click the .uproject file and select: Generate Visual Studio Project Files.
6. Open the generated .sln file and compile your project.
7. Open your project and let's dev! :)

## Cloning: As submodule
As this repository containg only plugins, the ideal is to use as a submodule in your project.

Run these commands to add this plugin as a submodule:
```
git submodule add -b main https://github.com/lucoiso/UEElementusModules.git Plugins/UEElementusModules
git submodule update --init --recursive
```

## Cloning: As repository
Run these commands inside your project's Plugins directory

```
git clone https://github.com/lucoiso/UEElementusModules.git
cd UEElementusModules
git submodule update --init --recursive
```
