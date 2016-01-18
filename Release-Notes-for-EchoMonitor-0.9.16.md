## Introduction ##

EchoMonitor 0.9.16 adds some new configuration settings for administrators and changes the toolbar design in the application

## Downloading ##

<div><a href='http://estmarx.pri.ee/echomonitor/EchoMonitor_0.9.16.air'><img src='http://estmarx.pri.ee/echomonitor/download_icon.png' alt='Download' title='Download' /><img src='http://estmarx.pri.ee/echomonitor/download_text_0.9.16.png' alt='Download' title='Download' /></a></div>

## Details ##

### New feature: ###

  * **Manually setting the Ad Hoc and monitoring capture profiles.** It is now possible to manually set the capture profiles to be used for Ad Hoc captures and monitoring sessions initiated from EchoMonitor. What are capture profiles you ask? Well, capture profiles are special settings on the Echo360 capture appliance that define what and at how high quality will be captured. Capture profiles available to the capture appliances are defined in EchoSystemServer through Product Groups. Manual capture profiles can be set on two different levels – _per_ appliance or for every appliance. You can find out the capture profiles supported by a capture appliance by pressing CTRL+I in EchoMonitor. By adding `<adHocProfile>[profile name]</adHocProfile>` and/or `<monitoringProfile>[profile name]</monitoringProfile>` to the appliance definition, you will set capture profiles to be used by only this capture appliance. By setting `<defaultAdHocProfile>[profile name]</defaultAdHocProfile>` and/or `<defaultMonitoringProfile>[profile name]</defaultMonitoringProfile>` in the configuration file you will set a default capture profile for every capture appliance controlled through EchoMonitor. If a suitable capture profile setting is not defined in the configuration then EchoMonitor will set it from the defaults of the capture appliance.

### Changes: ###

  * **Toolbar in now un-docked.** This means that the toolbar can now be hidden (through configuration or with CTRL+H) without any traces and it also looks fancier :).

## Need help? ##

If you have any questions regarding EchoMonitor, then feel free to contact the author at marko.puusaar@gmail.com.