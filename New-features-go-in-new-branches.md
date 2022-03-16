When you make a new feature (e.g. map updates, new assets, new enemies etc), please make a new branch from the Master version and edit this, and once you are finished making that feature, create a pull request so the Git maintainer (Harry) can ensure compatibility and merge it back in with other changes.

Merging everything into Master is dangerous, as it can quickly lead to people working on files that get edited by another user, causing a Merge Conflict where Git doesn't know which version to use.

How to do this:

1. Click Current Branch to open this tab.

![image](https://user-images.githubusercontent.com/60263607/158639798-bdae5937-d429-4018-972e-3de452d6e7b2.png)

2. Click New Branch.

3. Enter name with-dashes-for-spaces, call it something specific like harry-new-feature

4. Any new changes you make will be based on the Master version stored on GitHub, but without other people's changes coming in and disrupting you.

5. Make all the changes you need to do, commit, push them etc. You may need to click Publish Branch where your usual push/pull/fetch button was first.

6. When you are finished go to Branch -> Create Pull Request. 

![image](https://user-images.githubusercontent.com/60263607/158640877-ad19452e-d003-46d2-bac8-718d418c2db3.png)

7. Your web browser will open to a specific GitHub page. Enter in a title that summarises your changes, leave the description as it is.

8. Click Create Pull Request! (Green button)

9. Nice! I'll be able to check this and merge it in to Master, and fix any issues if need be. This protects Master nicely.

When you are doing all this, please communicate on the Discord that you're editing files / if there are files that you feel others may be editing.