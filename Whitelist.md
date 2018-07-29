![image](https://user-images.githubusercontent.com/14242625/43368777-a5607310-9330-11e8-85e2-e26c54001cdf.png)

__The UI for this tab will be redesigned to make it easier to manage your whitelist.__

The whitelist enables you to use a specific profile for a whitelisted url. This is very useful for websites like Youtube that use features that non-Chrome browsers don't support.

If you don't want to spend time creating a whitelist profile, check the box next to `Use real profile for whitelist`.

At the moment, the whitelist rules are very simple. There is __no support__ for regex or wildcards in the url that you want to whitelist (for now). 

The whitelist must be in the form of `[{"url":"url1.com"},{"url":"url2.com"}]`.

This will whitelist any url with `url1.com` or `url2.com` in the url so you can have matches like `url1.com.malware-domain.com`. This will be improved in future versions of Chameleon.