Preview features are new features that are candidates for a future <abbr title="Generally Available">GA</abbr> status.

This enables users to try the feature out and maintainers to refine and update it. Preview features are not considered to be experimental, temporary or unstable. However, they may change more rapidly, without following the usual deprecation cycle.

Most preview features are expected to be granted the GA status unless some unexpected conditions arise. Due to the increased flexibility of the preview status, user feedback is encouraged so that it can be considered before
the GA status.

Every feature gets a dedicated GitHub Discussion at https://github.com/neo4j/neo4j-python-driver/discussions/categories/preview-features where users can share their initial impressions and thoughts.


## Currently in Preview
### HTTP Query API support

 * Introduced: `6.4.0`
 * Stable since: not yet

https://github.com/neo4j/neo4j-python-driver/discussions/1358

### GQL errors

 * Introduced: `5.26.0`
 * Stable since: not yet

Expose `GQLSTATUS`es in errors.

Feedback is collected in: https://github.com/neo4j/neo4j-python-driver/discussions/1113


## Formerly in Preview
### GQL compliant statuses in `ResultSummary`

 * Introduced: `5.22.0`
 * Stable since: `6.0.0`

Expose `GQLSTATUS`es for successful queries.

Feedback was collected in: https://github.com/neo4j/neo4j-python-driver/discussions/1067

### Convenient DBMS notifications

 * Introduced: `5.21.0`
 * Stable since: `6.0.0`

Provides a more convenient way of consuming server-side notifications (including warnings).

Feedback was collected in: https://github.com/neo4j/neo4j-python-driver/discussions/1064

### mTLS for 2FA

 * Introduced: `5.19.0`
 * Stable since: `5.27.0`

Allows the driver to use client side certificates (mutual TLS) as a seconds authentication factor.

Feedback was collected in: https://github.com/neo4j/neo4j-python-driver/discussions/1031

### Re-Authentication

 * Introduced: `5.8.0`
 * Stable since: `5.14.0`

Contains two closely related features:
 * auth rotation: changing the authentication information using auth managers without having to re-instantiate the driver
 * session auth/user switching: changing the authentication information for only one session

Feedback was collected in: https://github.com/neo4j/neo4j-python-driver/discussions/921

### `driver.execute_query`

 * Introduced: `5.5.0`
 * Stable since: `5.8.0`

A simplified way of interacting with the driver that provides a better learning curve for new users but also reduce the needed boilerplate for many use-cases.

Feedback was collected in: https://github.com/neo4j/neo4j-python-driver/discussions/896