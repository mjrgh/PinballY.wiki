If you've run into a problem with PinballY, you can file a bug report on the project's GitHub "Issues" page.  There's a bit of an art to writing a good bug report, so this page has some advice for what to include.

The main thing is to be as specific and detailed as possible.  The goal is to tell us what we need to know to reproduce the bug ourselves.  If we can't see it happen, we probably can't fix it.  If you just tell us something general like "XYZ isn't working", that might not be enough to go on.  For example, if the problem is really that "XYZ doesn't work after doing this other thing", we might try "XYZ" and find that it works fine for us because we didn't do the other thing first.  We might also just not know exactly what you mean by "XYZ", so it's often a good idea to explain in a little more detail what you mean by any technical terms you use - some terms have different meanings to different people, especially when it comes to computer jargon.

Good bug reports usually have all of these elements:

- What you did
- What you *expected* to happen
- What *actually* happened

**What you did:**   We can't see what's on your computer screen, and we can't see what you're doing with the keyboard and mouse, so what you tell us about what you did is all we know about what you did.  Remember that the goal is for us to reproduce the bug, so we need to be able to repeat what you did.  Lead us through the process step-by-step.  The context is often key, so we need to know how you got to the point where the problem came up.  Sometimes that means telling us everything you did from when you launched the program, or sometimes even what you did from booting Windows onwards.  At each step, tell us what you did in detail: "I typed 'ABC', I clicked on the OK button".  

**What you expected vs. what actually happened:**  At the point where the problem occurs, tell us what you see on the screen (a screen shot is often helpful) or what other behavior occurred.  Also explain why you think it's wrong, and what you expected to happen instead.  In some cases, such as outright program crashes or error messages, "why it's wrong" is obvious enough.  But in some cases it might be less clear, so it helps to point out what you expected to happen, and how it differs from the actual result.

**Test files:** If the problem is somehow related to external factors, such as image files, video files, configuration files, folder locations, or interactions with other programs, give us whatever detail you can about those external factors.  If a file is involved, upload a copy of the file with the report, or include the relevant excerpt.

**The goal is to help us reproduce the problem.**  If we can reproduce a bug and see it in action, we can look at what's going on inside the program when the bug occurs, which is the best chance of finding a fix.  So as much as possible, try to make your bug report a recipe that helps us trigger the same bug you're seeing.

This advice isn't at all specific to this project, by the way.  The same principles apply to pretty much any software bug reporting.

**If you're a C++ programmer:**  the best possible kind of bug report is one that contains the solution in the form of the C++ code changes needed to fix it.  If you have the technical ability to investigate any bugs you find on your own, this would be an excellent way to contribute to the project, and I'd greatly appreciate the help.  "Many hands make light work."  You can submit any proposed fixes here on GitHub as a [pull request](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-requests).
