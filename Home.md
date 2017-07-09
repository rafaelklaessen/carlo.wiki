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