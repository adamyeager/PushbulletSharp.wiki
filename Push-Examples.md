For detailed information on the request objects used below, check out the [Push Request Objects](https://github.com/adamyeager/PushbulletSharp/wiki/Push-Request-Objects) wiki page.

All of the Push methods returns a PushResponse which is documented on the [Response Objects page](https://github.com/adamyeager/PushbulletSharp/wiki/Response-Objects).

#### Pushing a Note Example
	PushbulletClient client = new PushbulletClient("--YOURAPIKEY--");
	
	//If you don't know your device_iden, you can always query your devices
	var devices = client.CurrentUsersDevices();
	
	var device = devices.Devices.Where(o => o.manufacturer == "Apple").FirstOrDefault();
	
	if (device != null)
	{
    	PushNoteRequest reqeust = new PushNoteRequest()
	    {
    	    device_iden = device.iden,
    	    title = "hello world",
    	    body = "This is a test from my C# wrapper."
    	};
	
    	PushResponse response = client.PushNote(reqeust);
	}

#### Pushing a List Example

	PushbulletClient client = new PushbulletClient("--YOURAPIKEY--");
	
	//If you don't know your device_iden, you can always query your devices
    var devices = Client.CurrentUsersActiveDevices();

    var device = devices.Devices.Where(o => o.manufacturer == "Apple").FirstOrDefault();

    if (device != null)
    {
        PushListRequest reqeust = new PushListRequest()
        {
            device_iden = device.iden,
            title = "Shopping List"
        };

        reqeust.items.Add("Milk");
        reqeust.items.Add("Bread");
        reqeust.items.Add("Chicken");

        PushResponse response = Client.PushList(reqeust);
    }

#### Pushing an Address Example

	PushbulletClient client = new PushbulletClient("--YOURAPIKEY--");
	
	//If you don't know your device_iden, you can always query your devices
	var devices = Client.CurrentUsersActiveDevices();

    var device = devices.Devices.Where(o => o.manufacturer == "Apple").FirstOrDefault();

    if (device != null)
    {
        PushAddressRequest reqeust = new PushAddressRequest()
        {
            device_iden = device.iden,
            name = "Apple Incorporated",
            address = "1 Infinite Loop, Cupertino, CA 95014"
        };

        PushResponse response = Client.PushAddress(reqeust);
    }

#### Pushing a Link Example

	PushbulletClient client = new PushbulletClient("--YOURAPIKEY--");
	
	//If you don't know your device_iden, you can always query your devices
    var devices = Client.CurrentUsersActiveDevices();

    var device = devices.Devices.Where(o => o.manufacturer == "Apple").FirstOrDefault();

    if (device != null)
    {
        PushLinkRequest reqeust = new PushLinkRequest()
        {
            device_iden = device.iden,
            title = "Google",
            url = "http://google.com/",
            body = "Search the internet."
        };

        PushResponse response = Client.PushLink(reqeust);
    }

#### Pushing a File Example

	PushbulletClient client = new PushbulletClient("--YOURAPIKEY--");
	
	//If you don't know your device_iden, you can always query your devices
        var devices = Client.CurrentUsersDevices();

        var device = devices.Devices.Where(o => o.manufacturer == "Apple").FirstOrDefault();
        Assert.IsNotNull(device, "Could not find the device specified.");

        using(var fileStream = new FileStream(@"c:\daftpunk.png", FileMode.Open, FileAccess.Read, FileShare.Read))
        {
            PushFileRequest request = new PushFileRequest()
            {
                device_iden = device.iden,
                file_name = "daftpunk.png",
                file_type = "image/png",
                file_stream = fileStream,
                body = "Work It Harder\r\nMake It Better\r\nDo It Faster"
            };
            
            var response = Client.PushFile(request);
        }