
When selecting a column from the database where there is a possibility of null values (integers especially), use GetValue<Int32?>("fieldname")

If you are having issues with certain TSQL store procedures are functions, for example OPENJSON() OR STRING_SPLIT() check your COMPATIBILITY_LEVEL and ensure you are targeting SQL Server 2019 (ver 150)

![SQL Server Setting Image](https://user-images.githubusercontent.com/3793820/118901334-9d833300-b8d8-11eb-9ed2-20d471a4ea3b.PNG)

This property setting can be found in your database property settings under the option. Use Microsoft SQL Server console manager.

Alternative you can change the setting in your init.sql script. SET COMPATIBILITY_LEVEL = 150.
This should be the default setting for the future