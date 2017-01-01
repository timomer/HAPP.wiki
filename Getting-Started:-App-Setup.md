It's important to note that the app has no predefined values set, you as the patient must correctly configure the system to your personal patient profile before the APS code can be run.

Let's run over the key App Settings that can be accessed by Menu > Settings...
## Acceptable BG Range
* Your target range for Blood Glucose, note that this should be tighter than your CGM alarm range to give the APS system time to adjust your Insulin Rate to fix High and Low blood sugars. 
* CGM Source - where to get your CGM data, please be sure to configure the [[source app|System-Interagtions]] correctly

## APS Settings
### _APS Mode_
* Open Loop - TBR / Extended Bolus suggestions are provided as notifications for the patient to aknowledge and action
* Closed Loop - TBR / Extended Bolus are automatically accepted by the system and sent to the connected Insulin Integration App

* APS Algorithm - current Algorithm being used, this can be changed at any time
* APS Loop Time - when APS Algorithm is run, this is helpful when in Open Loop to not overburden the patient with too many notifications. It's important to note that if there is no suggested alteration from the APS Algorithm the user will not get a notification.

### _Limits_
This allows the user to set personal limits on regards what the app can suggest
* Max Basal - Max U/hr a TBR / Extended Bolus can be set to. Note: There is also a [[hard coded limit|System-Safety-Checks-and-Limits]].
* Max Basal IOB - Max amount of non-bolus IOB OpenAPS can deliver. Note: There is also a [[hard coded limit|System-Safety-Checks-and-Limits]].

### _Patient Preferences_
* DIA - Duration of Insulin Action
* Carb Absorption Rate - Amount of Carbs digested per hour

### _Profiles_
Your 24-h Insulin Sensitivity Factor and Carbohydrate Ratio. Profile Editor details.

## Pump Settings
* Pump - Pump that you are using. Its is important to pick the correct pump so that TBR / Extended Bolus are correctly suggested based on your pump model.
* Max Bolus - Max allowed Bolus that can be delivered. Note: There is also a [[hard coded limit|System-Safety-Checks-and-Limits]].
* Pump Basal - Your 24-hour Background Basal set on your pump. Profile Editor details.

## Notifications
* Temp Basal Notification - TBR / Extended Bolus suggestions are displayed for the user to confirm. This allows the app to run in Closed Loop mode and for the user to still control if a suggestion is accepted by the system.
* Summary Notification - Display summary card with active Basal
* Debug Notification - Displays a notification with APS Result

## Integration
* See [[Integrations Page|System-Integrations]] for details

## Misc
* Precision Rounding - Round to two decimal places where applicable. Useful when working with patients that have very low insulin requirements. 
* Export \ Import - Allows Exporting and Importing of Settings. Settings are stored in 'Internal Memory' > 'Documents'. A rooted device **is not required** to access this folder. 
