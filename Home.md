Hi there!

This wiki will provide examples to demonstrate the use of Notiffy. In most cases, your IDE will help you.

# General scheme

- The scheme is based on the [FreeDesktop Notifications spec](https://specifications.freedesktop.org/notification/latest-single/). If you're familiar with it, just know the assumption below.
- Conceptually, notifications can have 3 states: active (shown on popup), closed (not shown as a popup but still live within the notification panel), and deleted (completely forgotten). _The FreeDesktop spec does not have a closed-but-not-deleted state_.
- Your mod can send a notification, then either
  - Forget about it, if the notification does not have (clickable) actions
  - Store its ID to act on it later, if it has actions and/or you care about it being closed/deleted

# Setup

- Download Notiffy's latest package [on Thunderstore](https://thunderstore.io/c/ultrakill/p/end_4/Notiffy/) or from [the releases](https://github.com/end-4/ultrakill-notiffy/releases)
- Copy the DLL and the XML files in `plugins/Notiffy` to somewhere convenient and reference the DLL in your project (the XML file is for comments in IDE suggestions)

# Usage examples

## Basic

This will send a single notification with the specified summary (title) and body text. `Notiffy.API` is the namespace, `NotificationSystem` is the singleton class that acts as the interface between your mod and Notiffy. `NotifySend` is a convenience wrapper for sending a `Notification` object in the `Notiffy.API`. _This exists to save you some annoyance when dealing with urgency levels and actions later_.

```csharp
Notiffy.API.NotificationSystem.NotifySend("Notification title", "Some body text. This is typically the main content of the message");
```

<img alt="image" src="https://github.com/user-attachments/assets/f465ade3-41a9-40a5-a1fd-2c950c087a1f" />

## Adding an icon

In the above example you should see a simple message icon. But you can customize it! You can specify a path with the `iconFilePath` argument or a Sprite with the `iconSprite` argument, like this:

```csharp
using System.IO;
using Notiffy.API;

// ... Somewhere in your code

string workingPath = Assembly.GetExecutingAssembly().Location;
string workingDir = Path.GetDirectoryName(workingPath);
string iconPath = Path.Combine(workingDir, "icon.png");

NotificationSystem.NotifySend("Test notification", "<- With an icon!!", iconFilePath: iconPath);

// Or alternatively, you can also pass a sprite to the iconSprite argument
Sprite mySprite = Notiffy.Utils.Img2Sprite.LoadNewSprite(iconPath); // Replace this with your whatever way of loading a sprite
NotificationSystem.NotifySend("Another test notification", "<- Again, with an icon", iconSprite: mySprite);
```

<img alt="image" src="https://github.com/user-attachments/assets/54662643-e144-44de-a2eb-77d4a70f3254" />


## Actions

You can allow users to make simple choices with actions. The example below declares a function to ask a simple question and logs an identifier of the user choice to the console.

Looks a bit long, but basically
- Hook/unhook: (un)register the listening
- `On*`: Stuff that run when the notification is interacted with
- `SendAndListen`: declares notification buttons, sends the notification, and register the listening

```csharp
using System.IO;
using Notiffy.API;
using System.Collections.Generic;

// ... Somewhere in a class
uint notificationId;
void Hook() {
    NotificationSystem.ActionInvoked += OnActionInvoked;
    NotificationSystem.NotificationDeleted += OnNotificationDeleted;
}
void Unhook() {
    NotificationSystem.ActionInvoked -= OnActionInvoked;
    NotificationSystem.NotificationDeleted -= OnNotificationDeleted;
}
void OnActionInvoked(uint id, string actionIdentifier) { // Define the action handling
    if (id == notificationId) {
        BepInEx.Logging.Logger.LogInfo($"Action selected: {actionIdentifier}");
        Unhook();
    }
}
void OnNotificationDeleted(uint id) {
    if (id == notificationId) {
        BepInEx.Logging.Logger.LogInfo($"Notification deleted");
        Unhook();
    }
}
void SendAndListen() {
    Dictionary<string, string> actions = new Dictionary<string, string>() {
        { "changelog", "View changelog" },
        { "ignore", "Thank you!" },
        { "remind", "Remind me later" },
    };
    notificationId = NotificationSystem.NotifySend("MyMod updated!", "We added some cool stuff", actions: actions);
    Hook();
}

// Then call SendAndListen() in your code!
```
<img alt="image" src="https://github.com/user-attachments/assets/8c3ac132-ffd0-40df-b4ef-5ead806ef8da" />

## More stuff

The above examples shows most things you'll ever need. You can explore the other arguments provided by NotifySend by seeing suggestions in your IDE. Most arguments are similar to the flags of the [`notify-send`](https://man.archlinux.org/man/notify-send.1.en) utility on Linux.

As an alternative to `NotifySend`, You can also manually create and send a `Notification` object like below. Note how Actions is a flattened list of string pairs; this is the annoying part of the FreeDesktop spec mentioned earlier.

```csharp
using Notiffy.API;

Notification myNotif = new Notification {
    Summary = "Backup to FourDrive",
    Body = "Keep your files safe from attacks",
    Actions = ["yes", "Set up", "no", "Maybe later"],
};
uint id = NotificationSystem.Notify(myNotif);
```

## Tips

- You can use Unity [rich text](https://docs.unity3d.com/Packages/com.unity.textmeshpro@4.0/manual/RichText.html) in your notifications