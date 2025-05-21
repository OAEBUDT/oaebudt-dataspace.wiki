This section provides a user guide on how a participant in the OAEBUDT dataspace uses the APIs of their connector to publish report. It explains the entire process—from preparing the report, creating an asset that describes it, and pushing the asset into the dataspace, to enabling other participants to fetch their federated catalogs and discover the published assets. 

Since OAEBUDT dataspace connectors are based on [Eclipse Dataspace Components](https://projects.eclipse.org/projects/technology.edc) (EDC), this guide aligns with the data exchange processes defined by the framework (EDC).

There are two ways to publish a report using the connectors supported by OAEBUDT for the scope of the PoC:

Web-hosted report:
The publisher can host the report on their own web server and then create an asset representing it. This asset will contain metadata describing the report, along with a data address (i.e., the report URL) that points to the hosted file. The data address is only shared with the recipient once a contract negotiation is successfully completed—it is not exposed during the catalog discovery phase.

File-based report:
Alternatively, the report can be provided as a file rather than being hosted online. In this case, the publisher uploads the file directly into the dataspace through an API call. The request includes both the file and its associated metadata in the body of the API call.

