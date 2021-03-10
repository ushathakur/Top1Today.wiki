Manifest version changes that apply to our extension:(now or in future)
1)Manifest Version
"manifest_version": 2 to "manifest_version": 3

2)Unifying browser_action and page_action into "action"
Similarly in background.js
// background.js
chrome.browserAction.onClicked.addListener(tab => { … });
chrome.pageAction.onClicked.addListener(tab => { … });

3)Background pages in MV2 are replaced by service workers in MV3:
more info in service workers:
[service-Workers](https://developer.chrome.com/docs/extensions/mv3/migrating_to_service_work)

4) List of deprecated APIs
chrome.extension.sendRequest()
chrome.extension.onRequest
chrome.extension.onRequestExternal
chrome.extension.lastError
chrome.extension.getURL()
chrome.extension.getExtensionTabs()
chrome.tabs.Tab.selected
chrome.tabs.sendRequest()
chrome.tabs.getSelected()
chrome.tabs.getAllInWindow()
chrome.tabs.onSelectionChanged
chrome.tabs.onActiveChanged
chrome.tabs.onHighlightChanged
