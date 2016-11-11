<br>
Every multi-tenant platform requires flexible, fine-grained authorization support.

####Authorization
This service helps to determine if a user has the privilege to access a resource.
Entities involved in the hierarchy of resource ownership are:

#####Terms
user - an entity that uses a resource (an user can belong to multiple groups)
group - a logical collection of users
global - every user is part of the global namespace

#####Rule Evaluation
Each resource request is accompanied by a x-user / x-api-key, which identifies the entity making the request. Upon receiving request, all the allowed resource privileges for the user is determined:

    allowed_res(user) =  res(global) + res(user_group) + res(user)
<br>where res(x): returns the allowed resources for user/group 'x'

####Implementation
We have used routing framework offered by [akka http](http://doc.akka.io/docs/akka-http/current/scala/http/index.html) and the [routing-dsl](http://doc.akka.io/docs/akka-http/current/scala/http/routing-dsl/overview.html).
Routing dsl comprises of route-directives. Custom path-directives has been used to identify and regulate access to each server-side resource (identified by it's unique resource identifier)
