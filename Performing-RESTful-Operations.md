# Chapter 1. Performing RESTful Operations

OpenDJ lets you access directory data as [JSON](https://www.json.org/json-en.html) resources over HTTP. OpenDJ maps JSON resources onto LDAP entries. As a result, REST clients perform many of the same operations as LDAP clients with directory data.

This chapter demonstrates RESTful client operations by using the default configuration and sample directory data imported into OpenDJ directory server as described in ["To Import LDIF Data"](https://github.com/OpenIdentityPlatform/OpenDJ/wiki/Administration-Directory-Data#to-import-ldif-data) in the _Administration Guide_, from the LDIF file [[Example.ldif]].

> **Note**

> The default configuration has changed in OpenDJ 3.5. For details, [["Important Changes to Existing Functionality"]] in the _Release Notes_.

> If you are using OpenDJ 3.0, see [["Performing RESTful Operations (3.0)"]] and [[Appendix B, "REST to LDAP Configuration (3.0)"]] in the _Reference_.

In this chapter, you will learn how to use the OpenDJ REST API that provides access to directory data over HTTP. In particular, you will learn how to:

* [Create](#14-Creating-Resources) a resource that does not yet exist

* [Read](#14-Creating-Resources) a single resource

* [Update](#16-Updating-Resources) an existing resource

* [Delete](#17-Deleting-Resources) an existing resource

* [Patch](#18-Patching-Resources) part of an existing resource

* Perform a predefined [action](#19-Using-Actions)

* [Query](#110-Querying-Resource-Collections) a set of resources

* Work with other [MIME types](#111-Working-With-Alternative-Content-Types) for resources like photos

Before trying the examples, enable HTTP access to OpenDJ directory server as described in ["To Set Up REST Access to User Data"](https://github.com/OpenIdentityPlatform/OpenDJ/wiki/Administration-Connection-Handlers#to-set-up-rest-access-to-user-data) in the _Administration Guide_. (If you are using OpenDJ 3.0, see ["RESTful Client Access (3.0)"](https://github.com/OpenIdentityPlatform/OpenDJ/wiki/Administration-Connection-Handlers#59-restful-client-access-30) in the _Administration Guide_ instead.) The examples in this chapter use HTTP, but the procedure also shows how to set up HTTPS access to the server.

Interface stability: Evolving (See [[Section J.2, "Open Identity Platform Community Product Interface Stability"]] in the _Reference_.)

The OpenDJ REST API is built on a common Open Identity Platform Community HTTP-based REST API for interacting with JSON Resources. All APIs built on this common layer let you perform the following operations.

## 1.1. About Open Identity Platform Community Common REST

For many REST APIs that are not defined by external standards, Open Identity Platform Community products provide common ways to access web resources and collections of resources. This section covers what is common across products. Adapt the examples to your types of resources and to your deployment.

### 1.1.1. Common REST Resources

Servers generally return JSON-format resources, though resource formats can depend on the implementation.

Resources in collections can be found by their unique identifiers (IDs). IDs are exposed in the resource URIs. For example, if a server has a user collection under `/users`, then you can access a user at `/users/user-id`. The ID is also the value of the `_id` field of the resource.

Resources are versioned using revision numbers. A revision is specified in the resource's `_rev` field. Revisions make it possible to figure out whether to apply changes without resource locking and without distributed transactions.

### 1.1.2. Common REST Verbs

The common REST APIs use the following verbs, sometimes referred to collectively as CRUDPAQ. For details and HTTP-based examples of each, follow the links to the sections for each verb.

***
**Create**

Add a new resource.

This verb maps to HTTP PUT or HTTP POST.

For details, see [1.1.5, "Create"](#115-Create).
***

**Read**

Retrieve a single resource.

This verb maps to HTTP GET.

For details, see [1.1.6, "Read"](#116-Read).
***

**Update**

Replace an existing resource.

This verb maps to HTTP PUT.

For details, see [1.1.7, "Update"](#117-Update).
***

**Delete**

Remove an existing resource.

This verb maps to HTTP DELETE.

For details, see [1.1.8, "Delete"](#118-Delete).
***

**Patch**

Modify part of an existing resource.

This verb maps to HTTP PATCH.

For details, see [1.1.9, "Patch"](#119-Patch).
***

**Action**

Perform a predefined action.

This verb maps to HTTP POST.

For details, see [1.1.10, "Action"](#1110- Action).
***

**Query**

Search a collection of resources.

This verb maps to HTTP GET.

For details, see [1.1.11, "Query"](#1111-Query).
***

### 1.1.3. Common REST Parameters

Common REST reserved query string parameter names start with an underscore, `_`.

Reserved query string parameters include, but are not limited to, the following names:

`_action`

`_fields`

`_mimeType`

`_pageSize`

`_pagedResultsCookie`

`_pagedResultsOffset`

`_prettyPrint`

`_queryExpression`

`_queryFilter`

`_queryId`

`_sortKeys`

`_totalPagedResultsPolicy`

> **Note**

> Some parameter values are not safe for URLs, so URL-encode parameter values as necessary.

Continue reading for details about how to use each parameter.

### 1.1.4. Common REST Extension Points

The _action_ verb is the main vehicle for extensions. For example, to create a new user with HTTP POST rather than HTTP PUT, you might use `/users?_action=create`. A server can define additional actions. For example, `/tasks/1?_action=cancel`.

A server can define _stored queries_ to call by ID. For example, `/groups?_queryId=hasDeletedMembers`. Stored queries can call for additional parameters. The parameters are also passed in the query string. Which parameters are valid depends on the stored query.

### 1.1.5. Create

There are two ways to create a resource, either with an HTTP POST or with an HTTP PUT.

To create a resource using POST, perform an HTTP POST with the query string parameter `_action=create` and the JSON resource as a payload. Accept a JSON response. The server creates the identifier if not specified:

```bash
POST /users?_action=create HTTP/1.1
Host: example.com
Accept: application/json
Content-Length: ...
Content-Type: application/json
{ JSON resource }
```
  
To create a resource using PUT, perform an HTTP PUT including the case-sensitive identifier for the resource in the URL path, and the JSON resource as a payload. Use the `If-None-Match: *` header. Accept a JSON response:

```bash
PUT /users/some-id HTTP/1.1
Host: example.com
Accept: application/json
Content-Length: ...
Content-Type: application/json
If-None-Match: *
{ JSON resource }
```
  
The `_id` and content of the resource depend on the server implementation. The server is not required to use the `_id` that the client provides. The server response to the create request indicates the resource location as the value of the `Location` header.

If you include the `If-None-Match` header, its value must be `*`. In this case, the request creates the object if it does not exist, and fails if the object does exist. If you include the `If-None-Match` header with any value other than `*`, the server returns an HTTP 400 Bad Request error. For example, creating an object with `If-None-Match: revision` returns a bad request error. If you do not include `If-None-Match: *`, the request creates the object if it does not exist, and _updates_ the object if it does exist.

**Parameters**

You can use the following parameters:
***

**`_prettyPrint=true`**

Format the body of the response.
***

**`_fields=field[,field...]`**

Return only the specified fields in the body of the response.

The `field` values are JSON pointers. For example if the resource is `{"parent":{"child":"value"}}, parent/child` refers to the `"child":"value"`.
***

### 1.1.6. Read

To retrieve a single resource, perform an HTTP GET on the resource by its case-sensitive identifier `(_id)` and accept a JSON response:

```bash
GET /users/some-id HTTP/1.1
Host: example.com
Accept: application/json
```
  
**Parameters**

You can use the following parameters:
***

**`_prettyPrint=true`**

Format the body of the response.
***

**`_fields=field[,field...]`**

Return only the specified fields in the body of the response.

The `field` values are JSON pointers. For example if the resource is `{"parent":{"child":"value"}}, parent/child` refers to the `"child":"value"`.
***

**`_mimeType=mime-type`**

Some resources have fields whose values are multi-media resources such as a profile photo for example.

By specifying both a single _field_ and also the _mime-type_ for the response content, you can read a single field value that is a multi-media resource.

In this case, the content type of the field value returned matches the _mime-type_ that you specify, and the body of the response is the multi-media resource.

The `Accept` header is not used in this case. For example, `Accept: image/png` does not work. Use the `_mimeType` query string parameter instead.
***

