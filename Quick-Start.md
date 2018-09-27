# Save a New Payment Method

```csharp
Save save = new Save
{
	CardNum = "4444333322221111",
	CVV = "123",
	Exp = "1222"
};
Cardknox.Cardknox c = new Cardknox.Cardknox(new CardknoxRequest("CardknoxKey", "SoftwareName", "SoftwareVersion"));
CardknoxResponse resp = c.CCSave(save);
```