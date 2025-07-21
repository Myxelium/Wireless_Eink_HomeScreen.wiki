### Previous Page: [HomeAPI-Setup](./HomeAPI-Setup)

---


**DISCLAIMER**: Advanced, avoid if you aren't good at C#

Open the project in preferrable IDE and edit those files:

**Update**:
 - [ResRobotClient.cs: to make request to new api](https://github.com/Myxelium/Wireless_Eink_HomeScreen/blob/master/HomeApi/Integration/Client/ResRobotClient.cs)
 - [ContractExtensions.cs:133: Update To Contract Extension to map correctly](https://github.com/Myxelium/Wireless_Eink_HomeScreen/blob/master/HomeApi/Extensions/ContractExtensions.cs#L133)

**Replace**: 
 - [TrafikLabsApiResponse.cs](https://github.com/Myxelium/Wireless_Eink_HomeScreen/blob/master/HomeApi/Models/Response/TrafikLabsApiResponse.cs)

When it comes to the response model, you can simply try to make a request to their endpoint and copy the JSON.
For less pain in the ass, use https://json2csharp.com/ or other tool to recreate the model from JSON.