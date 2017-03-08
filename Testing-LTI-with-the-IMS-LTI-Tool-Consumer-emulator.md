<!--
authors:
    - "Christophe Noël"
    - "Dieter Raber"
-->

> This article explains how to use TAO LTI applications with the IMS LTI Tool Consumer emulator

## Tasks within TAO

- In the TAO main menu select *Settings (the gears) -> LTI consumers*. 
- Set the label for instance to *IMS*, the *key* and the *secret* to any value. 
- Click on *Create*.
- Open *Deliveries* and select LTI. This creates a URL in the *Launch URL* field. 
- Go back to your newly created LTI consumer and paste the URL in the *Callback URL* field.


## Tasks on the LTI emulator

- Open the [IMS LTI Tool Consumer emulator](http://lti.tools/test/tc.php).
- Complete the *Registration settings* with the values from your *LTI consumer*. 
- Add the role *Learner* in *User Data > Roles*. 

If you need to add custom parameters check *Display optional parameters* and fill in your parameters. 

The syntax for *Custom Parameters* is:

```
    x_tao_tools={"areaMasking":true, "magnifier":false, "eliminator":true, "lineReader":true}
    approved_os=<class name>
    approved_browser=<class name>
    proctored=<true | false>
    secure=<true | false>
    max_attempts=<integer>
```
The class names for *Browser* and *OS* can be configured in *Settings (the gears) -> Web Browsers Lists, resp. OS Lists*. The `x_tao_tools` depend on `/config/taoQtiTest/testRunner.conf.php`. 

Eventually click on *Save data*, then on *Launch TP*.