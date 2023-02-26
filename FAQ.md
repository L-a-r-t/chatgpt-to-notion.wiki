Here's a list of frequently asked questions, the list will be updated periodically.

## How does saving an individual answer work?

On the side of every ChatGPT answer, you’ll find a pin icon that allows you to save specifically that answer.

Currently, if a Notion page with the same discussion title exists in your linked database, the newly saved answer will be appended to the bottom of the page. A future update to the extension will allow you to create a new page from individual answers aswell!

## The extension always prompts me to link it to Notion, what’s the matter here?

This means that the linking process fails on Notion’s side. This is probably because the extension was already authorized in your workspace and it lost the access token (eg. by being uninstalled). 

You’ll have to go into your Notion workspace, into ‘Settings & members > My connections’ to revoke the access. Things should then be working fine! If that’s not the case, [please report an issue.](https://github.com/L-a-r-t/chatgpt-to-notion/issues/new)

## I can’t link my database because it “doesn’t have an URL property”, what’s this?

Notion databases can hold several different properties that you can then add to pages inside them. Among these properties is URL, that allows the extension to save the link to the conversation you’re having with ChatGPT into Notion, for easier future access.

[You may refer to the Notion documentation for more information about databases.](https://www.notion.so/help/category/databases)

## The extension doesn’t find my databases

As stated in the extension’s popup, this is probably because the data from your Notion’s workspace has yet to be synced with the extension. It might take up to a few minutes in the worst cases, but shouldn’t be much longer.

Please take note that Notion databases are different from the pages that you’ll usually work with. [Click here for more information about Notion databases.](https://www.notion.so/help/category/databases)

If the extension keeps failing to find your databases, [please report an issue.](https://github.com/L-a-r-t/chatgpt-to-notion/issues/new)

## I was told that saving a chat was denied by Notion, what can I do ?

This happens because the token Notion issued to identify & authorize the extension to modify your workspace on your behalf got invalidated for some reason.

You’ll have to go into your Notion workspace, into ‘Settings & members > My connections’ to revoke the access. Then, reinstall the extension. Things should then be working fine! 

If that’s not the case, [please report an issue.](https://github.com/L-a-r-t/chatgpt-to-notion/issues/new)