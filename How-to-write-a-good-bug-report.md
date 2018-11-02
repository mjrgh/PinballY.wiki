If you've run into something wrong with PinballY, you can file an "Issue" on the project's GitHub page.  There's a bit of an art to writing a good bug report, though: if you just tell us "XYZ isn't working", we probably won't be able to help you, because we'll have no idea what you meant.  It's undoubtedly clear to **you** what you meant, since you just tried XYZ and couldn't get it to work, but try to see it from our perspective: we can't see your computer from here, so we can't know what you just tried or the context in which you tried it.  We might not even know what you mean by "XYZ", because as much as it might seem like computer terms always mean the same thing, that's not always the case, especially with technical terms and jargon.

The essence of a good report consists of **all** of the following:

- What you did
- What you *expected* to happen
- What *actually* happened

When you tell us *what you did*, it's very important to keep in mind that we can't what's on your computer screen, and we can't see what you're doing with the keyboard and mouse.  You have to tell us those things.  The more detail the better.  Go through the process of what you did *step-by-step*.  Start at the beginning and walk us through the whole process.  The context of what you're doing is often important, so we need to know how you got to the point where the problem came up, starting from the point you launched the program.  At each step, tell us what you did at the mouse/keyboard level: "I typed ABC, I clicked on the OK button".  

At the point where the problem occurs, tell us what you see on the screen (in detail) and why you think it's wrong.  In some cases, such as outright program crashes, "why it's wrong" will be obvious to everyone.  But in the absence of some truly obvious error like that, it's best to point out exactly what the program is doing and what's wrong about it.  Without the "why it's wrong" part, the developers will sometimes look at a report and say "it was supposed to do that", so you can save time on that kind of back-and-forth if you just tell us up front what you expected instead.

If the problem is somehow related to external factors - configuration files, folder locations, interactions with other programs - we'll also need the details about those external factors.  For a config file issue, you might want to upload a copy of the file with the report, or include the relevant excerpt.

The bottom line is that the developers can't fix a bug, or really even investigate a bug, without being able to *reproduce it on a developer machine*.  That's the key to getting something fixed: if we can reproduce the bug and see it in action, we can fix it.  We need all of that specific information about exactly what you did, and under what conditions, so that we can get the bug to manifest for us by performing the same actions under the same conditions.

The reason we need all of this information is that tracking down a bug basically requires that we can reproduce the bug on the developer machine.  We have to be able to repeat the steps you performed and observe the errant behavior you observed.  If we can't do that, it can be a matter of impossible guesswork to figure out what went wrong.
