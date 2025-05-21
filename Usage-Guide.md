This section provides a user guide on how a participant in the OAEBUDT dataspace uses the APIs of their connector to publish report. It explains the entire process—from preparing the report, creating an asset that describes it, and pushing the asset into the dataspace, to enabling other participants to fetch their federated catalogs and discover the published assets. 

Since OAEBUDT dataspace connectors are based on [Eclipse Dataspace Components](https://projects.eclipse.org/projects/technology.edc) (EDC), this guide aligns with the data exchange processes defined by the framework (EDC).

There are two ways to publish a report using the connectors supported by OAEBUDT for the scope of the PoC:

> * Web-hosted report:
> The publisher can host the report on their own web server and create an asset representing it. This asset includes metadata describing the report, along with a data address (i.e., the report’s web address, e.g., [report.json](https://report.oaebudt.think-it.io/report.json)) that points to the hosted file. This data address is only shared with the recipient after a successful contract negotiation—it is not exposed during the catalog discovery phase. In this approach, any file format is supported, as the recipient accesses the report directly through the provided web link. The format itself doesn't matter—as long as the report is accessible and readable via the link.

> * File-based report:
> Alternatively, the report can be provided as a file rather than being hosted online. In this case, the publisher uploads the file directly into the dataspace through an API call. For now, only the JSON format is supported in this approach.

1. Web-hosted report:

