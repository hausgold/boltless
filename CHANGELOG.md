### next

* TODO: Replace this bullet point with an actual description of a change.

### 2.16.0 (28 December 2026)

* Added Ruby 4.1 support ([#33](https://github.com/hausgold/boltless/pull/33))

### 2.15.0 (28 September 2026)

* Upgraded the simplecov gem to 1.3 ([#32](https://github.com/hausgold/boltless/pull/32))

### 2.14.0 (16 September 2026)

* Upgraded the http gem to 6.0 ([#31](https://github.com/hausgold/boltless/pull/31))

### 2.13.0 (27 August 2026)

* Corrected some RuboCop glitches ([#30](https://github.com/hausgold/boltless/pull/30))

### 2.12.0 (5 August 2026)

* Corrected some RuboCop glitches ([#29](https://github.com/hausgold/boltless/pull/29))

### 2.11.1 (14 July 2026)

* Corrected some RuboCop glitches ([#28](https://github.com/hausgold/boltless/pull/28))

### 2.11.0 (20 May 2026)

* Corrected some RuboCop glitches ([#27](https://github.com/hausgold/boltless/pull/27))

### 2.10.1 (5 May 2026)

* Corrected the readme

### 2.10.0 (4 May 2026)

* Dropped connection_pool 2.x support ([#26](https://github.com/hausgold/boltless/pull/26))
* Dropped Ruby 3.x and Rails <8.1 support ([#25](https://github.com/hausgold/boltless/pull/25))

### 2.9.0 (16 March 2026)

* Corrected some RuboCop issues ([#24](https://github.com/hausgold/boltless/pull/24))

### 2.8.0 (18 February 2026)

* Dropped 3rd-level gem dependencies which are not directly used
  by this gem ([#23](https://github.com/hausgold/boltless/pull/23))

### 2.7.0 (3 February 2026)

* Added support for `connection_pool` 3.0 ([#22](https://github.com/hausgold/boltless/pull/22))

### 2.6.0 (28 January 2026)

* Dropped Rails 7.1 support ([#21](https://github.com/hausgold/boltless/pull/21))

### 2.5.0 (19 January 2026)

* Corrected some Rubocop glitches

### 2.4.0 (7 January 2026)

* Upgraded to Ubuntu 24.04 on Github Actions ([#20](https://github.com/hausgold/boltless/pull/20))
* Migrated to hausgold/actions@v2 ([#19](https://github.com/hausgold/boltless/pull/19))

### 2.3.0 (26 December 2025)

* Added Ruby 4.0 support ([#18](https://github.com/hausgold/boltless/pull/18))
* Dropped Ruby 3.2 and Rails 7.1 support ([#17](https://github.com/hausgold/boltless/pull/17))

### 2.2.0 (19 December 2025)

* Migrated to a shared Rubocop configuration for HAUSGOLD gems ([#16](https://github.com/hausgold/boltless/pull/16))

### 2.1.0 (23 October 2025)

* Added support for Rails 8.1 ([#14](https://github.com/hausgold/boltless/pull/14))
* Switched from `ActiveSupport::Configurable` to a custom implementation based
  on `ActiveSupport::OrderedOptions` ([#15](https://github.com/hausgold/boltless/pull/15))

### 2.0.0 (28 June 2025)

* Corrected some RuboCop glitches ([#12](https://github.com/hausgold/boltless/pull/12))
* Drop Ruby 2 and end of life Rails (<7.1) ([#13](https://github.com/hausgold/boltless/pull/13))

### 1.6.1 (21 May 2025)

* Corrected some RuboCop glitches ([#10](https://github.com/hausgold/boltless/pull/10))
* Upgraded the rubocop dependencies ([#11](https://github.com/hausgold/boltless/pull/11))

### 1.6.0 (30 January 2025)

* Added all versions up to Ruby 3.4 to the CI matrix ([#9](https://github.com/hausgold/boltless/pull/9))

### 1.5.1 (17 January 2025)

* Added the logger dependency ([#8](https://github.com/hausgold/boltless/pull/8))

### 1.5.0 (3 January 2025)

* Raised minimum supported Ruby/Rails version to 2.7/6.1 ([#7](https://github.com/hausgold/boltless/pull/7))

### 1.4.4 (15 August 2024)

* Just a retag of 1.4.1

### 1.4.3 (15 August 2024)

* Just a retag of 1.4.1

### 1.4.2 (9 August 2024)

* Just a retag of 1.4.1

### 1.4.1 (9 August 2024)

* Added API docs building to continuous integration ([#6](https://github.com/hausgold/boltless/pull/6))

### 1.4.0 (8 July 2024)

* Moved the development dependencies from the gemspec to the Gemfile ([#4](https://github.com/hausgold/boltless/pull/4))
* Dropped support for Ruby <2.7 ([#5](https://github.com/hausgold/boltless/pull/5))

### 1.3.0 (24 February 2023)

* Added support for Gem release automation

### 1.2.0 (18 January 2023)

* Bundler >= 2.3 is from now on required as minimal version ([#2](https://github.com/hausgold/boltless/pull/2))
* Dropped support for Ruby < 2.5 ([#2](https://github.com/hausgold/boltless/pull/2))
* Dropped support for Rails < 5.2 ([#2](https://github.com/hausgold/boltless/pull/2))
* Updated all development/runtime gems to their latest
  Ruby 2.5 compatible version ([#2](https://github.com/hausgold/boltless/pull/2))

### 1.1.0 (21 September 2022)

* Added a raw response handler hook which allows to check/modify the neo4j
  response body before it gets JSON parsed
  (`Boltless.configuration.raw_response_handler`) ([#1](https://github.com/hausgold/boltless/pull/1))

### 1.0.0 (15 August 2022)

* Initial gem implementation
* Full support for the neo4j HTTP API/Cypher transaction API
* Added helpers to build injection-free Cypher statements
* Documented the whole gem and all its features
