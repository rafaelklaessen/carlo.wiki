# Welcome to the Carlo wiki!

This is an overview of Carlo's functionality

## Setup
TODO: Add installation instructions

After the installation's done, init Firebase using:
```scala
import net.rk02.carlo.Firebase

val serviceAccount = new FileInputStream("service-account.json")
Firebase.init(serviceAccount, "ref-name", "dbSecret")
```

## Retrieving data
**Basic data retrieval**
```scala
val data = Firebase.get[Map[String, User]]("accounts/blockedusers") // Returns Future[Option[Map[String, User]]]

data onSuccess {
  case users => println(users)
}
```
**Data retrieval with filters**
```scala
val data = Firebase.getWithFilters[Map[String, User]]("users", "orderBy=\"$key\"&limitToFirst=1") // Returns Future[Option[Map[String, User]]]

data onSuccess {
  case firstUser => println(firstUser)
}
```
**Shallow data retrieval**
```scala
val data = Firebase.getShallow("users") // Returns Future[Option[Map[String, Boolean]]]

data onSuccess {
  case shallowUsers => println(shallowUsers)
}
```
**Basic listener**
```scala
Firebase.listen("users") { dataSnaphot: DataSnapshot =>
  println(dataSnapshot.getValue)
}
```
## Advanced listeners
In order to use advanced listeners, you need to import the following:
```scala
import net.rk02.carlo.listeners.Listeners
import net.rk02.carlo.listeners.Listeners._
import net.rk02.carlo.listeners.CustomListeners
```
Then, the CustomListeners trait must be brought into scope by mixing it in:
```scala
object MyApp extends App with CustomListeners {
  /* ... */
}
```
Now you can use the custom listeners (see below)

**How to use advanced listeners**
```scala
// Normal Firebase DatabaseReference
val ref = FirebaseDatabase.getInstance.getReference("users")

ref.on(ValueChanged) { dataSnapshot: DataSnapshot =>
  println(dataSnapshot)
}

ref.on(ChildAdded) { dataSnapshot: DataSnapshot =>
  println(dataSnapshot)
}

ref.on(ChildChanged) { dataSnapshot: DataSnapshot =>
  println(dataSnapshot)
}

ref.on(ChildRemoved) { dataSnapshot: DataSnapshot =>
  println(dataSnapshot)
}

ref.on(ChildMoved) { dataSnapshot: DataSnapshot =>
  println(dataSnapshot)
}
```
Because the CustomListeners trait adds the .on() method to com.google.firebase.database.Query, you can use it on any DatabaseReference:
```scala
val ref = FirebaseDatabase.getInstance.getReference("users")

ref.orderByKey.limitToFirst(1).on(ValueChanged) { dataSnapshot: DataSnapshot =>
  println(dataSnapshot)
}
```
## Data saving
Data can be saved like this:
```scala
Firebase.save("users/john/email", "henk@kees.com")
```
But the normal way used in the admin SDK is also fine.

## Read more
See the [Firebase Admin SDK documentation](https://firebase.google.com/docs/database/admin/start) and the [Firebase REST API documentation](https://firebase.google.com/docs/database/rest/start) for more information.
