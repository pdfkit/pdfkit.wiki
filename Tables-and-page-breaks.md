[@tombruijn](/tombruijn) writes in Issue [#173](/pdfkit/pdfkit/issues/173) :

Looks to me like an issue with the wkhtmltopdf library not pdfkit.
Using version 0.9.9 and 0.11 rc from Homebrew it doesn't work. Using the "wkhtmltopdf" gem it works, since that's using a patched qt version of wkhtmltopdf. The [wkhtmltopdf-binary](http://rubygems.org/gems/wkhtmltopdf-binary) seems to be more a up-to-date version of the "wkhtmltopdf" gem, but I _prefer_ to use the actual non-gem binary.

_Using a "patched qt version" gives more options, see [this manual page](http://madalgo.au.dk/~jakobt/wkhtmltoxdoc/wkhtmltopdf-0.9.9-doc.html) for all the options in version 0.9.9. Options only available in the patched version are marked with a red *. See also the heading "Page breaking on that manual page._

So I downloaded the 0.9.9 version (for Mac) from https://code.google.com/p/wkhtmltopdf/downloads/list , pointed PDFkit to that executable and it worked. I think they are putting up patched qt versions on google code as well. To be sure, compile the binary yourself using this [guide](https://code.google.com/p/wkhtmltopdf/wiki/compilation).

```ruby
# configuration of pdfkit
PDFKit.configure do |config|
  config.wkhtmltopdf = "/path/to/wkhtmltopdf-binary"
end
```

I've only tested page-break-before and page-break-after on normal text elements (p, span, etc) right now, didn't test it on tr-s, but from what I read this was the most common problem with page-break-* not working