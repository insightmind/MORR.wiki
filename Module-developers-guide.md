# MORR module developers guide

## Creating the project

To create a module project, follow these steps:
- Open the MORR solution in **Microsoft Visual Studio**
- Right-click the _Modules_ folder and choose _Add->New Project..._
- In the template-selection, select **WPF Library (.NET Core)**. If this is not available, make sure you installed the **.NET Core SDK**.
- In the next window, choose a name for your module. Make sure to set the _application/modules_ folder as your project's root directory and click _Create_.

## Implementing the module

To allow a module to be correctly initialized and used by the MORR application, only a few functions need to be implemented by your module.

Suppose you wanted to create a module names **MyModule**, having only one producer called **MyProducer**, generating events of type **MyEvent**. Create a new sourcefile and add a class like this:

```
namespace MORR.Modules.My {
    public class MyModule : IModule
    {
        //producers must be managed via MEF to allow the application core to retrieve their events
        [Import] private MyProducer myProducer;
        private bool isActive;
        public bool IsActive
        {
            get => isActive;
            set
            {
                isActive = value;
                if (value)
                {
                    //module activation logic

                    //StartCapture and StopCapture function names are not enforced, but are convention
                    myProducer.StartCapture();
                }
                else
                {
                    //module deactivation logic

                    myProducer.StopCapture();
                    //you can also close the producer in the producer implementation itself instead if you prefer
                    myProducer.Close();
                }
            }
        }
        public static Guid Identifier { get; } = new Guid("00000000-0000-0000-0000-000000000000"); //enter a unique ID here

        void Initialize(bool isEnabled) {
            /**
            * Your initializing logic.
            * If isEnabled is false, you might usually choose to do nothing here
            */

            //the following logic needs to be present in every implementation
            //and must be called for every producer
            if (isEnabled)
            {
                myProducer.Open();
            }
            else
            {
                myProducer.Close();
            }
        }
    }
}
```

You can of course split up the methods as you see fit. For the setter-logic of `IsActive`, `MORR.Shared.Utility.Utility` provides a function `SetAndDispatch` which can be used for the purpose of having cleaner code, which might look like this instead:
```
public bool IsActive
{
    get => isActive;
    //Start and Stop are (private) functions handling the value=true and value=false cases respectively.
    set => Utility.SetAndDispatch(ref isActive, value, Start, Stop);
}
```

For simple modules where the producer handles everything except initialization, the above implementation is already sufficient.

## Implementing the event
Events are (usually very simple) classes encapsulating appropriate data. For our current purpose, this example implementation will suffice:

```
namespace MORR.Modules.My.Events
{
    public class MyEvent : Event
    {
        //some arbitrary data
        public string MyData;
    }
}
```

## Implementing a producer

As the module does not have the ability to provide events by itself, we will now add a simple producer which can enqueue events to be retrieved and processed by MORR. For this purpose, create a new class like this

```
namespace MORR.Modules.My.Producers
{
    public class MyProducer : DefaultEventQueue<MyEvent>
    {
        public void StartCapture()
        {
            //your logic when recording process is started
        }

        public void StopCapture()
        {
            //your logic when recording process is stopped
        }

        //an example function which enqueues a new event
        public void MyFunction()
        {
            var e = new MyEvent();
            //you might want to set the module identifier in the event's constructor instead as it is constant
            e.IssuingModule = MyModule.Identifier;
            e.MyData = "I am an event recorded by MyModule";
            Enqueue(e); //make the event available to the encoders
        }
    }
}
```

Note that you might not even need the `StartCapture` and `StopCapture` functions depending on how your module works. Their presence is not enforced by the interface and you may name them as you wish. However, above names have been chosen as convention for the default modules and it is thus advisable to keep it this way.

You might be wondering how `MyFunction` will ever get called in the above case. Simply put: In above implementation, never. You have to remember that MORR's job is to capture different events across the system, so event-generation will usually be callback driven. You could for example hook a certain windows-message in your `StartCapture` routine and pass `MyFunction` as a callback<sup>1</sup>, or create a timer which will periodically invoke it. Due to this, event-generation will and must always happen asynchronously. Take special care that your `StartCapture` function does not block.

1: Actually, such callbacks need to accept specific parameters, but you get the idea.

## Implementing a configuration *(optional)*

For certain modules you might want to allow additional configuration values. To allow these to be entered and parsed together with the remaining application configuration (default: **morr.config**), you can create an additional configuration class like this:

```
namespace MORR.Modules.My
{
    public class MyConfiguration : IConfiguration
    {
        //an arbitrary set of configuration values
        public int MyConfigurationValue;

        //implementation of the IConfiguration interface
        public void Parse(RawConfiguration configuration)
        {
            var element = JsonDocument.Parse(configuration.RawValue).RootElement;
            try
            {
                MyConfigurationValue = element.GetProperty(nameof(MyConfigurationValue)).GetInt32();
            }
            catch (KeyNotFoundException)
            {
                throw new InvalidConfigurationException(
                    "Failed to parse MyConfigurationValue");
            }
        }
    }
}
```

Your configuration needs to implement the `Parse` function which accepts a `RawConfiguration` (simply wraps a string) as parameter. The implementation should (try to) parse its `RawValue` and set its own member values accordingly, which you can then make available to your module to use them as you wish. You can of course implement the Json-parsing differently if you so prefer.