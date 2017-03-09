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

If you need to add custom parameters check *Display optional parameters* and fill in your parameters, using the following syntax:

```ini
    proctored=<true | false>
    max_attempts=<integer>
```
Certain extensions may have there own configuration options. 

Eventually click on *Save data*, then on *Launch TP*.