# frozen_string_literal: true

source 'https://rubygems.org'
git_source(:github) { |repo| "https://github.com/#{repo}.git" }

# Specify your gem's dependencies in rpi_turnstile.gemspec.
gemspec

gem 'importmap-rails'
gem 'puma', '>= 6.4'
gem 'sprockets-rails'
gem 'stimulus-rails'
gem 'turbo-rails'

group :development do
  gem 'debug'
  gem 'openssl', '~> 3.0'
  gem 'rubocop'
  gem 'rubocop-performance'
  gem 'rubocop-rails'
  gem 'rubocop-rspec'
end

group :test, :development do
  gem 'appraisal'
  gem 'dotenv-rails', require: 'dotenv/rails-now'
  # No longer a default gem in Ruby 4.0, but appraisal still requires it
  gem 'ostruct'
end

group :test do
  gem 'capybara'
  gem 'climate_control'
  gem 'rspec'
  gem 'rspec_junit_formatter'
  gem 'rspec-rails'
  gem 'selenium-webdriver'
  gem 'simplecov', require: false
  gem 'webmock'
end
