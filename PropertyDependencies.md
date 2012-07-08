#summary Property Dependencies.

If you want to notify for other properties there are two ways to go about it using [Attributes]. 

However if you would like a more convention over configuration approach for many cases dependencies will be derived.

== Automatic Properties ==

{{{
public class Person : INotifyPropertyChanging
{
    public string GivenNames { get; set; }

    public string FamilyName { get; set; }

    public event PropertyChangingEventHandler PropertyChanging;

    public string FullName
    {
        get
        {
            return string.Format("{0} {1}", GivenNames, FamilyName);
        }
    }
}
}}}

== Field Gets == 

{{{
public class Person : INotifyPropertyChanging
{
    string givenNames;
    string familyName;
    public event PropertyChangingEventHandler PropertyChanging;

    public string GivenNames
    {
        get { return givenNames; }
        set { givenNames = value; }
    }

    public string FamilyName
    {
        get { return familyName; }
        set { familyName = value; }
    }

    public string FullName
    {
        get
        {
            return string.Format("{0} {1}", givenNames, familyName);
        }
    }
}
}}}

== What gets compiled == 

All of the above cases will result in `OnPropertyChanging("FullName")` being called in the sets of `GivenNames` and `FamilyName`.