source 'https://rubygems.org'

# Bundle edge Rails instead: gem "rails", github: "rails/rails", branch: "main"
gem 'rails', '~> 8.1.2'
# Security patches for HTML sanitization
gem 'loofah', '>= 2.25.2'
gem 'rails-html-sanitizer', '>= 1.7.1'
# Use sqlite3 as the database for Active Record
gem 'sqlite3', '>= 2.1'
# Use the Puma web server [https://github.com/puma/puma]
gem 'puma', '>= 5.0'

# AWS Bedrock Runtime for AI summarization
gem 'aws-sdk-bedrockruntime', '~> 1.83'
# HTML parsing for web page content extraction
gem 'nokogiri', '~> 1.16'
# Pagination
gem 'kaminari', '~> 1.2'
# Rate limiting / throttling
gem 'rack-attack', '~> 6.7'

# Windows does not include zoneinfo files, so bundle the tzinfo-data gem
gem 'tzinfo-data', platforms: %i[windows jruby]

# Reduces boot times through caching; required in config/boot.rb
gem 'bootsnap', require: false

# Deploy this application anywhere as a Docker container [https://kamal-deploy.org]
gem 'kamal', require: false

# Add HTTP asset caching/compression and X-Sendfile acceleration to Puma [https://github.com/basecamp/thruster/]
gem 'thruster', require: false

# Use Rack CORS for handling Cross-Origin Resource Sharing (CORS), making cross-origin Ajax possible
# gem "rack-cors"

# Frontend (ERB Web UI)
gem 'importmap-rails'
gem 'propshaft'
gem 'stimulus-rails'
gem 'turbo-rails'

group :development, :test do
  # See https://guides.rubyonrails.org/debugging_rails_applications.html#debugging-with-the-debug-gem
  gem 'debug', platforms: %i[mri windows], require: 'debug/prelude'

  # Audits gems for known security defects (use config/bundler-audit.yml to ignore issues)
  gem 'bundler-audit', require: false

  # Static analysis for security vulnerabilities [https://brakemanscanner.org/]
  gem 'brakeman', require: false

  # Environment variables
  gem 'dotenv-rails'

  # HTTP request stubbing for tests
  gem 'webmock', '~> 3.19'

  # Mocking and stubbing
  gem 'mocha', '~> 3.1'

  # Ruby linting and style
  gem 'rubocop', '~> 1.60', require: false
  gem 'rubocop-minitest', '~> 0.36', require: false
  gem 'rubocop-rails', '~> 2.23', require: false
end

group :production do
  gem 'pg', '~> 1.5'
end
