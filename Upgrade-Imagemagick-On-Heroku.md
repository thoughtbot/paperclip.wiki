
Use the latest version of [ImageMagick](http://www.imagemagick.org/script/index.php) on [Heroku](https://www.heroku.com).

#### Usage
[This Heroku Buildpack](https://github.com/rocketmobile/heroku-imagemagick-buildpack) is for vendoring the ImageMagick binaries into your project. It is not responsible for compiling your application. Use it in combination with the [heroku-buildpack-ruby](https://github.com/heroku/heroku-buildpack-ruby).
```
heroku buildpacks:set https://github.com/heroku/heroku-buildpack-ruby
heroku buildpacks:add --index 1 https://github.com/rocketmobile/heroku-buildpack-imagemagick
```