# dynamic-analysis-psyop
A Windows batch file that's simply designed to guarantee a malicious score with dynamic analysis programs.

Yes, it's poorly written for a reason, because it's not meant to actually do anything.

Any reasonable system with an antivirus would instantly stop this thing, and the only way to run it is by completely disabling Windows Defender and running the .bat as admin. I could use an invoker bypass, but then there'd be less room between you fucking up your computer with it and you accidentally clicking it.

This is ONLY meant to test antivirus programs, mainly dynamic analysis ones, although it also includes lines that would get it flagged by some static analysis antimalware. It's simple and readable for you to modify by yourself.

Please do NOT run this on a real system, I did that once to test it, and I couldn't get it off. If you want, you can play around with it in something like tria.ge or any.run. Also, if you have some sort of dynamic analysis suite, and this DOESN'T trip it off, it needs to get its shit together fr fr.

I've tried trojanizing it as an experiment, hiding it in a video editor program installer, but it won't work, and frankly, I'm not actually trying to infect people.
