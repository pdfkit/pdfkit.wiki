Welcome to PDFKit!
======================

PDFKit is a ruby gem that allows you to generate PDFs using only HTML/CSS. It requires wkhtmltopdf. 

On this page are instructions for getting started with PDFKit. If you run into trouble, you can find information in the README and on the troubleshooting page.

Installing the gem
------------------

    gem install pdfkit

Install WKHTMLTOPDF
----------------------------------

See [Installing WKHTMLTOPDF](https://github.com/pdfkit/pdfkit/wiki/Installing-WKHTMLTOPDF)

Getting Started
----------------

    # PDFKit.new takes the HTML and any options for wkhtmltopdf
    # run `wkhtmltopdf --extended-help` for a full list of options
    kit = PDFKit.new(html, :page_size => 'Letter')
    kit.stylesheets << '/path/to/css/file'

    # Get an inline PDF
    pdf = kit.to_pdf

    # Save the PDF to a file
    file = kit.to_file('/path/to/save/pdf')

    # PDFKit.new can optionally accept a URL or a File.
    # Stylesheets can not be added when source is provided as a URL of File.
    kit = PDFKit.new('http://google.com')
    kit = PDFKit.new(File.new('/path/to/html'))

    # Add any kind of option through meta tags
    PDFKit.new('<html><head><meta name="pdfkit-page_size" content="Letter"')

##### Using cookies in scraping
If you want to pass a cookie to cookie to pdfkit to scrape a website, you can 
pass it in a hash:
```ruby
kit = PDFKit.new(url, cookie: {cookie_name, cookie_value})
```

Continue setting up:
--------------------
- Configuration options
- Use with Rails
- Use with Heroku
- [Use with Engine Yard](https://github.com/pdfkit/pdfkit/wiki/Engine-Yard)
- Troubleshooting

# Troubleshooting

### Unknown long argument --disable-smart-shrinking

This can happen when You use wkhtmltopdf in oder version then You should (for example from Ubuntu repository), to fix this You must use version from http://code.google.com/p/wkhtmltopdf/downloads/list or this from PDFkit/bin


### How to cache the PDF using Rails page caching and PDFKit

1. Disable the PDFKit middleware so that your controller handles the generation of the PDF.
2. Register PDF as a mime-type in environment.rb `Mime::Type.register "application/pdf", :pdf`
3. In your controller, cache pages just like normal with `caches_page :show`
4. create a format.pdf call in your respond_to block and init a new PDFKit object,  pass in the url to the current action and call `to_pdf` on it.

        respond_to do |format|
          format.html # show.html.erb
          format.pdf { render :text => PDFKit.new( post_url(@post) ).to_pdf }
        end

Now in your cache directory you'll create two cache files - one `.html` and one `.pdf`.

### Optimizations

PDFKit does some rather expensive operations to keep the API simple, like parsing your html to extract stylesheets.  
If you need to speed it up see this gist https://gist.github.com/1330326  