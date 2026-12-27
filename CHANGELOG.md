# 0.6.0 / 2026-12-27

* Update logstash-logger to 2.0 (requires ruby >= 3.3)

# 0.5.1 / 2026-12-27

* Test against ruby 4.1 and 4.0
* Drop ruby 3.2 from test matrix (EOL)
* Update simplecov to 1.3+


# 0.5.0 / 2026-04-04

* Update logstash-logger to 1.0.0
* Adapt to new constructor API (single options hash)
* Handle host field change for Elastic >= 8 compatibility

# 0.4.4 / 2025-12-10

* Prepare for ruby 4.0 and bundler 4.0

# 0.4.3 / 2025-11-09

* Added Trusted Publisher

## 0.4.2 / 2024-09-03

* Add logger to dependencies in order to prepare for future ruby versions

## 0.4.1 / 2024-07-24

* Have higher resolution timestamps in json output. 6 digits of fractional second. Exp {"time":"2024-07-24T14:02:47.102394+02:00"}

## 0.4.0 / 2024-07-24

* Customized cloud stdout logstash logger
* Update development dependencies (rake, rspec, standard)

## 0.3.1 / 2022-07-27

* Update homepage url in gemspec file

## 0.3.0 / 2022-07-27

* Add dependabot
* Add to GitHub actions
* Remove travis
* Add Ruby style guide and linter
* Update badge links in readme

## 0.2.2 / 2018-02-27

* Update gemspec requirement to 0.26 for logstash-logger

## 0.2.1 / 2018-02-27

* Update logstash-logger gem dependeny to 0.26.1
