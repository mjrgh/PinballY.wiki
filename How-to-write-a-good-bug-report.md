If you've run into a problem with PinballY, you can file a bug report on the project's GitHub "Issues" page.  There's a bit of an art to writing a good bug report, so this page has some advice for what to include.

The main thing is to be as specific and detailed as possible.  You have to remember that we can't read your mind, and we can't see what you're doing on your computer.  We can't help you if we don't understand the problem.  If you just tell us something general like "XYZ isn't working", we probably won't know what you mean.  It's undoubtedly clear to **you** what you meant, since you just tried XYZ and couldn't get it working, but again: we can't see your computer from here.  We don't know what you just tried or the context in which you tried it.  We might not even know what "XYZ" means to you, since different people sometimes use the same term to mean different things, especially with computer jargon.

The essence of a good report consists of **all** of the following:

- What you did
- What you *expected* to happen
- What *actually* happened

**What you did:**  It's very important to keep in mind that we can't read your mind, we can't see what's on your computer screen, and we can't see what you're doing with the keyboard and mouse.  (Only very secretive government agencies can do all of that, and alas, they don't regularly share that information with us.)  So you have to tell us exactly what you're doing, in as much detail as possible.  Go through the process of what you did *step-by-step*.  The context of what you're doing is often important, so we need to know how you got to the point where the problem came up, starting from launching the program or booting Windows or whatever else constitutes a blank slate.  At each step, tell us what you did in detail: "I typed 'ABC', I clicked on the OK button".  

**What you expected vs. what actually happened:**  At the point where the problem occurs, tell us what you see on the screen (attaching a screen shot is often very helpful for this) or what other behavior occurred.  Also explain **why** you think it's wrong.  In some cases, such as outright program crashes, "why it's wrong" will be obvious to everyone.  But in the absence of some obvious error or crash, it's best to point out why you think the behavior is wrong.  Without that, we'll sometimes miss what you're getting at and just say "it was supposed to do that", so it might save some time if you tell us up front what you expected and how it differs from what you observed.

**Test files:** If the problem is somehow related to external factors, such as image files, video files, configuration files, folder locations, or interactions with other programs, give us whatever detail you can about those external factors.  If a file is involved, upload a copy of the file with the report, or include the relevant excerpt.

**The goal is to help us reproduce the problem.**  The bottom line is that we usually need to be able to reproduce a bug (that is, make it happen on the developer's machine) in order to investigate it.  That's the key to getting something fixed: if we can reproduce the bug and see it in action, we can usually fix it.

This advice isn't at all specific to this project, by the way.  The same principles apply to pretty much any software bug reporting.

**If you're a C++ programmer:**  the best possible kind of bug report is one that contains the solution in the form of the C++ code changes needed to fix it.  If you have the technical ability to investigate any bugs you find on your own, this would be an excellent way to contribute to the project, and I'd greatly appreciate the help.  "Many hands make light work."  You can submit any proposed fixes here on GitHub as a [pull request](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-requests).
