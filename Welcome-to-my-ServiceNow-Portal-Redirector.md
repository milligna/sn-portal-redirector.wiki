````# Welcome to the sn-portal-redirector wiki!

The SN portal Redirector application is intended to replace the OOTB "SPEntryPage" script include with functionality that will allow multiple Portals to co-exist within ServiceNow, and will use a number of "Redirect Condition rules" to run whenever a user logs in. This app is provided free of charge, with no support and I can't be held liable for anything that goes wrong in your unique instance.  I hope you get value, but please use it only at your own risk!

The reason I developed this is because I had a requirement to introduce a number of different default portals with not only different branding depending on which Company the user worked for, but also to allow different user types to see different content based on Role or Group.
 

This application has essentially 4 components:
1. The Portal Redirect Rule Table (x_17973_conditiona_portal_redirection_rule)
2. The Portal Redirect Script Include (PRRPortalRuleUtils)
3. A sample Script include for the OOTB SPEntryPage script include (PRRSPEntryPageScoped)
4. A system property to contain the "default" portal for the login page theming etc.

# Portal Redirect Rule Table
This table is basically a list of rules that will run in ascending order which have 2 main attributes;
a) A **Redirect Destination** of either the Platform UI or a Portal reference
b) A **Redirect Condition** consisting of a choice of which type of rule is being run along with a field value and Condition.

When you create a Portal Redirect Rule, firstly set up the order that you want it to run (lowest order first, highest order last).

Second set up the rule type and User Field that you want to run.  I have 3 rule types defined:
* **User Record Field** (select the "sys_id" field as your user field name) - this will let you set query conditions for the logged in user like "Company" or "Location".

* **User's Group Memberships** (select the "user" field as your user field name) - This is a reference to the sys_user_grmember table - select a query condition like "Group is Change Management" or any group that you might want to check for.  This should work for complex dot-walks and also allow queries of field values on the related user's table.

* **User's Role Memberships** (select the User field as your user field name - This is a reference to sys_user_has_role, and lets you create query conditions like "Role is not Admin".  Again, this should allow some dotwalks and other capabilities that might be handy.  

All in all, these three query types should allow a reasonable level of flexibility in what you might want to do, but it will depend on your instance.  Remember also that because the rules run in order until they find a match, you might be able to have conflicting rules based on complex conditions... I haven't done a lot of thorough testing at this stage to push the limits, but it's better than the flat, hard-coded version of SPEntryPage that ServiceNow gives you.

After the user logs in, the Redirect Script include will cycle through all the rules until it finds a match.  Once it's got a match it will return type of rule (portal or platform_ui) as well as the portal and portal suffix to the PRRSPEntryPage script include.

# Replacement SPEntryPage script (PRRSPEntryPageScoped) -- SAMPLE ONLY!!
This is where the app gets a little trickier to implement.  My original intent was to have a fully scoped version of the SPEntryPage script so that all you'd need to do is create your redirect rules, then replace the glide.entry.page.script and glide.entry.first.page.script system properties with my script include, however one of the key functions that SPEntryPage uses is "gs.getSession().getProperty()" which is not available to scoped applications.

In order to replace SPEntryPage, you'll need to clone your own version of SPEntryPage in the Global scope (I called mine "RPPSPEntryPage").  You can then use the content of the deactivated Sample Script PRRSPEntryPageScoped and test that from there.

# Rule Table Query Utilities (PRRPortalRuleUtils)
This Script Include is the query engine behind the Rule Table.  It has 4 Functions available:

**getRedirectRule();   **          _//-- Returns the Object of the first matching Redirect rule for the current user_
**getRedirectRule().name;**        _//-- Returns the name of the Redirect Rule from above_
**getRedirectType(); **            _//-- Returns the rule's redirect type (platform_ui or portal)_
**getRedirectPortalSuffix();**     _//-- Returns the Portal suffix from the Portal Record_
**getRedirectPortalObject();**    _//-- Returns the Portal Object itself (in case you wanted another attribute of that portal)_

These functions can be called independently if you have a use case for them, otherwise they are configured in the PRRSPEntryPageScoped Sample script Include that I've written.

Syntax to call the functions in the Script include (for those who haven't dealt with scoped apps much) requires the namespace of the scoped app to be appended:

var portalRules = new x_17973_conditiona.PRRPortalRuleUtils();
portalRules.getRedirectRule();      

This was written in a personal instance - I may at some point replatform to a TPP developer instance to get a nicer namespace, but it's likely I'll leave it as-is.        

# Default Portal System Property
The System Property "x_17973_conditiona.default_login_portal" allows an administrator to define the default portal to render for the Login Screen for an unauthenticated user.  This allows you to set up a standalone portal to contain the default landing page and theme for a login attempt prior to passing a user through to whichever portal or native UI they are entitled to.  This property is called by the sample PRRSPEntryPageScoped script.