# The concept behind it
The Bellettrie administration System needs to know about different books, and book-series. This is for three main reasons:

1. Members want to find specific books, and browse the Catalog. This is both for looking through the information, and to feed the book-search code.
2. The series-information is used to put books of the same series next to each other on the shelf (by having their book-codes start with the same prefix). Example: SF-T-37-lr is the prefix by which all lord of the rings books are registered.
3. The information is used by the books-committee to keep track of what we already have, and to know what to buy.

# The current Data Model
```mermaid

classDiagram
    Work <|-- SubWork
    Publication <-- Item
    Publication <-- WorkInPublication
    Item: BookCode
    Work <|-- Publication
    Work <-- WorkInSeries
    SeriesNode <|-- WorkInSeries
    SeriesNode <|-- Series
    SeriesNode --> Series
    Series <|-- CreatorToSeries
    Creator <|-- CreatorToSeries
        SubWork <-- WorkInPublication

    Series: BookCode
    Series: Title
    Series: SubTitle
    Work : Title
    Work : SubTitle
    Work <-- CreatorToWork
    CreatorToWork --> Creator
    Creator: FirstName
    Creator: LastName

```

# Improved Data Model


```mermaid
classDiagram
    Work <|-- Series
    Work <|-- Publication
    Publication <-- Item
    Item: BookCode
    Series: BookCode
    Work : Title
    Work : SubTitle
    Work <-- CreatorToWork
    CreatorToWork --> Creator
    Creator: FirstName
    Creator: LastName
    Work <-- WorkRelation
    Work <-- WorkRelation
    WorkRelation: Type
    WorkRelation: positionNumeric
    WorkRelation: positionText
```