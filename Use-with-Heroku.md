# Instructions

First you need to use the [heroku-buildpack-multi](https://github.com/heroku/heroku-buildpack-multi.git):

```
heroku buildpack:set https://github.com/heroku/heroku-buildpack-multi.git
```

Then create a `.buildpacks` with that:

```
https://github.com/ddollar/heroku-buildpack-apt.git
https://github.com/heroku/heroku-buildpack-ruby.git
```

Use apt-get to install wkhtmltopdf and libjpeg62(-dev). Create an `Aptfile` in your repository root with content:

```
http://downloads.sourceforge.net/project/wkhtmltopdf/0.12.2.1/wkhtmltox-0.12.2.1_linux-trusty-amd64.deb
libjpeg62 libjpeg62-dev
```

And finally instruct PDFKit the location of wkhtmltopdf on Heroku at `config/initializers/pdfkit.rb`:

``` ruby
PDFKit.configure do |config|
  if File.executable? '/app/.apt/usr/local/bin/wkhtmltopdf'
    config.wkhtmltopdf = '/app/.apt/usr/local/bin/wkhtmltopdf'
  end
end
```
