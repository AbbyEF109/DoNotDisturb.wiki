Welcome to the DoNotDisturb wiki!

## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### App Design

#### Objective
An app where when you set an alarm, the phone silences itself until the alarm goes off; like Do Not Disturb that comes with Android and Apple phones, but tied to a single alarm you set once when you need it instead of the same time each day. Also means no worries about having to change your phone's Do Not Disturb settings, or worry about changing them back.

#### Audience
Everyone who wants to make sure they get their rest, but doesn't want to worry about forgetting to unmute their phone or take off Airplane Mode.

#### Experience
As a normal user, I want the phone to unmute itself when my alarms goes off, so I don't have to worry about forgetting to unmute my phone or take it off Airplane Mode. It's similar to and is meant to coexist with the Do Not Disturb that comes on iPhones and Android devices, tied to a single non-repeating alarm that the user sets instead of at the same time every day.

[Back to top ^](#)

---

### Technical

#### Screens
* Save Alarm screen, Alarm Set/Running screen, Phone Unlocked/Alarm going off popup, About/Credits

#### External services
* None

#### Views, View Controllers, and other Classes
* Views
  * Title bar with icon for all pages, Text views, Image views, connected to one ViewController

* View Controllers
  * One
* Other Classes
  * Alarm class; UILocalNotification instance for popup; import AVSystemController, AudioToolbox (possibly, if can find in Swift not Objective C and if needed - if so, AudioToolbox.AudioServices, AudioToolbox.framework), AVFoundation, RealmSwift, UILocalNotification

#### Data models
 * Realm
    * Alarm Class
        * alarmTime
        * alarmSet
        * alarmTone


[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planning your app_
* [goals for the week]

#### Week 2
_finishing a usable build_
* [goals for the week, should be finishing a usable app]

#### Week 3
* [goals for the week]

#### Week 4
* [goals for the week, should be finishing all core features]

#### Week 5
_starting the polish_
* [goals for the week]

#### Week 6
_submitting to the App Store_
* [goals for the week, should be finishing the polish -- demo day on Saturday!]

[Back to top ^](#)