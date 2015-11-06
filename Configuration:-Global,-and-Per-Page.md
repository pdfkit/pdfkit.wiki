wkhtmltopdf gives us lots of options to control how it creates PDFs. (See `man wkhtmltopdf` for the whole list.) PDFKit lets us configure those options both globally (for all PDF pages), and per-page.

# Global Configuration

It's easy to set up global default options for how pages are turned into PDFs, with (say) a `config/initializers` file:
```ruby
# config/initializers/pdfkit.rb
PDFKit.configure do |config|
  config.default_options = {
    :page_size => 'Legal',
    :print_media_type => true
  }
  # Use only if your external hostname is unavailable on the server.
  config.root_url = "http://localhost"
end
```

## Finding the Binary
If you're on Windows or you installed wkhtmltopdf by hand to a location other than `/usr/local/bin` you will need to tell PDFKit where the binary is. You can configure PDFKit like so:
```ruby
# config/initializers/pdfkit.rb
PDFKit.configure do |config|
  config.wkhtmltopdf = '/path/to/wkhtmltopdf'
end
```

# Per-Page Configuration

To control how a page's HTML is rendered into PDF, we can put specially-named metatags on the page.

PDFKit searches the HTML for metatags whose names start with `pdfkit-`, and passes them (minus the `pdfkit-` part) to wkhtmltopdf as command-line options. `wkhtmltopdf` hyphenates its args (`margin-bottom`), but PDFKit generally uses an underscore (`margin_bottom`), so instead of `header-font-name`, use `header_font_name`.

Example:

```html
<html>
  <head>
    <meta name="pdfkit-header_left" content='[page] of [topage]' />
    <meta name="pdfkit-header_font_name" content='Noto Serif' />
  </head>
  <body>
    ...
  </body>
</html>
```

For more details, look at [`pdfkit_spec.rb`](https://github.com/pdfkit/pdfkit/blob/master/spec/pdfkit_spec.rb) (search for "meta").