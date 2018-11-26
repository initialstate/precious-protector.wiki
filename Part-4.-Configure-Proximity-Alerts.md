![Trigger Setup](https://github.com/InitialState/precious-protector/wiki/img/usr_trigger.png)

Now that proximity data is flowing into our Initial State account, let's create a SMS text alert whenever our someone gets too close.  

We are going to follow the Trigger notification setup process outlined [here](https://support.initialstate.com/hc/en-us/articles/360002992631-Getting-Started-with-Triggers-Step-By-Step-Test-?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Precious%20Protector%20-%20%5BFUS%5D%20-%20Trigger%20Support). 

1. Make sure your ultrasonic range data bucket is loaded
2. Click on the bucket's settings in the data shelf (under its name)
3. Click on the Triggers tab
4. Select the data stream to trigger on (you can use the drop-down list to select from existing streams once a data bucket has loaded or you can type in the stream name/key manually; *note Safari does not support HTML5 dropdown lists). In my example screenshot above, I selected Proximity to Cookies(cm).
5. Select the conditional operator, in this case '<'.
6. Select the Trigger value that will trigger an action (manually type in the desired value). In this case, type in "30" as shown above.
7. Click the '+' button to add the Trigger condition
8. Select the action (current actions available are notify by SMS or email)
9. Click the '+' button to add the action
10. Input any verification code if adding a new phone number or email to complete setup

Your trigger is now live and will fire when the condition is met. Click done to return to the main screen.

![PIR SMS](https://github.com/InitialState/precious-protector/wiki/img/usr_sms2.png)

Get close to your ultrasonic range finder sensor. You should get a text message within seconds. 

[<< Part 4: Software Setup](Part-4.-Software-Setup) - [Part 5: Put it All Together >>](Part-5.-Put-it-All-Together)