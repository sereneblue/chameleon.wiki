![image](https://user-images.githubusercontent.com/14242625/43815850-b0447882-9a9f-11e8-9c90-d0f3f88d07a8.png)

The whitelist enables you to use a specific profile for a whitelisted url. This is very useful for websites like Youtube that use features that non-Chrome browsers don't support.

If you don't want to spend time creating a whitelist profile, check the box next to `Use real profile for whitelist`.

### Add a new rule

To add a new rule to the whitelist, click the `Add new rule` under `Whitelist Rules`.

Enter the domain that you would like to whitelist, for example, `youtube.com`.

All requests made to urls containing `youtube.com` will be whitelisted.

Each rule has several options:

 	- Disable authorization
 	- Disable referer (overrides your referer settings in the headers tab)
 	- Disable websocket
 	- Disable window.name
 	- Enable spoof screen size (if enabled)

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