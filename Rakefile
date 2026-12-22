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
    _site/wubbler/thanks/index.html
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
  if File.read('_site/sitemap.xml').include?('/wubbler/thanks/')
    abort 'Wubbler thanks page was added to the sitemap'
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
    '$29.99',
    '/terms/',
    '/refunds/',
    '/privacy/',
    '/projects/wubbler/quickstart/',
    '/support/?product=wubbler',
    'One-time purchase',
    'Stripe',
    'merchant of record',
    'license key'
  ].each do |needle|
    abort "wubbler page is missing #{needle}" unless wubbler.include?(needle)
  end
  payment_link = File.read('_config.yml')[/^wubbler_payment_link:\s*(.*)$/, 1].to_s.strip.gsub(/\A["']|["']\z/, '')
  if payment_link.empty?
    abort 'wubbler page is missing the Available soon button' unless wubbler.include?('Available soon')
    abort 'wubbler Buy button should be disabled while the Payment Link is empty' unless wubbler.include?('disabled')
  else
    abort 'wubbler page is missing the Buy button' unless wubbler.include?('Buy Wubbler')
    abort 'wubbler Buy button is missing the Payment Link' unless wubbler.include?(payment_link)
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
      'Stripe',
      'merchant of record',
      '/support/',
      'support@boutlabs.com'
    ].each do |needle|
      abort "#{slug} page is missing #{needle}" unless html.include?(needle)
    end
  end
  refunds = File.read('_site/refunds/index.html')
  abort 'refunds page is missing the 14-day window' unless refunds.include?('14 days')
  terms = File.read('_site/terms/index.html')
  abort 'terms page is missing the EULA' unless terms.include?('End User License Agreement')
  abort 'terms page is missing the current Wubbler price' unless terms.include?('$29.99')

  privacy = File.read('_site/privacy/index.html')
  unless privacy.include?('merchant of record') && privacy.include?('payment card number') && privacy.include?('Stripe')
    abort 'privacy page is missing the Stripe purchase note'
  end

  thanks = File.read('_site/wubbler/thanks/index.html')
  abort 'Wubbler thanks page is missing noindex' unless thanks.include?('name="robots" content="noindex"')
  [
    'license key',
    'download links',
    'spam',
    'support@boutlabs.com'
  ].each do |needle|
    abort "Wubbler thanks page is missing #{needle}" unless thanks.include?(needle)
  end

  leftover = built.select do |path|
    html = File.read(path)
    html.match?(/Paddle|paddle\.com|19\.99/)
  end
  abort "Paddle or $19.99 still rendered:\n#{leftover.join("\n")}" unless leftover.empty?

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
      %r{https?://www\.linkedin\.com/company/boutlabs},
      # Stripe Payment Links can 404 html-proofer before the link is live, and
      # Stripe sometimes blocks automated requests. Ignore so pasting the URL
      # into wubbler_payment_link does not fail CI.
      %r{https?://buy\.stripe\.com/}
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
