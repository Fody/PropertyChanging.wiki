#summary On_PropertyName_Changing.

= Introduction =

Allows having a "similar named" method called when a property is set

= Details =

*Your code*

{{{
public class Person : INotifyPropertyChanging
{
    public event PropertyChangingEventHandler PropertyChanging;

    public string Name { get; set; }

    public void OnNameChanging()
    {
        Debug.WriteLine("Name Changing");
    }
}
}}}

*What gets compile*

Note the call to OnNameChanging injected in the set of the property.

{{{
public class Person : INotifyPropertyChanging
{

    public event PropertyChangingEventHandler PropertyChanging;

    string name;
    public string Name
    {
        get { return name; }
        set
        {
            if (value != name)
            {
                OnNameChanging();
                OnPropertyChanging("Name");
                name = value;
            }
        }
    }

    public void OnNameChanging()
    {
        Debug.WriteLine("Name Changing");
    }


    public virtual void OnPropertyChanging(string propertyName)
    {
        var propertyChanging = PropertyChanging;
        if (propertyChanging != null)
        {
            propertyChanging(this, new PropertyChangingEventArgs(propertyName));
        }
    }
}


}}}