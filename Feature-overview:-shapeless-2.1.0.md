## Contents
+ [Operations on HLists/records/Coproducts/unions/Tuples/products](./Feature-overview:-shapeless-2.1.0#operations-on-hlistsrecordscoproductsunionstuplesproducts)


All the examples below assume you have previously imported shapeless.\_

See also the [[feature overview for shapeless 2.0.0|Feature-overview:-shapeless-2.0.0]].

### Operations on HLists/records/Coproducts/unions/Tuples/products

shapeless provides a broad range of operations on `HLists`s, `Coproduct`s, shapeless records and unions,
standard Scala tuples and other Scala types which are subtypes of the Scala `Product` type. As of
shapeless 2.1.0 the range of operations available for `Coproduct`s has been significantly expanded and
made more consistent with those available for `HList`s. The observation that it is possible to find a
`Coproduct` operation corresponding to every `HList` operation underpins work that will be done in
shapeless 3.0.0.

|                     |  HList   |  record  |  Coproduct  |  union   |  tuple   |  product  |
|:--------------------|----------|----------|-------------|----------|----------|-----------|
| ::                  | &#10004; |          |             |          |          |           |
| +:                  | &#10004; |          |             |          | &#10004; |           |
| :+                  | &#10004; |          |             |          | &#10004; |           |
| ++, :::             | &#10004; |          |             |          | &#10004; |           |
| ++:                 | &#10004; |          |             |          | &#10004; |           |
| +                   |          | &#10004; |             |          |          |           |
| -                   |          | &#10004; |             |          |          |           |
| align               | &#10004; |          | &#10004;    |          |          |           |
| apply               | &#10004; |          |             |          | &#10004; |           |
| at                  | &#10004; | &#10004; | &#10004;    |          | &#10004; |           |
| collect             | &#10004; |          | &#10004;    |          | &#10004; |           |
| deembed             |          |          | &#10004;    |          |          |           |
| drop                | &#10004; |          | &#10004;    |          | &#10004; |           |
| embed               |          |          | &#10004;    |          |          |           |
| extendLeft          |          |          | &#10004;    |          |          |           |
| extendLeftBy        |          |          | &#10004;    |          |          |           |
| extendRight         |          |          | &#10004;    |          |          |           |
| extendRightBy       |          |          | &#10004;    |          |          |           |
| fieldAt             |          | &#10004; |             |          |          |           |
| filter              | &#10004; |          | &#10004;    |          | &#10004; |           |
| filterNot           | &#10004; |          | &#10004;    |          | &#10004; |           |
| flatMap             | &#10004; |          | &#10004;    |          | &#10004; |           |
| fold                |          |          | &#10004;    |          |          |           |
| foldLeft            | &#10004; |          |             |          | &#10004; |           |
| foldMap             | &#10004; |          |             |          | &#10004; |           |
| foldRight           | &#10004; |          |             |          | &#10004; |           |
| get/apply           |          | &#10004; |             | &#10004; |          |           |
| head                | &#10004; |          | &#10004;    |          | &#10004; |           |
| init                | &#10004; |          | &#10004;    |          | &#10004; |           |
| keys                |          | &#10004; |             | &#10004; |          |           |
| last                | &#10004; |          | &#10004;    |          | &#10004; |           |
| length              | &#10004; |          | &#10004;    |          | &#10004; | &#10004;  |
| map                 | &#10004; |          | &#10004;    |          | &#10004; |           |
| mapCons             | &#10004; |          |             |          |          |           |
| mapConst            | &#10004; |          |             |          | &#10004; |           |
| mapValues           |          | &#10004; |             | &#10004; |          |           |
| merge               |          | &#10004; |             |          |          |           |
| mkString            | &#10004; |          |             |          | &#10004; |           |
| partition           | &#10004; |          | &#10004;    |          |          |           |
| patch               | &#10004; |          |             |          | &#10004; |           |
| permutations        | &#10004; |          |             |          | &#10004; |           |
| productElements     |          |          |             |          | &#10004; | &#10004;  |
| record              |          | &#10004; |             |          |          |           |
| reduceLeft          | &#10004; |          |             |          | &#10004; |           |
| reduceRight         | &#10004; |          |             |          | &#10004; |           |
| remove              |          | &#10004; |             |          |          |           |
| removeAll           | &#10004; |          |             |          | &#10004; |           |
| removeElem          | &#10004; |          | &#10004;    |          | &#10004; |           |
| renameField         |          | &#10004; |             |          |          |           |
| replace             | &#10004; |          |             |          | &#10004; |           |
| replaceType         | &#10004; |          |             |          | &#10004; |           |
| reverse             | &#10004; |          | &#10004;    |          | &#10004; |           |
| reverse\_:::        | &#10004; |          |             |          | &#10004; |           |
| reverse_split       | &#10004; |          |             |          | &#10004; |           |
| reverse_splitLeft   | &#10004; |          |             |          | &#10004; |           |
| reverse_splitRight  | &#10004; |          |             |          | &#10004; |           |
| rotateLeft          | &#10004; |          | &#10004;    |          | &#10004; |           |
| rotateRight         | &#10004; |          | &#10004;    |          | &#10004; |           |
| runtimeLength       | &#10004; |          |             |          |          |           |
| scanLeft            | &#10004; |          |             |          | &#10004; |           |
| scanRight           | &#10004; |          |             |          | &#10004; |           |
| select              | &#10004; |          | &#10004;    |          | &#10004; |           |
| split               | &#10004; |          | &#10004;    |          | &#10004; |           |
| splitLeft           | &#10004; |          |             |          | &#10004; |           |
| splitRight          | &#10004; |          |             |          | &#10004; |           |
| tail                | &#10004; |          | &#10004;    |          | &#10004; |           |
| take                | &#10004; |          | &#10004;    |          | &#10004; |           |
| to                  | &#10004; |          |             |          | &#10004; | &#10004;  |
| toArray             | &#10004; |          |             |          | &#10004; |           |
| toHList             |          |          |             |          |          | &#10004;  |
| toList              | &#10004; |          |             |          | &#10004; |           |
| toMap               |          | &#10004; |             | &#10004; |          | &#10004;  |
| toRecord            |          |          |             |          |          | &#10004;  |
| toSized             | &#10004; |          |             |          | &#10004; | &#10004;  |
| toTuple             |          |          |             |          |          | &#10004;  |
| transpose           | &#10004; |          |             |          | &#10004; |           |
| tupled              | &#10004; |          |             |          |          |           |
| unify               | &#10004; |          | &#10004;    |          | &#10004; |           |
| unifySubtypes       | &#10004; |          |             |          | &#10004; |           |
| union               |          |          |             | &#10004; |          |           |
| unzip               | &#10004; |          |             |          | &#10004; |           |
| updateWith          | &#10004; | &#10004; |             |          | &#10004; |           |
| updated             |          | &#10004; |             |          |          |           |
| updatedAt           | &#10004; |          |             |          | &#10004; |           |
| updatedElem         | &#10004; |          |             |          | &#10004; |           |
| updatedType         | &#10004; |          |             |          | &#10004; |           |
| values              |          | &#10004; |             | &#10004; |          |           |
| zip                 | &#10004; |          |             |          | &#10004; |           |
| zipApply            | &#10004; |          |             |          | &#10004; |           |
| zipConst            | &#10004; |          |             |          | &#10004; |           |
| zipOne              | &#10004; |          |             |          | &#10004; |           |
| zipWith             | &#10004; |          |             |          |          |           |
| zipWithKeys         | &#10004; |          | &#10004;    |          |          |           |
