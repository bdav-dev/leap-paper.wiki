To get leap-paper up and running after you downloaded it, run the following command in your terminal:<br/>
`npm install` and `npx @puppeteer/browsers install chrome@stable`

The last command will download the latest stable version of chrome which is compatible with puppeteer.<br/>
After the command has finished executing, it will display the path of the chrome executable. Copy it.

When you now want to use puppeteer, do it like this:
```js
const browser = await puppeteer.launch({
  executablePath: "path/to/chrome/executable", // replace this with the path of the chrome executable you copied.
});
```


 