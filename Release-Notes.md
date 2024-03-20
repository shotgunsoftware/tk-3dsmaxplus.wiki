Welcome to the release notes for this Engine. Below you will find an overview of all the 
changes we did for each release. We try to be as detailed as possible and include all 
bugs we have fixed, features we have added and things that may have changed. If you have
questions about a particular release, don't hesitate to contact our support team!

# v0.7.0
**2024-Mar-26**

Rebranding component for Flow Production Tracking

# v0.6.2
**2022-Mar-28**

ShotGrid branding updates.

# v0.6.1
**2021-Nov-30**

Replacing shotgunsoftware urls with Autodesk Knowledge Network and ShotGrid Developer Documentation pages.

# v0.6.0
**2021-Jul-28**

Rebranding to ShotGrid

# v0.5.11
**2020-Dec-8**

Switches from using the support email alias to pointing to the support site

# v0.5.10
**2020-Jan-23**

Fixes the software detection logic so tk-multi-launchapp running under Python 3 can launch 3ds Max.

*Details:*

This allows to launch 3ds Max from an environment running Python 3. Note that 3ds Max 2020 and previous versions do not support Python 3 themselves.

# v0.5.9
**2020-Jan-16**

Adds a deprecation message on engine startup.

*Details*:

A migration guide exists to migrate from ``tk-3dmaxplus`` to ``tk-3dsmax``. It can be found at the ``tk-3dsmax`` engine's [documentation page](https://developer.shotgunsoftware.com/tk-3dsmax).

# v0.5.8
**2019-Nov-26**

Fixes the open file on startup behaviour. Previously the provided file was just ignored.

# v0.5.7
**2019-May-10**

Changes the way in which the parent widget is gathered in the specific 2018 - 2019 versions of 3dsmax, to fix occasional errors that would occur during startup.

# v0.5.6
**2019-Mar-05**

Ups the maximum-supported version of 3ds Max. No functional changes to the engine, otherwise.

# v0.5.5
**2019-Feb-28**

Simplifies window parenting logic for modern Max versions.

*Details:*

In modern 3ds Max, we're able to get the main window via MaxPlus. In that case, we can skip the older, more complicated logic for window parenting and use the more standard approach taken by most other integrations.

# v0.5.4
**2019-Feb-07**

Minor change to ensure compatibility with 3ds Max 2019 update 3.

# v0.5.3
**2018-May-11**

Now ensures that the work folder exists when saving the scene at publish time.

# v0.5.2
**2018-Mar-06**

Adds support for 3ds Max 2019

# v0.5.1
**2017-Nov-17**

Adds session geometry plugin for publish2

# v0.5.0
**2017-Nov-08**

Now houses publish2 plugin hooks and supports template-based worklfows

# v0.4.1
**2017-Jun-29**

Minor adjustments to logging output

# v0.4.0
**2017-May-03**

Dockable panels, Plugin, Software support and dropped support for max 2015.

# v0.3.0
**2017-Feb-17**

Upgraded to better handle python ssl. Bumped major supported version. 

# v0.2.0
**2016-Sep-19**

Adds support for 3ds Max 2017 and engine-level styling.

# v0.1.16
**2016-Jun-29**

Bug fix for Qt dialog management during maxscript operations that launch modal, native dialogs.

*Details:*

It's required that we hide any open Qt dialogs during these operations, as native Max dialogs that are modal pair poorly with Qt dialogs that are active and not locked away like the rest of Max. Our logic attempted to do this, but ended up showing otherwise-hidden dialogs that shouldn't have been shown, and also had the unintended effect of triggering certain operations once per existing dialog (like merge operations from the loader app).

# v0.1.15
**2016-Apr-15**

Menu action fixes when multiple Max sessions are run at once.

*Details:*

The bug cropped up when multiple Max sessions are run concurrently. The macros attached to the menu actions changed after the second session's Shotgun menu was built (Max caches the menu layout, including the macros, to disk) and the first session would call the macro defined in the second session. Because we keyed our cache of AppCommand objects off of the Python object ID, the lookup to find the AppCommand in the first session looked for the ID of the second session and fail.

# v0.1.14
**2016-Mar-11**

Modal dialogs are no longer attached to Max's main window.

*Details:*

Modal dialogs behave properly when not explicitly attached to Max's main window via MaxPlus. When they ARE attached, however, keyboard and mouse inputs are blocked for both Max and the modal dialog. As a result, we no longer attach modal dialogs to Max's main window.

# v0.1.13
**2016-Mar-10**

Parents Qt dialogs to Max's main window.

*Details:*

As of the 2016 SP1 release, Max can have Qt widgets parented to its main window. The Maxplus engine will now attempt to do so for any version of Max of that release or newer.

# v0.1.12
**2016-Feb-23**

Use string instead of float for version logging

# v0.1.11
**2016-Feb-22**

hotfix for metrics logging typo

# v0.1.10
**2016-Feb-18**

Adds a call to log a user metric for the DCC version

# v0.1.9
**2015-Dec-3**

Logging using `engine.log_*` is no longer blocking.

*Details:*

A deadlock would occur when a background thread was logging through the engine's `log` methods while the main thread was waiting for the background thread to complete.

**Note that this fix requires Core API 0.16.35.**

# v0.1.8
Update 3ds Max version compatibility to include 2016

# v0.1.7
Fixed debug logging and SSL fix

*Details:*

- Enabling debug logging would cause 3ds Max to hang - this has now been fixed.
- The previous fix for the Python SSL slowdown bug wasn't being applied correctly - this has now been fixed.


# v0.1.6
Fix 3ds Max when merging objects

*Details:*

Fixes crashing issues relating to qt dialogs and max modal.


# v0.1.5
Documentation update

# v0.1.4
Fix favorite menu handling

*Details:*

Fix an exception that stopped the engine from being created with favorite menus.


# v0.1.3
Small fix for menus

*Details:*

Changes default behavior for menus by making them active in case the engine hasn't started properly.


# v0.1.2
Added exception guard in modals

*Details:*

Added guard to restore menu in case of exception thrown in modal dialogs.


# v0.1.1
Fix crash with modal dialogs

*Details:*

Fixes a crash when trying to use the shotgun menu while a modal dialog is opened.


# v0.1.0
#23021: 3DS Max Engine w/MaxPlus

*Details:*

Updated engine to work with MaxPlus instead of Blur's python distribution for 3ds max, thus removing the dependency.





































