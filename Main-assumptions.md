* Everything is an Resource. 
* Each Resource has its properties and an independent Query object. Each query object is custom but aligned with common rules.
* Resources can have hierarchical/nested (not just plain) structure if it are a part of its resources itself and don’t exist independently as separate resources. 
* All resources are independent but can have parent-child relationships.
* It is needed to do CRUD operations on resources. 
* It is needed to do ordering, querying, paging, selecting of resources on the GET operation. We don’t support filtering as we have an independent Query object.
* It is needed to GET child resources via parent.
* It is needed to GET parent and child resources in one call. The independent  common Expand object will reflect above model.
* It is needed to perform actions on resources. It will be treated like a sub-resource with  RESTful principles. BATCH will be used to perform multiple operations per a call.
* It is needed to do BATCH (multiple HTTP requests in one call) CRUD operations.
* It is needed to support HATEOAS
* It is needed to design and implement MS .NET Core / MS .NET Client based on this API 
