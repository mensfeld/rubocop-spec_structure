# rubocop-spec_structure

[![CI](https://github.com/mensfeld/rubocop-spec_structure/actions/workflows/ci.yml/badge.svg)](https://github.com/mensfeld/rubocop-spec_structure/actions/workflows/ci.yml)

RuboCop plugin to enforce spec file structure conventions. Ensures that source files have corresponding spec files and vice versa.

## Installation

Add to your `Gemfile`:

```ruby
gem 'rubocop-spec_structure'
```

## Usage

Add to your `.rubocop.yml`:

```yaml
plugins:
  - rubocop-spec_structure
```

## Cops

### SpecStructure/SpecFileExists

Checks that source files in configured directories have corresponding spec files.

For a file `lib/foo/bar.rb`, expects `spec/lib/foo/bar_spec.rb` to exist.

For a file `app/models/user.rb`, expects `spec/app/models/user_spec.rb` to exist. The source directory stays in the spec path, so the rspec-rails layout (`spec/models/user_spec.rb`) does not match.

**Configuration:**

```yaml
SpecStructure/SpecFileExists:
  Enabled: true
  SourceDirectories:
    - lib
    - app
  SpecDirectory: spec
  Include:
    - '**/*.rb'
  Exclude:
    - 'spec/**/*'
    - 'test/**/*'
    - 'vendor/**/*'
```

### SpecStructure/SourceFileExists

Checks that spec files have corresponding source files (detects orphan specs).

For a file `spec/lib/foo/bar_spec.rb`, expects `lib/foo/bar.rb` to exist.

**Configuration:**

```yaml
SpecStructure/SourceFileExists:
  Enabled: true
  SourceDirectories:
    - lib
    - app
  SpecDirectory: spec
  Include:
    - 'spec/**/*_spec.rb'
  Exclude: []
```

`Include` does not follow `SpecDirectory`. If you change `SpecDirectory`, set a matching `Include`, or this cop does not check the spec files in that directory:

```yaml
SpecStructure/SourceFileExists:
  SpecDirectory: test
  Include:
    - 'test/**/*_spec.rb'
```

## Example Configuration

```yaml
plugins:
  - rubocop-spec_structure

# Exclude files that intentionally don't have specs
SpecStructure/SpecFileExists:
  inherit_mode:
    merge:
      - Exclude
  Exclude:
    - lib/my_gem/version.rb
    - lib/my_gem/railtie.rb

# Exclude support files and integration specs
SpecStructure/SourceFileExists:
  Exclude:
    - spec/support/**/*
    - spec/integrations/**/*
```

A custom `Exclude` replaces the default list. Without `inherit_mode: merge: [Exclude]`, `SpecFileExists` no longer excludes `spec/**/*`, `test/**/*` and `vendor/**/*`, and flags files such as `test/lib/foo.rb`.

## Result Cache

Both cops check whether another file exists, but RuboCop caches results per inspected file. After you add or remove a spec or source file, cached results can be stale: a fixed offense still shows, or a new one does not. Run `rubocop --cache false` to get the correct result.

## License

MIT License. See [LICENSE.txt](LICENSE.txt) for details.
