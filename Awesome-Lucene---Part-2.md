# Introduction
In the previous post [`TODO ADD LINK`], we looked at Particia Trie and its drawbacks for auto-complete search implementation and the how simple it was to create to an inverted index with Lucene and get the search up and running. 

In this post we shall dive deeper into Lucene in an effort to extract more performance for search and auto-complete.

# Analyzers, Tokenizers and Token Filters

Analyzers are used to break up text into strings that are used for indexing. When text is indexed, an inverted index is built. An inverted index is basically a dictionary (lookup table) of the strings in the text and the references to that text in the data store. Each analyzer is composed of one *Tokenizer* and zero or more *Token Filters*. When a query is performed, the text in the query is also analyzed and the strings are used to lookup the text in the inverted index.

Tokenizers break a string down into a stream of terms or tokens. The default tokenizer splits the string by punctuation or white space.

Token filters _transform_ the stream of tokens from the tokenizer. The filters can add, modify or delete tokens to the token stream. For example, a Synonym Filter adds synonyms of the tokens to the token stream, Lowercase Token Filter modifies the token and lowercases all characters and a Stop Token Filter deletes all the stop words from the token stream.

In the code above, we have used a `StandardAnalyzer` for analyzing the text that is being indexed. For autocomplete application, there are 2 specific analyzers that used.

## Edge nGram Analyzer
nGram is a sequence of characters constructed by taking the substring of the string being evaluated. For example, nGram analysis for the string Samsung will yield a set of nGrams like [`S`, `Sa`, `Sam`, `Sams`, `Samsu`, `Samsun`, `Samsung`, `am`, `ams`, `amsu`, `amsun`, `amsung`, `ms`, `msu`, `msun`, `msung`, `su`, `sun`, `sung`, `un`, `ung`, `ng`]. Indexing these strings will enable partial matches. For our application, we need type autocomplete search. A typical user input for a string like Samsung will see in the form:

1. `S`
2. `Sa`
3. `Sam`
4. `Sams`
5. `Samsu`
6. `Samsun`
7. `Samsung`

So, storing all nGrams of the string will be wasteful. For this reason we use a special form of nGram called Edge nGram. Edge nGram analysis produces a set of nGrams starting at the left most edge. For example, Edge nGram analysis of Samsung produces [`S`, `Sa`, `Sam`, `Sams`, `Samsu`, `Samsun`, `Samsung`] which is representative of what a typical user would input.