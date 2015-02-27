# Instructions

First you need to use the [heroku-buildpack-multi](https://github.com/ddollar/heroku-buildpack-multi):

```
heroku config:set BUILDPACK_URL=https://github.com/ddollar/heroku-buildpack-multi.git
```

Then create a `.buildpacks` with that:

```
https://github.com/ddollar/heroku-buildpack-apt.git
https://github.com/heroku/heroku-buildpack-ruby.git
https://github.com/a2ikm/heroku-buildpack-libjpeg62.git
```

[heroku-buildpack-libjpeg62](https://github.com/a2ikm/heroku-buildpack-libjpeg62) is needed when you are hosting your application on cedar-14, which has not `libjpeg62` installed.

And then instruct [heroku-buildpack-apt](https://github.com/ddollar/heroku-buildpack-apt) to install wkhtmltopdf creating a `Aptfile` on your repository with that content:

```
http://downloads.sourceforge.net/project/wkhtmltopdf/0.12.1/wkhtmltox-0.12.1_linux-trusty-amd64.deb
```

And finally instruct PDFKit the location of wkhtmltopdf on Heroku at `config/initializers/pdfkit.rb`:

``` ruby
PDFKit.configure do |config|
  if File.executable? '~/.apt/usr/local/bin/wkhtmltopdf'
    config.wkhtmltopdf = '~/.apt/usr/local/bin/wkhtmltopdf'
  end
end
```