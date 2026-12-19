# frozen_string_literal: true

require 'html-proofer'

task :build do
  sh 'bundle exec jekyll build'
end

task :test => :build do
  sh 'python3 _privacy/sync-shared.py --check'

  required = %w[
    _site/privacy/index.html
    _site/herenotes/privacy/index.html
    _site/support/index.html
    _site/support/thanks/index.html
    _site/projects/wubbler/index.html
    _site/projects/wubbler/quickstart/index.html
    _site/wubbler/quickstart/index.html
    _site/terms/index.html
    _site/refunds/index.html
  ]
  required.each do |path|
    abort "missing #{path}" unless File.exist?(path)
  end

  if File.exist?('_site/boutfitness/privacy/index.html') || File.exist?('_site/bootybabez/privacy/index.html')
    abort 'unpublished product privacy stub was built'
  end

  built = Dir.glob('_site/**/*.html')
  ga = built.select do |path|
    html = File.read(path)
    html.match?(/googletagmanager|google-analytics|UA-143690680|gtag\(/)
  end
  abort "Google Analytics markup found:\n#{ga.join("\n")}" unless ga.empty?

  if built.any? { |path| File.read(path).include?('static.cloudflareinsights.com') }
    abort 'Cloudflare beacon rendered; cloudflare_analytics_token should be blank'
  end

  placeholders = required.select do |path|
    html = File.read(path)
    html.include?('[OPEN') || html.include?('⚠') || html.include?('NOT READY')
  end
  abort "placeholder rendered:\n#{placeholders.join("\n")}" unless placeholders.empty?

  thanks = File.read('_site/support/thanks/index.html')
  abort 'support thanks page is missing noindex' unless thanks.include?('name="robots" content="noindex"')

  unless File.read('_site/sitemap.xml').include?('/privacy/') &&
         File.read('_site/sitemap.xml').include?('/herenotes/privacy/') &&
         File.read('_site/sitemap.xml').include?('/support/') &&
         File.read('_site/sitemap.xml').include?('/terms/') &&
         File.read('_site/sitemap.xml').include?('/refunds/')
    abort 'sitemap is missing a privacy, support, terms, or refunds URL'
  end
  if File.read('_site/sitemap.xml').include?('/support/thanks/')
    abort 'support thanks page was added to the sitemap'
  end

  sitemap = File.read('_site/sitemap.xml')
  unless sitemap.include?('/projects/wubbler/') &&
         sitemap.include?('/projects/wubbler/quickstart/')
    abort 'sitemap is missing a Wubbler URL'
  end
  if sitemap.include?('https://www.boutlabs.com/wubbler/quickstart/')
    abort 'Wubbler quickstart redirect was added to the sitemap'
  end

  quickstart = File.read('_site/projects/wubbler/quickstart/index.html')
  unless quickstart.include?('Wubbler 1.0.0 VST3')
    abort 'quickstart is missing the Windows uninstall display name'
  end

  redirect = File.read('_site/wubbler/quickstart/index.html')
  unless redirect.include?('/projects/wubbler/quickstart/')
    abort 'Wubbler quickstart redirect does not point at the project quickstart'
  end
  unless redirect.include?('noindex')
    abort 'Wubbler quickstart redirect is missing noindex'
  end

  support = File.read('_site/support/index.html')
  unless support.include?('value="Wubbler"') && support.include?('data-product="wubbler"')
    abort 'support form is missing Wubbler'
  end

  wubbler = File.read('_site/projects/wubbler/index.html')
  [
    '$19.99',
    'Checkout opening with v1.0 release',
    '/terms/',
    '/refunds/',
    '/privacy/',
    '/projects/wubbler/quickstart/',
    '/support/?product=wubbler',
    'One-time purchase'
  ].each do |needle|
    abort "wubbler page is missing #{needle}" unless wubbler.include?(needle)
  end
  if wubbler.match?(/Greystar|jcurry@boutlabs\.com/)
    abort 'wubbler page includes a name or address that does not belong there'
  end

  %w[terms refunds].each do |slug|
    html = File.read("_site/#{slug}/index.html")
    [
      'Bout Labs, LLC',
      'Tampa',
      'Florida',
      'Paddle',
      'Checkout Buyer Terms',
      '/support/'
    ].each do |needle|
      abort "#{slug} page is missing #{needle}" unless html.include?(needle)
    end
  end
  refunds = File.read('_site/refunds/index.html')
  abort 'refunds page is missing the 14-day window' unless refunds.include?('14 days')
  terms = File.read('_site/terms/index.html')
  abort 'terms page is missing the EULA' unless terms.include?('End User License Agreement')

  privacy = File.read('_site/privacy/index.html')
  unless privacy.include?('Merchant of Record') && privacy.include?('payment card number')
    abort 'privacy page is missing the Paddle purchase note'
  end

  home = File.read('_site/index.html')
  %w[/privacy/ /terms/ /refunds/ /support/].each do |href|
    abort "footer is missing #{href}" unless home.include?(href)
  end
  abort 'homepage is missing the Products nav link' unless home.include?('href="/products/"') && home.include?('>Products<')
  abort 'homepage is missing the products section' unless home.include?('id="products"')
  abort 'missing _site/products/index.html' unless File.exist?('_site/products/index.html')
  abort 'missing _site/projects/index.html' unless File.exist?('_site/projects/index.html')
  abort 'sitemap is missing /products/' unless File.read('_site/sitemap.xml').include?('/products/')

  # html-proofer 5.x option keys (renamed from 3.x):
  #   empty_alt_ignore → ignore_empty_alt
  #   url_ignore       → ignore_urls
  #   assume_extension → string ('.html' instead of true)
  options = {
    allow_hash_href: true,
    assume_extension: '.html',
    ignore_empty_alt: true,
    ignore_urls: [
      # LinkedIn 999s automated requests against /company/ pages; ignore to
      # avoid spurious failures. See docs/LESSONS.md.
      %r{https?://www\.linkedin\.com/company/boutlabs}
    ],
    swap_urls: {
      # Canonical/OG tags render fully-qualified boutlabs.com URLs (see
      # _includes/head.html). On a not-yet-merged PR, the page's own URL
      # isn't live in production yet, so treating it as an external link
      # 404s. Rewrite our own domain back to a relative path so it's
      # checked against the local _site build instead of a live request.
      %r{^https?://(www\.)?boutlabs\.com} => ''
    }
  }
  HTMLProofer.check_directory('./_site', options).run
end
