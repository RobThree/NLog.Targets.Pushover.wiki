Sends log messages by email using Pushover service.

##Configuration Syntax
```xml
<targets>
  target name="pushover" xsi:type="Pushover" layout="${logger}::${message}"
            subject="Message from NLog on ${machinename}"
            encoding="utf8"
            applicationKey="azGDORePK8gMaC0QOYAMyEEuzJnyUi"
            userOrGroupName="gznej3rKEVAvPUxu9vvNnqpmZpokzF"
            deviceName="droid2"
            baseUri="https://api.pushover.net/"
            layout="${message}${newline}"
            suplementaryURL="http://google.com"
            suplementaryURLTitle="Test"
            html="false"
            useDefaultPriorityRules="true">
      <priority-rule condition="level == LogLevel.Info"
                     deviceName="apple3"
                     priority="High"
                     sound="Echo"
                     subject="Infomessage from NLog on ${machinename}"
                     suplementaryURL="http://example.com"
                     suplementaryURLTitle="Foo bar"
                     userOrGroupName="uQiRzpo4DXghDmr9QzzfQu27cmVRsG" />
      <priority-rule condition="level == LogLevel.Fatal"
                     priority="Emergency"
                     sound="Echo"
                     suplementaryURL="http://emergency.com"
                     suplementaryURLTitle="Emergency link"
                     retryIntervalSeconds="99"
                     retryPeriodSeconds="666"
                     retryCallbackURL="http://callback.org"
                     subject="PANIC!!" />
</targets>
```
##Parameters
###General Options
* _name_ - Name of the target.

* _encoding_ - Encoding to be used for sending message. Default: `utf8`

* _applicationKey_ - **Required** Pushover application key

* _baseUri_ - Base URI to use for Pushover service. Default: `https://api.pushover.net/`

###Message Options

* _subject_ - Message subject. Default: `Message from NLog on ${machinename}`

* _userOrGroupName_ - **Required** User or Group name

* _deviceName_ - Device name (optional)

* _layout_ - Message body (repeated for each log message sent in one message). Default: `${message}${newline}` 

* _suplementaryUrl_ - Supplementary URL

* _suplementaryUrlTitle_ - Supplementary URL Title

* _html_ - Indicates whether to send message as HTML instead of plain text. (`false|true`) Default: `false`

* _useDefaultPriorityRules_ - Whether to use default priority rules. (`false|true`) Default: `true`

##Remarks
You can also specify priority rules using the `priority-rule` element inside a `target`

* _deviceName_ - Device name (optional)

* _priority_ - Pushover priority

* _retryIntervalSeconds_ - **Emergency Priority messages only!** Number of seconds between retries

* _retryPeriodSeconds_ - **Emergency Priority messages only!** Number of seconds to keep (re)trying/sending messages

* _retryCallbackURL_ - **Emergency Priority messages only!** URL that will be used by Pushover as callback upon user acknowledgement

* _sound_ - Pushover sound to use

* _subject_ - Message subject

* _suplementaryUrl_ - Supplementary URL

* _suplementaryUrlTitle_ - Supplementary URL Title

* _userOrGroupName_ - User or Group name

Values 'conflicting' with the `target` will override the target's values. A set of [default priority rules](https://github.com/RobThree/NLog.Targets.Pushover/blob/master/NLog.Targets/PushoverTarget.cs#L15-L23) is provided.