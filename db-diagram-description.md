We used [https://dbdiagram.io](https://dbdiagram.io) for generating the database datagram


```
//// -- LEVEL 1
//// -- Tables regarding the movies

Table Account as A {
  id int [pk, increment]
  email varchar
  additionalType varchar
  password varchar
}

Table UserAccount as UA {
  userId int [ref: > User.id]
  accountId int [ref: > Account.id]
}


Table Person as P {
  id int [pk, increment]
  familyName varchar
  givenName varchar
  additionalName varchar
  address varchar
  birthDate date
  gender varchar
  description text
  image varchar
  alternateName varchar
}

Table User as U {
  id int [pk, increment]
  personId int [ref: > Person.id]
  username varchar
  isAdmin boolean
  isActive boolean
  isDisabled boolean
  isDeleted boolean
}


//// -- LEVEL 2
//// -- Tables and References

Table Actor as A {
  id int [pk, increment]
  personId int [ref: > Person.id]
}

Table Director as D {
  id int [pk, increment]
  personId int [ref: > Person.id]
}

Table Movie as M {
  id int [pk, increment]
  isPartOf int [ref: > Movie.id]
  additionalType varchar
  headline varchar
  alternativeHeadlne varchar
  trailerURL varchar
  about text
  abstract text
  musicBy varchar
  producer varchar
  duration int
  datePublished date
  locationCreated varchar
  contentRating varchar
  copyrightHolder varchar
  copyrightYear varchar
  creator varchar
  inLanguage varchar
  isFamilyFriendly boolean
  keywords varchar
  dateCreated date
  dateModified date
}

Table DirectsMovie as DM {
  directorId int [ref: > Director.id]
  movieId int [ref: > Movie.id]
}

Table ParticipatesInMovie as PIM {
  actorId int [ref: > Actor.id]
  movieId int [ref: > Movie.id]
}


//// -- LEVEL 3
//// -- Tables regarding user actions around movies

Table UserRating as UR {
  auhtorId int [ref: > User.id]
  reviewAspect int [ref: > Movie.id]
  ratingValue int
}

Table UserComment as UC {
  id int [pk, increment]
  creator int [ref: > User.id]
  about int [ref: > Movie.id]
  commentText Text
  dateCreated date
  dateModified date
}

Table MovieList as ML {
  id int [pk, increment]
  owner int [ref: > User.id]
  itemListOrder varchar
  numberOfItems int
  alternateName varchar
  additionalType varchar
  headline varchar
  description text
}

Table MovieListItem as MLI {
  parentList int [ref: > MovieList.id]
  item int [ref: > Movie.id]
  order int
}


//// -- LEVEL 4
//// -- Tables regarding polls

Table Question as Q {
  id int [ pk, increment]
  additionalType varchar
  alternateName varchar
  title varchar
  description text
  startDate date
  endDate date
  datePublished date
  optionSet text
}

Table VoteAction as VA {
  agent int [ref: > User.id]
  target int [ref: > Question.id]
  object int
  dateCreated date
  dateModified date
}

//// -- LEVEL 5
//// -- Tables regarding movies extras

Table Event as E {
  id int [ pk, increment]
  additionalType varchar
  alternateName varchar
  headline varchar
  alternativeHeadlne varchar
  description varchar
  image varchar
  url varchar
  organizer varchar
  doorTime date
  startDate date
  endDate date
  duration time
  eventAttendanceMode varchar
  eventStatus varchar
  inLanguage varchar
  isAccessibleForFree boolean
  location varchar
  maximumAttendeeCapacity int
}

Table EventRelationToMovie as ERTM {
  eventId int [ref: > Event.id]
  movie int [ref: > Movie.id]
}

Table Product as P {
  id int [pk, increment]
  headline varchar
  description varchar
  image varchar
  url varchar
}

Table ProductRelationToMovie as PRTM {
  productId int [ref: > Product.id]
  movieId int [ref: > Movie.id]
}
```