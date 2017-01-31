Releasing geckodriver is ridiculously easy because most of the heavy lifting is taken care of by our [CI system on Travis](https://travis-ci.org/mozilla/geckodriver).  When you tag a commit with `vX.Y.Z`, this will trigger [a special post-build path](https://github.com/mozilla/geckodriver/blob/master/build.sh#L159) to compile release builds and make release packages.  These packages will then be [uploaded to GitHub as a new release](https://github.com/mozilla/geckodriver/blob/master/.travis.yml#L78).

To release a new version of geckodriver, follow these simple steps:

## 1. Update the change log

geckodriver contains a [CHANGES.md](https://github.com/mozilla/geckodriver/blob/master/CHANGES.md) file that lists all notable changes.  Many users of geckodriver rely on this, so it’s important that you make it **relevant to end-users**.  It is good practice to also include relevant information from [webdriver-rust](https://github.com/mozilla/webdriver-rust)’s and [rust-mozrunner](https://github.com/jgraham/rust_mozrunner)’s commit logs.

## 2. Update libraries

Make relevant changes to [Cargo.toml](https://github.com/mozilla/geckodriver/blob/master/Cargo.toml) to upgrade libraries.  Run `cargo build` and check in the _Cargo.lock_ file.  Make updating dependencies a separate commit.  When you upgrade webdriver-rust, in particular, it’s a good idea to mention the version number.

## 3. Bump the version number

Bump the version number in [Cargo.toml](https://github.com/mozilla/geckodriver/blob/master/Cargo.toml) to the next version.  The geckodriver project follows [semantic versioning](http://semver.org/) so it’s a good idea to familiarise yourself with that before deciding on the version number.

After you’ve changed the version number, run `cargo build`, **and check in the updated _Cargo.lock_ file**.

## 4. Tag the release

Run the following command:

    % git tag -a 'vX.Y.Z'

Write the following in the annotation:

    Tagging release vX.Y.Z

## 5. Push to GitHub

Run:

    % git push
    % git push --tags

## 6. Update the release description

Copy the [Markdown from the raw change log](https://raw.githubusercontent.com/mozilla/geckodriver/master/CHANGES.md) into the [description of the latest release](https://github.com/mozilla/geckodriver/releases).  This will highlight for the end-users what changes were made in that particular package.

Congratulations! You’ve released geckodriver!

## Future work

In the future, we intend to [sign releases](https://github.com/mozilla/geckodriver/issues/292) so that they are verifiable.