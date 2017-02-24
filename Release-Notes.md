Welcome to the release notes for this Engine. Below you will find an overview of all the 
changes we did for each release. We try to be as detailed as possible and include all 
bugs we have fixed, features we have added and things that may have changed. If you have
questions about a particular release, don't hesitate to contact our support team! 

# v1.0.9
**2017-Feb-23**

Simplifies context setting in post app init, and rebuilds the plugin with a version to match that of the released app.

# v1.0.8
**2017-Feb-22**

Fix for how the context is determined after a restart of the CEP extension.

# v1.0.7
**2017-Feb-21**

Adds a getter method to the Adobe bridge class for getting the active document path.

*Details:*

This helps resolve the issue surrounding attempted lookups of active document paths when the active document is "new" and has not been saved. The new getter properly handles that situation and returns None, rather than raising a RuntimeError and causing nasty log messages to be printed.

# v1.0.6
**2017-Feb-20**

QA fixes for console polish

# v1.0.5
**2017-Feb-16**

Engine startup active document fix and context header polish

# v1.0.4
**2017-Feb-16**

Panel console polish

# v1.0.3
**2017-Feb-07**

Corrects the path delimiter used when adding to PYTHONPATH from javascript.

# v1.0.2
**2017-Feb-06**

Reduces lag in py console and uses rpc when logging from py to js

# v1.0.1
**2017-Jan-31**

Clickable command rows and minor polish.

# v1.0.0
**2017-Jan-30**

Passed QA and ready for release!

# v0.0.1
**2017-Jan-20**

First release candidate for the tk-photoshopcc engine!








