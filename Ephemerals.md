Ephemerals are pushes that can be used for sending SMS text messages, notifications (both sending and dismissing), and universal copy/paste. They also support Pushbullet's end-to-end encryption method, which I highly recommend using.

If you are using encryption you'll want to construct your PushbulletSharp Client using the new constructor which takes an additional argument of the encryption password. The client does not keep the password in plain text as a property. Instead on initialization, the constructor uses the password to generate the hash key. The hash key is accessible via the `EncryptionKey` property. You can update the encryption key by sending a new plaintext password to it and it will generate a new hash, but this should really ever be necessary unless you're using the same client and switching Access Tokens.

### Creating a PushbulletSharp Client that supports End-to-End Encryption
The encryption password is the password the user inputs on their devices.

	string ApiKey = "--YOURKEYGOESHERE--";
	var Client = new PushbulletClient(ApiKey, "--YOUR-ENCRYPTION-PASSWORD--", TimeZoneInfo.Local);

### Sending a SMS Text Message
Sending a SMS text message requires using the SMSEphemeral object provided by PushbulletSharp (PushbulletSharp.Models.Requests.Ephemerals.SMSEphemeral). It's properties are as follows:

* `Type` - Pushbullet requires the `type` of a SMS ephemeral to be set to `messaging_extension_reply`. _PushbulletSharp automatically sets this field to that when initializing the object._
* `PackageName` - Pushbullet requires the `package_name` to be set to `com.pushbullet.android`. _PushbulletSharp automatically sets this field to that when initializing the object._
* `SourceUserIden` - The iden will be the current user's iden. With a constructed client you could access this via Client.CurrentUsersInformation().Iden;
* `TargetDeviceIden` - The `target_device_iden` is the device that the current user has listed that has the ability to send SMS text messages.
* `ConversationIden` - The `conversation_iden` is the phone number you are trying to send the SMS to. Pushbullet's API uses the example number of "+1 303 555 1212"
* `Message` - The message you are trying to send.

To send the ephemeral, use the client's `PushEphemeral` method. It's method signature has one required parameter which is an IEphemeral object and one optional boolean parameter called `encrypt`. By default `encrypt` will be false. I highly recommend using encryption. When set to true, the PushbulletSharp client will encrypt the ephemeral for you.

Here's an example of sending a SMS Ephemeral:

	string ApiKey = "--YOURKEYGOESHERE--";
	var Client = new PushbulletClient(ApiKey, "--YOUR-ENCRYPTION-PASSWORD--", TimeZoneInfo.Local);
	
	var currentUser = Client.CurrentUsersInformation();
	var userDevices = Client.CurrentUsersDevices(true);
	var smsDevice= userDevices.Devices.Where(o => o.HasSMS).FirstOrDefault();
	
	SMSEphemeral smsRequest = new SMSEphemeral()
	{
		ConversationIden = "+1 303 555 1212",
		Message = "Hello from PushbulletSharp!",
		SourceUserIden = currentUser.Iden,
		TargetDeviceIden = smsDevice.Iden
	};
	var result = Client.PushEphemeral(smsRequest, true);

