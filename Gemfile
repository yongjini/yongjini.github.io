# frozen_string_literal: true

source "https://rubygems.org"

gem "jekyll-theme-chirpy", "~> 7.6"

# Gems removed from Ruby 3.4's default gems that Jekyll / Liquid still require.
gem "bigdecimal"
gem "csv"
gem "base64"
gem "ostruct"

platforms :windows, :jruby do
  gem "tzinfo", ">= 1", "< 3"
  gem "tzinfo-data"
end

gem "wdm", "~> 0.2.0", :platforms => [:windows]
