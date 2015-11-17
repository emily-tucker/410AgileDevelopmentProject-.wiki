This will be where I lay down my architectures for the program as it progresses.

![Current Architecture](http://wiki.western.edu/mcis/images/1/10/Architecture4.jpg)


Token
* String type
* String data

InOut
* Scanner scan
* QueryBuilder qb
* static void main(String [])
* void Display() - Will set everything off

FactFactory
* Fact newFact(Token[])

FactHeapFactory
* File f = Our_Data.somethingorother
* FactHeap newHeap(Fact) - Returns a FactHeap containing facts in a structure denoted by the incoming fact.

QueryBuilder
* FactFactory ff - FactBuilder
* TokenstoQuestion ttq
* Fact f
* MovieSearcher ms
* String getAnswer() - Called by the I/O
* void update(TokenStream)

MovieSearcher
* Fact f
* FactHeapFactory fhf
* void query(Fact f) - Called somewhere in our QueryBuilder

Fact
* Token [] fact - The only part filled by the constructor
* Token [] query
* Token unknown 
* Token getUnknown() 
* void setQuery() - Used by TokenstoQuestion to make a query from a given fact type.  Also sets the unknown.
* boolean matchesQuery(Token []) - Used by FactHeap to match our query to one of its facts

FactHeap
* ArrayList<Token[]>
* search(Token[], Token)

Our_Data
* MovieID
* Characters
* Actors
* Synopsis built of a representation of facts.  <{type, data}, {type, data}, {type, data}>

Data Condenser
*    Takes the raw data files, merges them into one, tokenizes the data (Tokenizer), builds facts from the synopsis (FactBuilder), and writes these all to Our_Data from highest grossing to lowest grossing(Needs writing)