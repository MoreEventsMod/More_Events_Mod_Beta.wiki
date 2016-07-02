There are three guiding principles behind our code style:

1. Match the vanilla Stellaris style,
2. Make code easy to understand even for team members who haven't looked at it before, and
3. Avoid conflicts with other mods.

To accomplish this, we have the following style guide:

##1. Start names with `mem_`
Whenever you name a file, an event, a project, a string, a modifier, etc, please start the name with `mem_`. This is the More Events Mod prefix, and it helps us avoid conflicts with other mods.

##2. Include a feature name in your names
If you are naming something only used by a single feature (e.g., one event chain or one crisis) then it should include your feature's name in it. The feature name is typically two words. So for example Enterprise of the Fallen events are called `mem_enterprise_fallen.##`

