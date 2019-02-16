
### Generate a new version number.  

I start by adding [AutoAppVersion](https://marketplace.visualstudio.com/items?itemName=ThatBlokeCalledJay.thatblokecalledjay-autoappversion) to my primary agent job. (I also added [SetJsonProperty](https://marketplace.visualstudio.com/items?itemName=ThatBlokeCalledJay.thatblokecalledjay-setjsonproperty) too, as I'll be using that later).

![](https://thatblokecalledjay.blob.core.windows.net/public-images/sjp/agentjob-aav.png)  
  
I provide AAV with an environment variable name. This doesn't have to be predefined in your build definition's Variables tab.  
  
![](https://thatblokecalledjay.blob.core.windows.net/public-images/sjp/aav-envvar.png)  
  
You can see from AAV's console output, towards the bottom, my environment variable has been set with the updated app version `1.0.1`

![](https://thatblokecalledjay.blob.core.windows.net/public-images/sjp/aav-console-snip.png)  

This is great. At this point, my project file has a newly incremented version, `1.0.1` plus, I also have access to that value by means of my environment variable `MyNewVersionNumber`.

### Applying my new version number.  
The next thing I want to do, is update my settings for BugSnag. I do this by updating my `appsettings.json` file. At the moment, my appsettings file is holding a static value for BugSnag.AppVersion. 

![](https://thatblokecalledjay.blob.core.windows.net/public-images/sjp/appsettings-pre.png)  

Normally I would need to remember to increment this value each time I committed my code, but I really want to automate this process too. This is where SetJsonProperty comes in. 

Setting up SetJsonProperty is super-simple. It needs to know which json file you want to update, which property you want to target, and the value you want to set.  So, I want to target my `appsettings.json` file, I want to update the BugSnag AppVersion property, and I want to use the value from the environment variable `MyNewVersionNumber` set by AAV in the previous task. My SetJsonProperty's fields end up looking something like this.  

![](https://thatblokecalledjay.blob.core.windows.net/public-images/sjp/sjp-fields.png)  

Now, when we inspect our build's console output for SetJsonProperty, we can see the value for `BugSnag.AppVersion` has been replaced with the new version number.

![](https://thatblokecalledjay.blob.core.windows.net/public-images/sjp/sjp-console.png)  

### Confirmation.  
  
We can then check our artifacts to make sure the `appsettings.json` file has actually been updated as expected.  

![](https://thatblokecalledjay.blob.core.windows.net/public-images/sjp/artifacts.png)  

lo and behold, our setting has been updated.

![](https://thatblokecalledjay.blob.core.windows.net/public-images/sjp/appsettings.png)  

We could obviously check BugSnag the next time an error comes through, to ensure the error has been correctly associated with our new AppVersion. That could take a while though, because let's face it, who has bugs?

Fin!
