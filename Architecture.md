This will be where I lay down my architectures for the program as it progresses.

![Current Architecture](http://wiki.western.edu/mcis/images/1/10/Architecture4.jpg)


Token
* String type
* String data

InOut
* Scanner scan
* QueryBuilder qb
* static void main(String [])
* void Display()

FactFactory
* Fact newFact(Token[])

FactHeapFactory
* File f = Our_Data.somethingorother
* FactHeap newHeap(Fact)

QueryBuilder
* FactFactory ff
* TokenstoQuestion ttq
* Fact f
* MovieSearcher ms
* String getAnswer()
* void update(TokenStream)

MovieSearcher
* Fact f
* FactHeapFactory fhf
* void query(Fact f)

Fact
* Token [] fact
* Token [] query
* Token unknown
* Token getUnknown()
* void setQuery()
* boolean matchesQuery(Token [])

FactHeap
* ArrayList<Token[]>
* search(Token[], Token)

Our_Data
* MovieID
* Characters
* Actors
* Synopsis

Data Condenser
*    Takes the raw data files, merges them into one, tokenizes the data (Tokenizer), builds facts from the synopsis (FactBuilder), and writes these all to Our_Data from highest grossing to lowest grossing(Needs writing)