### Deploying to GitHub Pages

1. Build: `$ npm run build:production`

2. Make sure git knows about `dist/` folder:
`git add dist && git commit -m "Initial dist subtree commit"`

3. Use subtree push to send it to the gh-pages branch on GitHub:
`git subtree push --prefix dist origin gh-pages`

4. Done! Published at: https://ryanamaral.com/telegram-tt/



