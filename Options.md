## EventInvokerNames

Used to change the name of the method that fires the notify event.
This is a string that accepts multiple values in a comma separated form.

*Optional. Defaults to "OnPropertyChanging"*

For example

	<?xml version="1.0" encoding="utf-8" ?>
	<Weavers>
	  <PropertyChanging EventInvokerNames="NotifyPropertyChanging"/>
	</Weavers>

## InjectOnPropertyNameChanging

Used to control if the [On_PropertyName_Changing](On_PropertyName_Changing) feature is enable.

*Optional. Defaults to "true"*

For example

	<?xml version="1.0" encoding="utf-8" ?>
	<Weavers>
	  <PropertyChanging InjectOnPropertyNameChanging='false'/>
	</Weavers>