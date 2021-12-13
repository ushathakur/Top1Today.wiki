After we have been able to store to the Chrome storage, the next step was to track the number of clicks on a website.
By listening to click event on a web-page using the content script, we were able to obtain the most clicked website and store it to the Chrome storage. This value is saved through different browsing sessions even if one closes the Chrome browser or shuts down their machine completely.

Tracking the number of clicks on a website is one of several events that contribute towards identifying the most used website in a day.
We made use of chrome.storage.sync API as opposed to the local storage API due to all the advantages chrome.storage.sync API has as mentioned [here](https://developer.chrome.com/docs/extensions/reference/storage/)