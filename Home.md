Welcome to the shiny-invention wiki!

Issues with deploying to Heroku:
To make Heroku refetch/reinstall all the NPM packages, set the following environment variable in Heroku:
`NODE_MODULES_CACHE=false`
Then retrigger the build. It should ignore the cached NPM modules and refetch it all. If this fixes the problem, be sure to set this Environment variable to true, or delete it, otherwise all your builds will always download from NPM, slowing it down.

