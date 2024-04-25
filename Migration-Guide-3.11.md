:toc:

[NOTE]
====
We highly recommend the use of https://quarkus.io/guides/update-quarkus[`quarkus update`] to update to a new version of Quarkus.

Items marked below with :gear: :white_check_mark: are automatically handled by https://quarkus.io/guides/update-quarkus[`quarkus update`].
====

[[elasticsearch-opensearch]]
== Elasticsearch/OpenSearch

[[elasticsearch-opensearch-dev-services]]
=== Dev Services

The Elasticsearch/OpenSearch Dev Services now default to starting:

* Elasticsearch 8.13, instead of 8.12 previously
* OpenSearch 2.13, instead of 2.11 previously

To force the use of a specific distribution (Elasticsearch vs. OpenSearch) or version, https://quarkus.io/guides/elasticsearch-dev-services#configuring-the-image[configure the container image explicitly].

