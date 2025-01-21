# Abstractions: 

Computational approaches in biology require abstractions. These abstractions are NOT the biology, though, but we try to make them as close as we can. 

Elements of abstractions:
- representations of biology as data
- semantics of data
- operations with data entities
- metrics of operations

Common problems with abstractions:
- abstraction is not "rich" enough (does not carry sufficient information
- abstraction may be ambiguous or not unique -> same protein name matches to multiple biological entities (similar to richness)
- abstraction is not stable over time -> refers to something else later on

Sequence is generally the most general abstraction (everything else can be based upon it)

A lot of representations, descriptions and label work:
- representations include sequences, 3-D coordinates etc.
- description of roles, functions -> transcription factor, checkpoint control element
- labels -> gene name, protein name

Common entities and abstractions include:
- Polymer -> AA code for string processing
- Molecular conformation -> XYZ coord., matrices
- Molecular interactions -> node-edge of course
- Function -> ontology (set of terms from a synonym-controlled vocabulary and association between them)
- Taxonomy -> Hierarchy
- Evolutionary relationship -> Tree

Labels using controlled vocabularies:
- numerically controlled vocabularies
- synonym-constrained vocabularies (for easier search and comparison)

Unique, abstract, and arbitrary labels are "identifiers"

# Storing Data

In a text file? Manually, sure. Computationally difficult. Spreadsheets? Maybe better, but complex queries generally require some kind of coding. 

What about R? In data frames and lists? Yeah, I guess. MySQL is probably the best, though because of: 
- Client-server model (concurrency) -> so multiple users can edit at the same time. 
- Scalability
- Atomicity (transactions succeed fully with all requested, or not at all)
- Consistency -> data validation is enforced
- Isolation -> concurrent execution of transactions is same as if executed serially, one after the other
- Durability -> autosave?

# More on databases

Query systems are by subsetting

Main components of an information system:
- query evaluation engine
- storage management (following acid)
- data objects
- interfaces
