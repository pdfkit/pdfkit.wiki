@tombruijn writes in Issue #173:

Looks to me like an issue with the wkhtmltopdf library not pdfkit.
Using version 0.9.9 and 0.11 rc from Homebrew it doesn't work. Using the wkhtmltopdf gem it works, but that's using a patched qt version of wkhtmltopdf.

So I downloaded the 0.9.9 version (for Mac) from https://code.google.com/p/wkhtmltopdf/downloads/list , pointed PDFkit to that executable and it worked. I think they are putting up patched qt versions on google code as well.

PDFKit.configure do |config|
  config.wkhtmltopdf = '/path/to/wkhtmltopdf'
end
I've only tested page-break-before and page-break-after right now, didn't test it on tr's either, but from what I read this was the most common problem with page-break-* not working

Hope it helps