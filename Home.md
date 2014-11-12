# dustjs-helpers

This repository holds context helpers for Dust.

Context helpers are augments to the core Dust template syntax. It's possible to write your own helpers and extend the functionality of Dust's templating system.

The helpers we provide as part of this repository fulfill some of the most common use cases encountered while using Dust. We provide official support for these helpers as part of the core Dust library.

## Versioning

The helpers addon package is published on npm as `dustjs-helpers`. Its version number tracks the main `dustjs-linkedin` package in the following manner:

> `dustjs-helpers` **1.X** supports `dustjs-linkedin` **2.X** and **2.X+1**.
> For example, `dustjs-helpers` **1.5** supports `dustjs-linkedin` **>= 2.5.0 < 2.7**

### Deprecating Functionality

We follow a policy of deprecating a feature in a minor version, and then removing the feature in the next minor version. Deprecated features will be surfaced via the changelog and will throw a log WARN when they are used.

> For example, a feature that is present in `dustjs-helpers` **1.4** could be deprecated in **1.5**
> and removed no earlier than **1.6**. This means that any non-deprecated feature you are using with
> a given Dust version is guaranteed to exist for the entire life of that Dust version.

***

[How to Contribute](Contributing)