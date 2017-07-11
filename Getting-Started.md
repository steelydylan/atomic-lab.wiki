## 1. Install atomic-lab locally:

npm

```sh
$ npm install atomic-lab
```

or yarn

```sh
$ yarn add atomic-lab
```

## 2. Build Styleguide

via npm bin

```sh
$ $(npm bin)/atomic-lab build
```

or npx

```sh
$ npx atomic-lab build
```

```
Options:
  --src Theme/Components directory (this directory will be compiled to the dist directory) [string]
  --dist The directory Where Atomic Lab page will be created [string]
  --sample Whether You want to get some sample components or not [boolean]
  --markup You can choose from html/ejs/jade/haml [string]
```

### Build with gulp

```js
var gulp = require('gulp');
var atomic = require('atomic-lab');
var bs = require('browser-sync').create();

gulp.task('atomic', function(){
    atomic.build({
      src:"./components",
      dist:"./atomic-lab/resources/setting.json",
      markup:"ejs"
    }).then(bs.reload());
});

gulp.task('default', function () {
    bs.init({
        server: "./atomic-lab/"
    });
    gulp.watch('components/**',['atomic']);
});
```

### 3. Make sure that your Project looks like this:

```
Your Project/
├── styleguide/
│   └── components.json
│   └── config.json
│
├── themes or components here (like WordPress theme)/
│   └── ** (You have to watch here)
```

Through gulp, You have to update components.json so that you can make new components to appear on `atomic-lab` pages
