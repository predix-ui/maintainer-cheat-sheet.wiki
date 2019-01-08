# Problem - change is not visible on predix-ui.com

First, make sure you've properly released your change. [Refer to this guide](https://github.com/predix-ui/maintainer-cheat-sheet/wiki/How-to:-Release-a-change).

[Predix UI](https://www.predix-ui.com) is not automatically rebuilt when downstream components have changed - this must be triggered manually. Predix UI is served by netlify, anyone with access to its netlify account can trigger a new build by [following these instructions](https://github.com/predix-ui/predix-ui.github.io/wiki#faq).

If you don't have access to the netlify account, prod Evan or Aron to run this for you.

(Evan note: I do frequently rebuild predix-ui when I see component changes are merged, so you don't need to remind me unless you urgently need to see your change the moment you've merged it)