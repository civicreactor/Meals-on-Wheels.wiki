## Modules
The project is divided in two distinct modules

* client
* server


### Client
TODO

### Server
The Server module represents the back-end part.
As already mentioned, it is built following the MVC pattern and the way it has been put in place is via the following packages:

- Controllers
- Facades
- Services
- Daos

To help maintaining the decoupling of each layer, two sets of [pojos](https://en.wikipedia.org/wiki/Plain_old_Java_object) have been created so that the Model and the View are truly independent. The two sets of [pojos](https://en.wikipedia.org/wiki/Plain_old_Java_object) are in the following packages and the way they are used can be seen in the diagram below:

- Dtos
- Models








