# Knowledge:

PSE Page: [PSE WS19/20](https://pp.ipd.kit.edu/lehre/WS201920/pse/)

# Technology guide

## Git and GitLab

In our project, we use Git as our tool for version control. 
GitLab provides us these tools as a remote service.

### Git and our Git-flow

Git allows us to work in a team more efficiently and without the risk of losing data or interfering with other teammates. If you need a basic introduction to Git and its features, please refer to https://www.atlassian.com/git

A Git-flow describes when and how to create a new branch or open a merge request. In our case, we use the default description of git-flow.
We use a `master` branch for our final product or milestones for release. Our `development` branch contains the most current developments, which are already or nearly complete.
For the main development we use, so-called `feature` branches. In those branches, we are allowed to commit our changes directly. If we want to include those changes in our development cycle, we open a merge request.

You can learn more about git-flow at
https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow

### GitLab
GitLab is our go-to tool for issue tracking and version control via Git.
In this paragraph, we will take a look at some of the useful and important features in GitLab.

#### Referencing Merge Request or Issues
In GitLab you may reference a merge request or an issue by just adding the following text to a Markdown description.
To reference a merge request just use e.g. `!23`. This references the Merge Request associated with ID 23.
To reference an Issue, use `#23` in the same way. If you add a reference to an issue to the description of a merge request, it will automatically close the issue on a successful merge.

#### Ticketing System
All our issues reside in GitLab. You can see them by tapping the Issue tab on the left panel. Each issue and merge request is associated with a milestone for instance `Functional Specification Document`.
We can also assign an issue or merge request to one or more persons.

This helps us organize each phase of our project. You even get an overview of a milestone in the Milestone tab.

If you want to learn more about all GitLab features you can skim through their extensive documentation:
https://docs.gitlab.com/ee/README.html.


## Visual Studio

[Download and install Visual Studio 2019 Community](https://visualstudio.microsoft.com/). During the installation process make sure to enable the .NET desktop development workload.
You may want to additonally install [Jetbrains' Resharper extension](https://www.jetbrains.com/resharper/).

### Creating a simple console app

Launch Visual Studio. You should be prompted with a screen asking you which project you wish to launch. Click on "Create a new project". Alternatively, if said screen does not come up during launch you may head to "File -> New -> Project" to bring up the same dialog.
In this dialog select "Language: C#" and "Project Type: Console", or search for "Console App (.NET Core)". Hit next, enter a project name, select a location and optionally enter a solution name.  
_(Visual Studio organizes projects in solution. A solution may contain one or more projects which may use different languages and target different platforms. Think of solutions like workspaces in Eclipse)._  
You should be greeted with a default "Hello World"-Application. You can use "F5" to build and run the application.

### Useful things to know

Visual Studio allows you to arrange the windows making up your workspace by dragging them out. The most important windows are the solution explorer and the documents you are working on.

IntelliSense warnings/errors will show up through squiggly lines in your source code. You can view the suggested fix by placing your cursor within the underlined word and clicking on the lightbulb on the left side or hitting "Alt+Enter". Resharper's suggestions should also show up there.

Resharper should allow you to reformat your code using "Ctrl+Alt+Enter".  
(I will set up shared .editorconfig and Resharper configurations files for a consistent code style at some point in the future, for now the default values should work just fine)

## C#

There are a lot of tutorials for C# development out there. Microsoft has an [official guide](https://docs.microsoft.com/en-us/dotnet/csharp/), and there are other (potentially) [useful tutorials out there](https://csharp.net-tutorials.com/getting-started/introduction/).  
If you prefer learning from actual examples, you may want to skip reading those tutorials and instead skim over my list of the most important aspects to understand about C# and then just look at some examples.

### Terminology

#### Assembly

An assembly in C# is analogous to .jar in Java.

### LINQ

LINQ is a set of extension methods for manipulating (lists of) data. [This seems like a useful tutorial](https://www.tutorialsteacher.com/linq/what-is-linq), understanding the "Where" and "Select" Query operators should already give you a decent understanding of how the API works.  
We may want to build our Core infrastructure using a similar syntax to that of LINQ.

### Properties

Unlike Java, C# offers an integrated way of exposing class member variables through the use of properties. You can learn more about them [here](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/properties).

### P/Invoke, unsafe, pointers

A large part of our application will consist of calling into Win32 APIs to get data - e.g. hooking mouse devices, keyboard input, foreground window and window focusing events etc.  
These methods are provided by the kernel, specifically "user32.dll", as a C API - which we therefore cannot call directly. There are multiple ways to work around this, the easiest (and the one I would recommend) is [P/Invoke](https://docs.microsoft.com/en-us/dotnet/standard/native-interop/pinvoke).

If you are interested in further technical details, you may want to look into ["unsafe"](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/unsafe) and ["type marshaling"](https://docs.microsoft.com/en-us/dotnet/standard/native-interop/type-marshaling), though that should not be necessary to use P/Invoke.

### Asynchronous programming

If you already feel comfortable with C#, you may want to look into [asynchronous programming](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/async/), however, this should not currently be a priority.

## Other technologies

### Dependency Injection / MEF

Building modular applications will probably require heavy use of Dependency Injection. The Managed Extensibility Framework allows us to import types from assemblies from a file path and inject them based on the interface they implement.

Some samples: [here](https://www.codeproject.com/Articles/5162604/Using-Managed-Extensibility-Framework-to-Build-a-M), [here (MEF 1, but should still explain it)](https://www.codeproject.com/Articles/376033/From-Zero-to-Proficient-with-MEF).  
**IMPORTANT: If you are researching this, pay attention to the version of MEF used. MEF 1 is only supported in .NET Framework, not .NET Core, which is what we are using. Instead you want to look for MEF 2 or MEF in .NET Core**

There are other Dependency Injection libraries/containers out there which take different approaches. We may want to evaluate them as well as look into the possibility of not using a library at all.

### WPF

WPF has a notoriously steep learning curve. Because our project does not seem to require extensive user interface work, I would recommend not bothering with WPF for now. If you are still interested, I would recommend reading [this tutorial](https://wpf-tutorial.com/about-wpf/what-is-wpf/) and looking at some examples.

# Examples

* [The screen capture example I showed](https://github.com/microsoft/Windows.UI.Composition-Win32-Samples/tree/master/dotnet/WPF/ScreenCapture)
* [Combining screen capture with video transcoding](https://github.com/robmikh/SimpleRecorder) (the Windows.Media.Transcoding API should also allow us to inject our custom metadata, but I am still working out how to do that)
* [Hooking mouse events](https://blogs.msdn.microsoft.com/toub/2006/05/03/low-level-mouse-hook-in-c/)
* [Hooking mouse and keyboard events](https://github.com/rvknth043/Global-Low-Level-Key-Board-And-Mouse-Hook)
* [Detect foreground window change](https://gist.github.com/fjl/4080259)
* [Clipboard data](https://stackoverflow.com/questions/621577/clipboard-event-c-sharp)
* [Hooking window size changes/Hooking window procedure](https://stackoverflow.com/questions/2880160/listening-to-another-window-resize-events-in-c-sharp)
* [Tray application](https://www.thomasclaudiushuber.com/2015/08/22/creating-a-background-application-with-wpf/) (I would recommend a different approach - [like this](https://mcguirev10.com/2019/01/27/system-tray-icons-wpf-net-core-preview.html), which uses [this](http://www.hardcodet.net/wpf-notifyicon))