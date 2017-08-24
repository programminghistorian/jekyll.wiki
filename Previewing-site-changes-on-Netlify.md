_The Programming Historian_ repository is currently integrated with the static site building service [Netlify](https://www.netlify.com/). Much like the [Travis CI integration](https://programminghistorian.org/posts/infrastructure-at-ph) tests the internal and external linking structure of our site every time a new commit is pushed to the repository, Netlify offers a live web preview of pull requests and branches.

The site is currently mirrored at the address <http://ph-dev.netlify.com>. Any branches or pull requests are deployed on custom-named subdomains. For example, if you have opened a pull request with the number #123, then the live preview will be published at <http://deploy-preview-123--ph-dev.netlify.com>. 

You don't need to memorize this pattern, however. If you open a new pull request, you will see a panel below the comments section that displays the status of Travis CI and Netlify builds. To open the Netlify build, click on "Show all checks", and then click on the "Details" link for the Netlify check:

<img width="795" alt="screen shot 2017-08-23 at 1 50 30 pm" src="https://user-images.githubusercontent.com/4392604/29637799-1f69f100-880a-11e7-9def-a13a34e9b15a.png">