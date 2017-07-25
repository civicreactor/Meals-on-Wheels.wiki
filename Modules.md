The application is divided in two modules:

* client
* server


### Client
The Client module represents the front-end part.
It is build respecting the patterns dictated by the Angular2 framework dividing responsibilities and organizing the code in the following packages:

- Components 
- Services
- Models

### Server
The Server module represents the back-end part.
As already mentioned, it is built following the [MVC](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) pattern and the way it has been put in place is via the following packages:

- Controllers
- Facades
- Services
- Daos

To help maintaining the decoupling of each layer, two sets of [Pojo](https://en.wikipedia.org/wiki/Plain_old_Java_object)s have been created so that the Model and the View are truly independent. The two sets of [Pojo](https://en.wikipedia.org/wiki/Plain_old_Java_object)s are in the following packages and the way they are used can be seen in the diagram below:

- Dtos
- Models








