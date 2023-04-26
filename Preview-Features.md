Preview features are new features that are candidates for a future <abbr title="Generally Available">GA</abbr> status.

This enables users to try the feature out and maintainers to refine and update it. Preview features are not considered to be experimental, temporary or unstable. However, they may change more rapidly, without following the usual deprecation cycle.

Most preview features are expected to be granted the GA status unless some unexpected conditions arise. Due to the increased flexibility of the preview status, user feedback is encouraged so that it can be considered before
the GA status.

Every feature gets a dedicated GitHub Discussion at https://github.com/neo4j/neo4j-python-driver/wiki/preview-features where users can
share their initial impressions and thoughts.


## Currently in Preview
### `driver.execute_query`

 * Introduced: `5.5.0`
 * Stable since: *not yet* (scheduled for `5.8.0`)

A simplified way of interacting with the driver that provides a better learning curve for new users but also reduce the needed boilerplate for many use-cases.

Feedback is welcome: https://github.com/neo4j/neo4j-python-driver/discussions/896


## Formerly in Preview