<!--
authors:
    - "Christophe Noël"
    - "Dieter Raber"
-->

> This article explains how to use TAO LTI applications with the IMS LTI Tool Consumer emulator

## Tasks within TAO

In the TAO main menu select *Settings (the gears) -> LTI consumers*. Set the label for instance to *IMS*, the *key* and the *secret* to any value. Click on *Create*.

Open *Deliveries* and select LTI. This creates a URL in the *Launch URL* field. Go back to your newly created LTI consumer and paste the URL in the *Callback URL* field.


## Tasks on the LTI emulator

Open [http://lti.tools/test/tc.php](http://lti.tools/test/tc.php) and complete the *Registration settings* with the values from your *LTI consumer*. Add the role *Learner* in *User Data > Roles*. Click on *Save data*, then on *Launch TP*.

## Advanced Configuration
If you want to add custom parameters check *Display optional parameters* and fill in your parameters. Click on *Save data*, then on *Launch TP*.