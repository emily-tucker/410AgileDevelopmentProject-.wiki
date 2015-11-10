TokensToQuestion Documentation (This is also in the TokensToQuestion File)

* TokensToQuestion is a class that doesn't have a constructor, that is private, and a main method. A bit like Tokenizer.
* It takes a stream of tokens (a sentence), and then tries to process what kind of question is being asked.
* It returns a string at the moment, because that's what the user is going to expect. Imagine this plugged right into the UI.
* That will probably change, though, because I have no clue how the architecture of this project is going to turn out. This looks at the structure of a question.
* Like, if it's a who, what, where, when question.
* Obviously we can't answer every question- WHY questions are right out. As are oddly-worded ones. In the future, we'll be able to recognize questions that start with verbs. Specifically, IS-verbs. Is, are, was, etc. We don't do that yet.
