# The Saftey Object
The [Saftey Object](https://github.com/timomer/HAPP/blob/master/app/src/main/java/com/hypodiabetic/happ/Objects/Safety.java) is responsible for managing checks and limits. With any limit, the most restrictive wins.

## User set Limits
Per user limits that can be set in Settings.

### _user_max_bolus_
* User set max bolus

### _max_basal_
* User set Max value a Temp Basal can be set to.

### _max_iob_                       
* maximum amount of non-bolus IOB OpenAPS will ever deliver


## Hardcoded Limits
Limits set in Code that cannot be changed. 

### _Max Basal_
* 3 * max_daily_basal - No more than 3x the highest rate set in the users 24-Hour Basal Profile **OR**
* 4 * current_basal - No more than 4x the current Default Basal 

### _HARDCODED_MAX_BOLUS_
* Bolus limited to a max of 15u

### _BOLUS_MAX_AGE_IN_MINS_
* Any Bolus older than 5mins will not be sent to Insulin Integration App

# Misc Limits
## _UserPrefs_
The [UserPrefs](https://github.com/timomer/HAPP/blob/master/app/src/main/java/com/hypodiabetic/happ/UserPrefs.java) file holds hard coded per user limits that can only be changed by manually compiling the app yourself.
* `BOLUS_ALLOWED` - If True, HAPP will allow sending Bolus requests to Insulin Integration App. Default: False
* `APS_TEST_BUTTON` - If True, Shows the Test button on APS Dash, used for debugging
