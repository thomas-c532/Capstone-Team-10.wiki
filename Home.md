Welcome to the Capstone-Team-10 repository.

This is a little info sheet on how to get this set up, I'd like to try and streamline this, especially if we end up adding a third programmer.

So, at this point, I assume you have made a Github account. Next, you should download the Windows Github app, it shouldn't be too hard to find. 

In the app, you should be able to create a file with an existing repository (this one) and then run Keil with it. What you will need to do is add a uvision project to the file you just made with the repository, because Github only copies the .c and .h files. PLEASE, whenever you create the project, put it in the folder that **does not ** have the github staging files in it. Otherwise, the github will flood with 20 settings .txt files from the project being made. This is an example of how mine looks.

![Capture](https://user-images.githubusercontent.com/121457850/209775872-6ac78afa-0a6b-4db7-bc4c-4d8410c37dfc.PNG)

I deleted my local files and replicated this, so it *should work. 

It shouldn't matter where you store it locally, as long as the internal files are kept in the proper order.  The advantages of this are we can quickly share code adjustments without having to redownload files and such. It'll also give us a good backlog for project presentation.

A couple of things that will have to be done whenever you are coding. Your local files will update by clicking on the Fetch origin button (unless you don't want to sync with what's online. Then, code as normal, and submit your changes by committing to whatever branch you have selected. If you are making some big changes/changes we have't talked about, prefer if you submit it to testing (or whatever branch you want to create, as long as it isn't main) and then we can discuss it online or in person before we submit the changes to main.

https://docs.github.com/en/desktop/contributing-and-collaborating-using-github-desktop/keeping-your-local-repository-in-sync-with-github/syncing-your-branch