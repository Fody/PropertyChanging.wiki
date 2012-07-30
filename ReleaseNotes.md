** Note: These are old release notes. For updated notes see [Milestones](https://github.com/SimonCropp/PropertyChanging/issues/milestones?state=closed) **

=== 1.12.0.0 (02 June 2012) ===

 * Fix signing for PCL
 * Fix nuget for WP7 Mango
 * Make equality checking faster
 * Make class hierarchy checking faster

=== 1.9.0.0 (18 May 2012) ===

 * Update Cecil

=== 1.8.0.0 (13 May 2012) ===

 * Move over to PCL
 * Fix issue with equality checking for array properties

=== 1.7.0.0 (09 Apr 2012) ===

 * Fix Generic class not notifying dependant properties

=== 1.6.0.0 (27 Mar 2012) ===

 * Fix a small issue with generics and On_PropertyName_Changed

=== 1.4.0.0 (23 Mar 2012) ===

 * Fix for On{PropertyName}Changing with generic types
 
=== 1.3.0.0 (22 Mar 2012) ===

 * Fix issue with field mapping
 * Fix issue with return statements

=== 1.2.0.0 (12 Mar 2012) ===

 * Fix issue with metro style apps
 * Fix issue where WP7 did not find the correct interface

=== 1.1.0.0 (04 Mar 2012) ===

 * Fix issue with equality checking of structs

=== 0.10.0.0 (26 Feb 2012) ===

 * Fix SqlGuids - System.AccessViolationException was unhandled
 * Fix Property dependency ignored inside Linq "Select" extension method

=== 0.9.0.0 (18 Feb 2012) ===

 * Fix Attribute not being removed issue

=== 0.8.0.0 (12 Feb 2012) ===

 * Fix Inconsistent behavior with dependent properties and DoNotNotify? Attribute

=== 0.7.0.0 (04 Feb 2012) ===

 * Fix Issue 1 Detects wrong interface when in WinRT
 * Fix Issue 2 Event field is different type on WinRT