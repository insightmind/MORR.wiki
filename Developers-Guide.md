# MORR developers guide

The MORR project is managed as a Visual Studio solution. The solution contains all source and resource files necessary to to compile the whole project with all components.

**Note**: While the browser Extension is also incorporated into the Visual Studio solution, it is not configured to compile automatically together with the remainder of the application. It is recommended to use **npm** (shipped with NodeJS) directly to build and manage the browser extension. For details, see section [Browser Extension](#Browser-Extension).

## Build Tools

It is recommended to use any edition of **Microsoft Visual Studio** for building the application. The community edition is available for free here: https://visualstudio.microsoft.com/

When installing **Visual Studio**, make sure to also install at least these components:

- .NET desktop development
- Desktop development with C++
- Node.js development<sup>1</sup>
- .NET Core 3.1 SDK<sup>2</sup>

1: Only required for the browser extension, can be omitted if NodeJS is already installed on the system.  
2: Can be found under _individual components_

If you already have **Visual Studio** installed, you can aquire these features by clicking _Tools->Get Tools and Features_ in the menubar.

## Building
Once **Visual Studio** is installed, building the project is simple:
- Open the solution file **MORR.sln** in Visual Studio
- In the menubar, choose the desired configuration (_debug_ or  _release_) in _x64_-mode
- In the menubar, choose _Build->Build solution_ to build everything

If you want to hook and thus record events from 32bit applications as well (recommended), these additional steps are necessary:
- Switch the platform to _x86_
- Run _Build->Build solution_ again. This will only build the missing 32bit files

## Testing
To run all tests, simply choose _Test->Run All Tests_ in the menubar.

## Creating new modules
See [Module developers guide](https://github.com/insightmind/MORR/wiki/)

# Browser Extension

The BrowserExtension, while incorporated into the Visual Studio solution of the remaining project, uses an entirely different toolset as explained in the following paragraphs.

## Requirements and first-time-setup
In order to build and test the browser extension, you need **NodeJS** and **npm** (usually comes bundled with NodeJS). You can install those standalone, or install the **NodeJS Development** component for Visual Studio.

## Aquiring the dependencies
To install all dependencies, simply run `npm install`. This command should also be run everytime the dependencies change (reflected by changes to the file _./package-lock.json_).

## Building
To build the browser extension, two commands are available:
* `npm run build` will build a release-configuration of the extension. This means all comments will be stripped from the files, and the resulting javascript-code will be minified. The target directory is _./dist_
* `npm run dbuild` will build a debug-configuration of the extension. This will preserve the code-structure and comments. Use this build to test the browserextension in your browser, as it is much easier to match the javascript code to the typescript source, should errors occur. The target directory is _./debug_

## Testing
* To run all tests, execute `npm run test`. If you want to execute a specific testsuite only, you can append the filename to the command, e.g.
`npm run test src/__tests__/Shared/BrowserEvent.tests.ts`
* To also run testcoverage, execute `npm run testcoverage`. This will print out a testcoverage report on the commandline and create an _index.html_ file in the _./coverage/lcov-report/_ directory, which can be viewed with any browser.

## Setup files
A short explanation of the most important (non-source) files:
* _jest.config.js_: Configuration of the Test-Framework (Jest)
* _package.json_: Project manifest. Configuration of build-scripts, dependencies and various metadata.
* _package-lock.json_: Auto-generated. Exact versions of each depenency to be installed when running `npm install`
* _tsconfig.json_: Typescript configuration. Mainly affects which warnings/errors should be produced when building.
* _materials/manifest.json_: Browser extension manifest. Contains metadata used by the browser for setup and display of the extension.