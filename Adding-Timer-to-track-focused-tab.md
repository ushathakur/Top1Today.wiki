The next challenge after tracking click events was to track the active time spent on a webpage. We could do this by tracking the time a webpage was focused. (window.onfocus)


It was a bit challenging to find the right way to accomplish this. Upon a bit research, it looked like attaining this functionality with accuracy was possible by using Javascript frameworks. For our project, we were sticking to Vanilla JS.

Although we were able to track the time for a webpage in seconds, we were not able to integrate this feature with the rest of the extension.
Code for the timer is commented out in the latest commit in Chrome-Architecture-Test repo ('store-multiple-tabs' branch).
All the testing related to this was within the same repo but was continuously refactored to obtain the final code that we have. 