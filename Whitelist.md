![image](https://user-images.githubusercontent.com/14242625/50038449-f3f43500-ffed-11e8-85a1-40087a625091.png)

The whitelist enables you to use a specific profile for a whitelisted url. This is very useful for websites like Youtube that use features that non-Chrome browsers don't support.

If you don't want to spend time creating a whitelist profile, check the box next to `Use real profile for whitelist`.

![image](https://user-images.githubusercontent.com/14242625/50038459-243bd380-ffee-11e8-9d4f-5e61ca3bece1.png)

**v0.10.0+ introduces a new whitelist editor**

![image](https://user-images.githubusercontent.com/14242625/50038490-73820400-ffee-11e8-9972-e4dd8d01d833.png)

### Add a new rule

To add a new rule to the whitelist, navigate to the whitelist section on the popup. You can either view all whitelist rules or create/edit a rule for the current domain.

Enter the domain that you would like to whitelist, for example, `youtube.com`.

All requests made to urls containing `youtube.com` will be whitelisted.

Each rule has several options:

 	- Disable authorization
 	- Disable referer (overrides your referer settings in the headers tab)
 	- Disable websocket
 	- Protect window.name
 	- Enable IP header spoofing (Via/X-Forwarded-For)
 	- Enable spoof screen size (if enabled)

You can also use a specific accept-language for a website. **In order to use this feature Spoof Accept Language must be enabled as well.**

### Regular Expressions

Although it is possible to use regex, it's not recommended if you have a lot of rules.

To improve performance, a domain pattern is required. The regular expression will only be evaluated if the url matches the domain you specified for that rule.

For example:

Domain: wikimedia.org

Regexp: `.*?.(.jpg|jpeg)`

The above rule will work for all urls that contain `wikimedia.org` that match the regular expression (is a url to a jpg image). 

### Recommended sites to add to the whitelist

Some popular websites may break while using Chameleon. I _strongly_ recommend using your real whitelist profile with these rules to have a pleasant browsing experience.

`youtube.com`

`netflix.com`