# List of errors and what they mean (I haven't added error messages yet)
## HTTP
* HTTP 500: Usually means Arli AI is down for maintenance. Nothing really to be done about this.
* HTTP 403/429: Arli AI is restricting your usage because you have too many ongoing conversations with the AI. This is usually because you sent a message, then closed the app. Just wait a while and this should fix itself.
* HTTP 408: Request timed out. Try again, if that doesn't work check if [wttr.in](https://wttr.in/) and [Arli AI](https://www.arliai.com/)'s websites are up. If not, wait for them to come back. If they are check your internet connection. If none of that works, make a [bug report](https://github.com/Blackfire-IamaPineapple24/Cortana/issues/new?template=bug_report.md).
* HTTP 404: We all know this one - Page not Found. If this happens in cortana make a [bug report](https://github.com/Blackfire-IamaPineapple24/Cortana/issues/new?template=bug_report.md) because that probably means wttr.in or Arli AI has either changed address or been removed permanently and an alternative needs to be found.

## Weather
* `:( Incomplete or Invalid weather data recieved.`: wttr.in sent JSON weather data that the program wasn't expecting. This will happen either when wttr.in's JSON output changes (See [wttr.in Commit History](https://github.com/chubin/wttr.in/commits/master/)) or I made a mistake in the code. Either way the fix will be on my end. Just make a [bug report](https://github.com/Blackfire-IamaPineapple24/Cortana/issues/new?template=bug_report.md).
* `:( There was an error loading the weather.`: wttr.in is, for whatever reason, unreachable from your computer.